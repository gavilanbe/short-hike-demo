<div align="center">
  <img src="docs/screenshots/01-title.png" width="640" alt="Isla">
</div>

# 🏝️ Isla

**Una pequeña isla para explorar a tu ritmo: trepa, salta, planea y piérdete un rato.**

[![jugar ahora](https://img.shields.io/badge/▶_jugar_ahora-F4C83C?style=for-the-badge&labelColor=2A1810)](https://gavilanbe.github.io/short-hike-demo/)

![Three.js](https://img.shields.io/badge/Three.js-r160-6EC24A?style=flat-square)
![Sin build](https://img.shields.io/badge/sin_build-CDN-2A4A18?style=flat-square)
![Estilo](https://img.shields.io/badge/estilo-3D_pixelado-F4C83C?style=flat-square)
![MIT](https://img.shields.io/badge/licencia-MIT-4A2A10?style=flat-square)

---

## Qué es esto

Una demo web de exploración tranquila, inspirada en los paseos pausados por una isla. Es un mundo 3D renderizado con Three.js y luego pasado por un *render target* de baja resolución con `NearestFilter`, lo que le da ese acabado pixelado cálido. Cámara orbital, doble salto, planeo y un vibe relajado al atardecer.

## 📖 La historia

Llegas a una isla sin prisa y sin mapa. No hay enemigos ni reloj: solo tú, las cuestas, las setas rojas que te lanzan por los aires y las gotas que recoger por el camino. Trepa hasta lo alto, déjate caer planeando y descubre cada rincón a tu ritmo.

## 🎮 Cómo se juega

Muévete, salta (y vuelve a saltar en el aire para el doble salto), usa el ataque giratorio para atraer las gotas cercanas y rebota en las setas rojas para llegar más alto. Llevas tres vidas (las hojas) y vas sumando gotas.

| Acción | Tecla / Gesto |
|---|---|
| Moverte | WASD |
| Saltar / doble salto | Espacio (otra vez en el aire) |
| Ataque giratorio | X (atrae gotas cercanas) |
| Impulso | Pisar las setas rojas (te lanzan alto y refrescan el doble salto) |
| Girar la cámara | Arrastrar con el ratón |
| Zoom | Rueda del ratón |

## 📸 Capturas

| | |
|---|---|
| ![](docs/screenshots/02-play.png) | ![](docs/screenshots/03-action.png) |

## ▶️ Jugar

Juégalo directamente en el navegador: **[gavilanbe.github.io/short-hike-demo](https://gavilanbe.github.io/short-hike-demo/)**

O en local, sin instalar nada:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## 🛠️ Bajo el capó

- **Three.js r160** vía CDN (import map), sin build ni dependencias instaladas.
- Escena 3D renderizada a un `WebGLRenderTarget` de baja resolución con `NearestFilter` y luego escalada: de ahí el look 3D pixelado.
- Cielo con `ShaderMaterial` en degradado.
- Plataformeo casero: gravedad, doble salto, planeo y rebotes en las setas.
- HUD en HTML/CSS (vidas como hojas, contador de gotas).
- Todo en un único `index.html`, JavaScript vanilla + módulos ES.

## 📦 Créditos

Publicado por [@gavilanbe](https://github.com/gavilanbe). Demo personal hecha por diversión. Date un paseo. 🌅

## 📄 Licencia

[MIT](LICENSE)
