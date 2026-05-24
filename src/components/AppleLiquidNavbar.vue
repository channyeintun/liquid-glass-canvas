<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const canvasRef = ref<HTMLCanvasElement | null>(null);
const shellRef = ref<HTMLElement | null>(null);
const navbarFrameRef = ref<HTMLElement | null>(null);
const wallpaper = new Image();
let frame = 0;
let webglState: WebGlState | null = null;

const links = ["Home", "How It Works", "Blog"];

wallpaper.src = "/macos-wallpaper.jpeg";

type WebGlState = {
  gl: WebGL2RenderingContext;
  program: WebGLProgram;
  vao: WebGLVertexArrayObject;
  texture: WebGLTexture;
  textureReady: boolean;
  uniforms: {
    resolution: WebGLUniformLocation | null;
    dpr: WebGLUniformLocation | null;
    time: WebGLUniformLocation | null;
    image: WebGLUniformLocation | null;
    imageResolution: WebGLUniformLocation | null;
    navRect: WebGLUniformLocation | null;
  };
};

const vertexShaderSource = `#version 300 es
in vec2 a_position;

void main() {
  gl_Position = vec4(a_position, 0.0, 1.0);
}
`;

const fragmentShaderSource = `#version 300 es
precision highp float;

uniform sampler2D u_image;
uniform vec2 u_resolution;
uniform vec2 u_imageResolution;
uniform vec4 u_navRect;
uniform float u_dpr;
uniform float u_time;

out vec4 outColor;

const float BEZEL_WIDTH = 30.0;
const float THICKNESS = 30.0;
const float IOR = 1.5;
const float TINT_ALPHA = 0.25;
const float SPECULAR_OPACITY = 0.54;
const float SPECULAR_WIDTH = 1.0;
const float SPECULAR_SHARPNESS = 2.0;
const float REFLECTION_OFFSET = 18.0;
const float SPECULAR_EDGE_FEATHER = 1.0;
const float SPECULAR_DISTANCE_SCALE_FLOOR = 0.25;
const float SHADOW_OFFSET_Y = 8.0;
const float SHADOW_BLUR = 22.0;
const float SHADOW_ALPHA = 0.22;
const vec2 LIGHT_DIR = normalize(vec2(0.70710678, -0.70710678));

float smootherstep(float x) {
  x = clamp(x, 0.0, 1.0);
  return x * x * x * (x * (x * 6.0 - 15.0) + 10.0);
}

vec2 convexSquircle(float x) {
  float u = 1.0 - clamp(x, 0.0, 1.0);
  float inside = max(1.0 - pow(u, 4.0), 0.0001);
  float height = sqrt(inside);
  float derivative = 2.0 * pow(u, 3.0) / sqrt(inside);
  return vec2(height, derivative);
}

vec4 navRect() {
  return u_navRect;
}

vec2 animatedBackgroundUv(vec2 coord) {
  float imageRatio = u_imageResolution.x / max(u_imageResolution.y, 1.0);
  float targetRatio = u_resolution.x / max(u_resolution.y, 1.0);
  vec2 displaySize = imageRatio > targetRatio
    ? vec2(u_resolution.y * imageRatio, u_resolution.y)
    : vec2(u_resolution.x, u_resolution.x / imageRatio);
  float scale = 1.08 + sin(u_time * 0.28) * 0.035;
  vec2 travel = vec2(
    sin(u_time * 0.19) * u_resolution.x * 0.026 + sin(u_time * 0.47) * u_resolution.x * 0.006,
    cos(u_time * 0.16) * u_resolution.y * 0.024 + cos(u_time * 0.41) * u_resolution.y * 0.006
  );

  displaySize *= scale;
  vec2 offset = (u_resolution - displaySize) * 0.5 + travel;
  return clamp((coord - offset) / displaySize, vec2(0.0), vec2(1.0));
}

vec3 sampleBackground(vec2 coord) {
  return texture(u_image, animatedBackgroundUv(coord)).rgb;
}

vec3 sampleBackgroundBlurred(vec2 coord) {
  vec3 color = sampleBackground(coord) * 0.13702282;
  color += sampleBackground(coord + vec2(1.4584295, 0.0)) * 0.119668665;
  color += sampleBackground(coord - vec2(1.4584295, 0.0)) * 0.119668665;
  color += sampleBackground(coord + vec2(0.0, 1.4584295)) * 0.119668665;
  color += sampleBackground(coord - vec2(0.0, 1.4584295)) * 0.119668665;
  color += sampleBackground(coord + vec2(3.4039848, 0.0)) * 0.06972015;
  color += sampleBackground(coord - vec2(3.4039848, 0.0)) * 0.06972015;
  color += sampleBackground(coord + vec2(0.0, 3.4039848)) * 0.06972015;
  color += sampleBackground(coord - vec2(0.0, 3.4039848)) * 0.06972015;
  color += sampleBackground(coord + vec2(5.3518057, 0.0)) * 0.0263554825;
  color += sampleBackground(coord - vec2(5.3518057, 0.0)) * 0.0263554825;
  color += sampleBackground(coord + vec2(0.0, 5.3518057)) * 0.0263554825;
  color += sampleBackground(coord - vec2(0.0, 5.3518057)) * 0.0263554825;
  return color;
}

float sdRoundRect(vec2 coord, vec4 rect, float radius) {
  vec2 center = rect.xy + rect.zw * 0.5;
  vec2 halfSize = rect.zw * 0.5;
  vec2 q = abs(coord - center) - halfSize + vec2(radius);
  return length(max(q, vec2(0.0))) + min(max(q.x, q.y), 0.0) - radius;
}

vec2 sdfGradient(vec2 coord, vec4 rect, float radius) {
  float left = sdRoundRect(coord - vec2(1.0, 0.0), rect, radius);
  float right = sdRoundRect(coord + vec2(1.0, 0.0), rect, radius);
  float top = sdRoundRect(coord - vec2(0.0, 1.0), rect, radius);
  float bottom = sdRoundRect(coord + vec2(0.0, 1.0), rect, radius);
  vec2 gradient = vec2(right - left, bottom - top);
  float magnitude = length(gradient);
  return magnitude < 0.0001 ? vec2(0.0, -1.0) : gradient / magnitude;
}

vec4 surfaceFieldAt(vec2 coord, vec4 rect, float radius) {
  float distance = sdRoundRect(coord, rect, radius);
  float fillMask = 1.0 - smoothstep(0.0, 1.4, distance);
  float inwardDistance = max(-distance, 0.0);
  float bezelProgress = clamp(inwardDistance / BEZEL_WIDTH, 0.0, 1.0);
  float derivative = inwardDistance > BEZEL_WIDTH ? 0.0 : convexSquircle(bezelProgress).y;
  float clampedSlope = min(derivative, tan(1.4835298));
  vec2 slope = sdfGradient(coord, rect, radius) * clampedSlope;
  return vec4(slope * fillMask, 0.0, fillMask);
}

vec2 blurredSurfaceSlope(vec2 coord, vec4 rect, float radius) {
  vec4 field = surfaceFieldAt(coord, rect, radius) * 0.20;
  field += surfaceFieldAt(coord + vec2(4.0, 0.0), rect, radius) * 0.12;
  field += surfaceFieldAt(coord + vec2(-4.0, 0.0), rect, radius) * 0.12;
  field += surfaceFieldAt(coord + vec2(0.0, 4.0), rect, radius) * 0.12;
  field += surfaceFieldAt(coord + vec2(0.0, -4.0), rect, radius) * 0.12;
  field += surfaceFieldAt(coord + vec2(5.0, 5.0), rect, radius) * 0.08;
  field += surfaceFieldAt(coord + vec2(-5.0, 5.0), rect, radius) * 0.08;
  field += surfaceFieldAt(coord + vec2(5.0, -5.0), rect, radius) * 0.08;
  field += surfaceFieldAt(coord + vec2(-5.0, -5.0), rect, radius) * 0.08;
  return field.xy / max(field.w, 0.0001);
}

float luma(vec3 color) {
  return dot(color, vec3(0.2126, 0.7152, 0.0722));
}

float shadowMask(vec2 coord, vec4 rect, float radius) {
  vec2 shadowCoord = coord - vec2(0.0, SHADOW_OFFSET_Y);
  float distance = sdRoundRect(shadowCoord, rect, radius);
  return 1.0 - smoothstep(-SHADOW_BLUR * 0.35, SHADOW_BLUR, distance);
}

void main() {
  vec2 fragCoord = vec2(gl_FragCoord.x, u_resolution.y * u_dpr - gl_FragCoord.y) / u_dpr;
  vec3 background = sampleBackground(fragCoord);
  vec4 rect = navRect();
  float radius = rect.w * 0.5;
  float distance = sdRoundRect(fragCoord, rect, radius);
  float fillMask = 1.0 - smoothstep(0.0, 1.4, distance);
  float specularDistanceUnitsPerPx = max(length(vec2(dFdx(distance), dFdy(distance))), SPECULAR_DISTANCE_SCALE_FLOOR / u_dpr);
  float specularDistancePx = distance / specularDistanceUnitsPerPx;
  float specularInwardDistancePx = max(-specularDistancePx, 0.0);
  float shadowOpacity = clamp(shadowMask(fragCoord, rect, radius) * SHADOW_ALPHA, 0.0, 1.0);
  vec3 shadowedBackground = mix(background, vec3(0.0), shadowOpacity);

  if (fillMask <= 0.0) {
    outColor = vec4(shadowedBackground, 1.0);
    return;
  }

  vec2 rimNormal = sdfGradient(fragCoord, rect, radius);
  float inwardDistance = max(-distance, 0.0);
  float bezelProgress = clamp(inwardDistance / BEZEL_WIDTH, 0.0, 1.0);
  float profileHeight = convexSquircle(bezelProgress).x * BEZEL_WIDTH;
  float flatHeight = convexSquircle(1.0).x * BEZEL_WIDTH;
  float surfaceHeight = THICKNESS + (inwardDistance > BEZEL_WIDTH ? flatHeight : profileHeight);
  vec2 surfaceSlope = blurredSurfaceSlope(fragCoord, rect, radius);
  vec3 surfaceNormal = normalize(vec3(surfaceSlope, 1.0));
  vec3 refractedRay = refract(vec3(0.0, 0.0, -1.0), surfaceNormal, 1.0 / IOR);
  vec2 displacementPx = refractedRay.xy / max(-refractedRay.z, 0.0001) * surfaceHeight;
  vec3 refractedColor = sampleBackgroundBlurred(fragCoord + displacementPx);
  vec3 reflectedColor = sampleBackgroundBlurred(fragCoord + rimNormal * REFLECTION_OFFSET);
  vec3 glass = mix(refractedColor, vec3(0.0), TINT_ALPHA);

  float reflectionPresence = smoothstep(0.2, 0.85, luma(reflectedColor));
  float refractionAcceptance = 1.0 - smoothstep(0.35, 0.85, luma(refractedColor));
  float reflectionBlend = reflectionPresence * refractionAcceptance;
  vec3 edgeSpecularColor = mix(refractedColor, reflectedColor, reflectionBlend);

  float rimBandMask =
    (1.0 - smoothstep(0.0, SPECULAR_EDGE_FEATHER, specularDistancePx)) *
    (1.0 - smoothstep(SPECULAR_WIDTH, SPECULAR_WIDTH + SPECULAR_EDGE_FEATHER, specularInwardDistancePx));
  float bandProgress = clamp(specularInwardDistancePx / max(SPECULAR_WIDTH, SPECULAR_EDGE_FEATHER), 0.0, 1.0);
  float strength = 1.0 - bandProgress * bandProgress;
  float rimSpecular = pow(max(dot(rimNormal, LIGHT_DIR), 0.0), SPECULAR_SHARPNESS);
  float mirroredRimSpecular = pow(max(dot(rimNormal, -LIGHT_DIR), 0.0), SPECULAR_SHARPNESS);
  float combinedSpecular = clamp((rimSpecular + mirroredRimSpecular) * strength * rimBandMask, 0.0, 1.0);
  vec3 color = mix(glass, edgeSpecularColor, combinedSpecular) + vec3(combinedSpecular * SPECULAR_OPACITY);

  outColor = vec4(mix(shadowedBackground, color, fillMask), 1.0);
}
`;

