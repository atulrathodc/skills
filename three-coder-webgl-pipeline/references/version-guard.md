# Three.js & R3F Version Compatibility Matrix

- **Three.js r152+**: `THREE.SRGBColorSpace`, `renderer.outputColorSpace`, `three/addons/...`. Blocked deprecated APIs: `THREE.Geometry`, `THREE.Face3`, `THREE.Math`, `sRGBEncoding`, `outputEncoding`, `physicallyCorrectLights`.
- **R3F v9 (React 19)**: `<Canvas shadows dpr={[1, 2]} gl={{ toneMapping: THREE.ACESFilmicToneMapping }}>`, null-checked refs inside `useFrame((state, delta) => ...)`.
- **R3F v8 (React 18)**: Pair with `@react-three/drei` helpers only when present in `package.json`.
