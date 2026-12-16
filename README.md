# Stormtropper

Copia standalone del ejemplo [`webgl_loader_collada_skinning`](https://threejs.org/examples/#webgl_loader_collada_skinning) de three.js
(commit `4cd6a8953e7283bc1044dfa487f96a69838deeaa`): carga un modelo Collada (`.dae`) con skinning y reproduce su animación.

## Estructura

```
index.html                 # Página del ejemplo (importmap apunta a ./build)
main.css                   # Estilos de los ejemplos de three.js
build/                     # three.module.js + three.core.js
jsm/                       # Addons usados: ColladaLoader (+collada/, TGALoader), OrbitControls, Stats
models/collada/stormtrooper/  # stormtrooper.dae + textura
```

## Ejecutar

Los ES modules requieren servirse por HTTP (no `file://`):

```bash
python3 -m http.server 8080
```

Abrir http://localhost:8080/

## Licencias

- Código three.js: MIT (ver `LICENSE`).
- Modelo "Dancing Stormtrooper" por [StrykerDoesAnimation](https://sketchfab.com/strykerdoesgames), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