function createShader(gl: WebGL2RenderingContext, type: number, source: string) {
  const shader = gl.createShader(type);
  if (!shader) throw new Error("Unable to create shader");
  gl.shaderSource(shader, source);
  gl.compileShader(shader);

  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    const log = gl.getShaderInfoLog(shader) ?? "Unknown shader compile error";
    gl.deleteShader(shader);
    throw new Error(log);
  }

  return shader;
}

function createProgram(gl: WebGL2RenderingContext) {
  const vertexShader = createShader(gl, gl.VERTEX_SHADER, vertexShaderSource);
  const fragmentShader = createShader(gl, gl.FRAGMENT_SHADER, fragmentShaderSource);
  const program = gl.createProgram();
  if (!program) throw new Error("Unable to create program");

  gl.attachShader(program, vertexShader);
  gl.attachShader(program, fragmentShader);
  gl.linkProgram(program);
  gl.deleteShader(vertexShader);
  gl.deleteShader(fragmentShader);

  if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
    const log = gl.getProgramInfoLog(program) ?? "Unknown program link error";
    gl.deleteProgram(program);
    throw new Error(log);
  }

  return program;
}

function uploadWallpaperTexture(state: WebGlState) {
  if (!wallpaper.complete || wallpaper.naturalWidth === 0) return;

  const { gl, texture } = state;
  gl.bindTexture(gl.TEXTURE_2D, texture);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, wallpaper);
  state.textureReady = true;
}

