# Presentación «Concepto de tramitador»

Veintinueve fichas, cada una un HTML autónomo en `fichas/`, compiladas en un solo
`index.html`. Es una presentación **conceptual**: explica cómo está pensado el tramitador
(principios, estructura, motores y ayudas), no el estado de implementación. Los ejemplos de
las fichas (tipos de expediente, listados, tareas) son esquemas.

Parte del documento original, conservado tal cual en
[`docs/historial/CONCEPTO_TRAMITADOR_2026-12-15.txt`](../../docs/historial/CONCEPTO_TRAMITADOR_2026-12-15.txt),
y sigue el formato de `../fundamentos/`.

## Orden

| Bloque | Fichas |
|---|---|
| Portada, propósito e índice | 00 a 02 |
| Tramitador rígido o libertad total | 03 a 06 |
| Principios de diseño (P#1 a P#6) | 07 a 13 |
| Estructura de un procedimiento genérico | 14 a 17 |
| El contexto de un expediente | 18 |
| El motor de reglas y plazos | 19 a 21 |
| El contexto en la generación de escritos | 22 |
| Ayudas al tramitador | 23 a 26 |
| Ayudas al supervisor y resumen | 27 y 28 |

## Manejo

- **Avanzar:** clic, `→`, espacio, `Av Pág` o `Intro`. **Retroceder:** `←`, `Re Pág` o `Retroceso`.
- Al terminar los pasos de una ficha pasa a la siguiente.
- `Inicio` y `Fin`: primera ficha y último paso de la última. `f`: pantalla completa.
- Una dirección acabada en `#7` empieza en la ficha 7.

## Cómo se edita

La fuente de verdad son las fichas de `fichas/` (una ficha se puede abrir sola en el
navegador, con `#todo` para verla completa). Las fichas se toman por orden alfabético
de nombre. GitHub Pages no compila: si se cambia una ficha, hay que regenerar `index.html`
y versionarlo.

```
D:/BDDAT/venv/Scripts/python.exe presentaciones/concepto_tramitador/compilar.py
```

## Convenciones de las fichas

- Un bloque de estilos común y un lienzo fijo de 1280x720 que se escala a la ventana.
- Cada elemento lleva `data-paso="N"` y aparece al llegar al paso N.
- Azul: lo que entra o se pide. Verde: permitido o resultado. Ámbar: aviso. Rojo: prohibido o
  vencido.
