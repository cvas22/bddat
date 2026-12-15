# Presentación «Las instalaciones y los expedientes»

Treinta fichas, cada una un HTML autónomo en `fichas/`, compiladas en un solo `index.html`.
Explica por qué una instalación y un expediente no son lo mismo, por qué describir bien una
instalación es complejo, qué decisiones se han tomado y qué queda abierto. Es **conceptual**:
no cuenta qué está implementado en BDDAT.

Parte del repositorio [`bddat-instalaciones`](https://github.com/genete/bddat-instalaciones)
(ADR-000 a ADR-007, modelos de datos y estudios) y sigue el formato de `../concepto_tramitador/`.

## Orden

| Bloque | Fichas |
|---|---|
| Portada, propósito e índice | 00 a 02 |
| No son lo mismo | 03 a 06 |
| Por qué es complejo: normas, tensiones, piezas y relaciones | 07 a 14 |
| Las nueve decisiones (D1 a D9) | 15 a 24 |
| Lo que queda abierto | 25 a 28 |
| Resumen | 29 |

## Dónde se aparta del repositorio de instalaciones

Donde el repositorio y la norma no dicen lo mismo, las fichas siguen la norma:

- **Categorías de tensión (09):** las cuatro del art. 3 del RD 223/2008 y del RD 337/2014;
  «media tensión» no es categoría legal.
- **Potencia instalada (23):** la menor entre la suma de las unidades y el transformador común
  (RD 997/2025, art. 5.4), no solo la suma. Esa definición se aplica, de momento, a autorizaciones
  y registro de producción (disposición final 5.ª). Comprobado en el BOE el 15/12/2026.
- **Baja tensión de evacuación (14 y 22):** incluirla es una decisión del modelo, no una
  exigencia del RD 337/2014.

Dos de las cuestiones abiertas de la ficha 28 no están en el repositorio: la modificación autorizada
y sin construir, y el apoyo compartido por dos líneas.

Los ejemplos (Línea Norte, Línea Sur, centros A y B, la planta de 49 MW) son inventados.

## Manejo

- **Avanzar:** clic, `→`, espacio, `Av Pág` o `Intro`. **Retroceder:** `←`, `Re Pág` o `Retroceso`.
- Al terminar los pasos de una ficha pasa a la siguiente.
- `Inicio` y `Fin`: primera ficha y último paso de la última. `f`: pantalla completa.
- Una dirección acabada en `#7` empieza en la séptima ficha (la `ficha_06`: el recuento empieza en 1).

## Cómo se edita

La fuente de verdad son las fichas de `fichas/` (una ficha se puede abrir sola en el
navegador, con `#todo` para verla completa). GitHub Pages no compila: si se cambia una ficha,
hay que regenerar `index.html` y versionarlo.

```
D:/BDDAT/venv/Scripts/python.exe presentaciones/instalaciones/compilar.py
```

## Convenciones de las fichas

- Estilos e iconos comunes y un lienzo fijo de 1280x720 que se escala a la ventana. El dibujo de
  cada ficha es un único SVG de ese tamaño.
- Cada grupo lleva `data-paso="N"` y aparece al llegar al paso N.
- Azul: la instalación. Ámbar: el expediente y lo administrativo. Verde: lo decidido o válido.
  Rojo: lo que falla. Rojo discontinuo: lo que queda abierto.