function initWebGl(canvas: HTMLCanvasElement) {
  const gl = canvas.getContext("webgl2", {
    alpha: false,
    antialias: false,
    depth: false,
    premultipliedAlpha: false,
    stencil: false,
  });

  if (!gl) return null;

  const program = createProgram(gl);
  const vao = gl.createVertexArray();
  const buffer = gl.createBuffer();
  const texture = gl.createTexture();
  if (!vao || !buffer || !texture) return null;

  gl.bindVertexArray(vao);
  gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 3, -1, -1, 3]), gl.STATIC_DRAW);

  const positionLocation = gl.getAttribLocation(program, "a_position");
  gl.enableVertexAttribArray(positionLocation);
  gl.vertexAttribPointer(positionLocation, 2, gl.FLOAT, false, 0, 0);

  gl.bindTexture(gl.TEXTURE_2D, texture);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, 1, 1, 0, gl.RGBA, gl.UNSIGNED_BYTE, new Uint8Array([15, 23, 32, 255]));

  const state: WebGlState = {
    gl,
    program,
    vao,
    texture,
    textureReady: false,
    uniforms: {
      resolution: gl.getUniformLocation(program, "u_resolution"),
      dpr: gl.getUniformLocation(program, "u_dpr"),
      time: gl.getUniformLocation(program, "u_time"),
      image: gl.getUniformLocation(program, "u_image"),
      imageResolution: gl.getUniformLocation(program, "u_imageResolution"),
      navRect: gl.getUniformLocation(program, "u_navRect"),
    },
  };

  uploadWallpaperTexture(state);
  return state;
}

