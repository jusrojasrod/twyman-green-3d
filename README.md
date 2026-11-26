# Twyman-Green 3D

Simulación interactiva de un interferómetro de Twyman-Green para la calibración de bloques patrón:
modelo 3D del montaje sobre la mesa óptica, recorrido guiado del haz, interferograma simulado y
barrido de fase.

**Página:** <https://jusrojasrod.github.io/twyman-green-3d/>

## Qué tiene

- **Montaje.** El modelo completo, a escala real. Al tocar una pieza se ve qué hace, su referencia
  comercial, su posición y qué tan confiable es ese dato.
- **Recorrido del haz.** Ocho etapas, del láser a la cámara.
- **Interferograma.** Modelo de dos haces con inclinación y pistón del espejo de referencia, bloque
  adherido (fracción `F = frac(2L/λ)`), cuña, astigmatismo, exposición y franjas parásitas.
- **Barrido de fase.** Algoritmos de 4 y 5 pasos (Schwider–Hariharan) con error de escala del paso.

Español e inglés. Parámetros en la dirección: `?modo=franjas`, `?preset=equis`, `?select=M1`,
`?lang=en`, `?kiosk=1` (modo exhibición).

## Advertencias

- Las posiciones de las piezas son aproximadas (±50 mm), estimadas de croquis y fotos.
- El astigmatismo, el ruido y las franjas parásitas del interferograma son ilustrativos.
- Los modelos de las piezas comerciales salen de los archivos CAD de Thorlabs, reducidos para el
  navegador.

## Uso local

Sirva la carpeta con cualquier servidor web, por ejemplo `python -m http.server`, y abra
<http://localhost:8000>. Necesita internet para cargar Three.js desde jsDelivr.

Made by Juan Sebastián Rojas Rodríguez.