function render(time = 0) {
  frame = window.requestAnimationFrame(render);

  const canvas = canvasRef.value;
  const shell = shellRef.value;
  const navbarFrame = navbarFrameRef.value;
  if (!canvas || !shell || !navbarFrame) return;

  const rect = shell.getBoundingClientRect();
  const navbarRect = navbarFrame.getBoundingClientRect();
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const width = Math.max(1, rect.width);
  const height = Math.max(1, rect.height);
  const navX = navbarRect.left - rect.left;
  const navY = navbarRect.top - rect.top;
  const navWidth = navbarRect.width;
  const navHeight = navbarRect.height;
  const pixelWidth = Math.round(width * dpr);
  const pixelHeight = Math.round(height * dpr);

  if (canvas.width !== pixelWidth || canvas.height !== pixelHeight) {
    canvas.width = pixelWidth;
    canvas.height = pixelHeight;
    canvas.style.width = `${width}px`;
    canvas.style.height = `${height}px`;
  }

  webglState ??= initWebGl(canvas);
  const state = webglState;
  if (!state) return;

  if (!state.textureReady) uploadWallpaperTexture(state);

  const { gl, program, uniforms, vao, texture } = state;
  gl.viewport(0, 0, pixelWidth, pixelHeight);
  gl.useProgram(program);
  gl.bindVertexArray(vao);
  gl.activeTexture(gl.TEXTURE0);
  gl.bindTexture(gl.TEXTURE_2D, texture);
  gl.uniform1i(uniforms.image, 0);
  gl.uniform2f(uniforms.resolution, width, height);
  gl.uniform1f(uniforms.dpr, dpr);
  gl.uniform1f(uniforms.time, time / 1000);
  gl.uniform4f(uniforms.navRect, navX, navY, navWidth, navHeight);
  gl.uniform2f(
    uniforms.imageResolution,
    Math.max(wallpaper.naturalWidth, 1),
    Math.max(wallpaper.naturalHeight, 1),
  );
  gl.drawArrays(gl.TRIANGLES, 0, 3);
}

onMounted(() => {
  frame = window.requestAnimationFrame(render);
});

onBeforeUnmount(() => {
  window.cancelAnimationFrame(frame);
});
</script>

<template>
  <section ref="shellRef" class="demo-shell">
    <canvas ref="canvasRef" class="glass-canvas" aria-hidden="true" />

    <div ref="navbarFrameRef" class="navbar-frame" style="--navbar-width: 740px; --navbar-height: 56px">
      <nav class="navbar" aria-label="Primary">
        <div class="links">
          <a v-for="link in links" :key="link" href="#" class="nav-link">
            {{ link }}
          </a>
        </div>
        <div class="actions">
          <a class="action signup" href="#">Sign Up</a>
          <a class="action login" href="#">Log In</a>
        </div>
      </nav>
    </div>
  </section>
</template>

<style scoped>
.demo-shell {
  position: relative;
  min-height: 100svh;
  overflow: hidden;
  background: #0f1720;
}

.glass-canvas {
  position: absolute;
  inset: 0;
  display: block;
  width: 100%;
  height: 100%;
}

.navbar-frame {
  position: absolute;
  bottom: var(--navbar-bottom, 76px);
  left: 50%;
  z-index: 2;
  width: min(calc(100% - 24px), var(--navbar-width, 740px));
  height: var(--navbar-height, 56px);
  transform: translateX(-50%);
}

.navbar {
  display: flex;
  align-items: center;
  width: 100%;
  height: 100%;
  padding: 0 clamp(12px, 2.6vw, 22px);
  color: #09090b;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.links,
.actions {
  display: flex;
  align-items: center;
}

.links {
  flex: 1;
  justify-content: flex-start;
  gap: clamp(10px, 1.7vw, 22px);
  margin-inline: clamp(12px, 2vw, 22px);
}

.nav-link {
  color: rgba(255, 255, 255, 0.94);
  font-size: clamp(0.78rem, 1.12vw, 1.05rem);
  font-weight: 500;
  line-height: 1;
  text-decoration: none;
  white-space: nowrap;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.28);
}

.nav-link:focus,
.action:focus {
  outline: none;
}

.actions {
  gap: clamp(8px, 1.2vw, 12px);
}

.action {
  display: grid;
  min-width: 104px;
  height: 40px;
  place-items: center;
  padding: 8px 24px;
  border-radius: 999px;
  color: #fff;
  font-size: 1.12rem;
  font-weight: 800;
  line-height: 1;
  text-decoration: none;
  white-space: nowrap;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.24);
  background: var(--button-color);
  background-image:
    radial-gradient(circle at 50% 0%, rgba(255, 255, 255, 0.7), rgba(255, 255, 255, 0.18) 31%, rgba(255, 255, 255, 0) 62%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.22), rgba(0, 0, 0, 0.1));
  box-shadow:
    inset 0 1px 1px rgba(255, 255, 255, 0.78),
    inset 0 -8px 14px rgba(0, 0, 0, 0.12),
    0 7px 14px rgba(0, 0, 0, 0.14);
}

.signup {
  --button-color: #f5cd08;
}

.login {
  --button-color: #6d0efb;
}

@media (max-width: 840px) {
  .navbar-frame {
    bottom: var(--navbar-bottom-mobile, 18px);
    height: min(var(--navbar-height, 56px), 64px);
  }

  .navbar {
    padding: 0 14px 0 22px;
  }

  .links {
    display: none;
  }

  .action {
    width: 88px;
    height: 38px;
    padding-inline: 18px;
    font-size: 0.95rem;
  }
}

@media (max-width: 460px) {
  .navbar {
    padding-left: 18px;
  }

  .actions {
    gap: 8px;
  }

  .action {
    width: 72px;
    height: 36px;
    padding-inline: 12px;
    font-size: 0.82rem;
  }
}
</style>
