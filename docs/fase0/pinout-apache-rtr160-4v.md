# Pinout — TVS Apache RTR 160 4V

Agrega o quita filas según el conector real. Anota solo señales con evidencia;
usa nombres de captura que existan en `docs/fase0/img/`.

Estado (2026-12-08): conector documentado (paso 1 de la guía de campo). Colores
leídos en la moto; señales todavía sin medir.

| Pin | Color de cable | Señal | Tipo (12V discreto / lado bajo / pulsos / bus / alimentación) | Nivel activo | Evidencia (captura) |
|---:|---|---|---|---|---|
| 01 | amarillo/verde |  |  |  | color: `conector-tablero-trasera.jpg` |
| 02 | verde claro |  |  |  | color: `conector-tablero-trasera.jpg` |
| 03 | morado |  |  |  | color: `conector-tablero-trasera.jpg` |
| 04 | amarillo/café |  |  |  | color: `conector-tablero-trasera.jpg` |
| 05 | gris/azul |  |  |  | color: `conector-tablero-trasera.jpg` |
| 06 | — (tapón, sin cable) | — | — | — | `conector-tablero-trasera.jpg` |
| 07 | negro/blanco (trenzado con 08) |  |  |  | color: `conector-tablero-trasera.jpg` |
| 08 | negro/blanco (trenzado con 07) |  |  |  | color: `conector-tablero-trasera.jpg` |
| 09 | — (tapón, sin cable) | — | — | — | `conector-tablero-trasera.jpg` |
| 10 | rojo/azul |  |  |  | color: `conector-tablero-trasera.jpg` |
| 11 | — (tapón, sin cable) | — | — | — | `conector-tablero-trasera.jpg` |
| 12 | blanco/verde claro |  |  |  | color: anotado en la moto |
| 13 | blanco/amarillo |  |  |  | color: anotado en la moto |
| 14 | blanco/azul |  |  |  | color: anotado en la moto |
| 15 | naranja (tono por confirmar) |  |  |  | color: anotado en la moto |
| 16 | — (tapón, sin cable) | — | — | — | color: anotado en la moto |
| 17 | gris/verde |  |  |  | color: anotado en la moto |
| 18 | amarillo/negro |  |  |  | color: anotado en la moto |
| 19 | verde/amarillo |  |  |  | color: anotado en la moto |
| 20 | — (tapón, sin cable) | — | — | — | `conector-tablero-trasera.jpg` |

Colores como `base/raya`. En el par 07/08 falta anotar cuál cable tiene base
negra y cuál base blanca.

## Conector (foto y numeración, vista desde el lado de los cables)

- Conector del lado del mazo (terminales hembra), 20 vías en dos filas de 10,
  15 cables y 5 tapones (06, 09, 11, 16, 20).
- La carcasa marca `33472-2001`: probablemente Molex MX150 sellado de 20
  posiciones. Falta confirmarlo contra la hoja de datos de Molex. Si se
  confirma, la contraparte permite un adaptador enchufable sin cortar el mazo.
- Terminales limpios, sin corrosión visible (2026-12-08): la falla del tablero
  original no parece estar en este conector.

Fotos:

- Cara del conector: [`img/conector-tablero-frente.jpg`](img/conector-tablero-frente.jpg)
- Lado de los cables, de frente: [`img/conector-tablero-trasera.jpg`](img/conector-tablero-trasera.jpg)
- Lado de los cables, de lado (marca de la carcasa): [`img/conector-tablero-trasera-lateral.jpg`](img/conector-tablero-trasera-lateral.jpg)

Numeración: la carcasa trae moldeados los números 10 y 20. Vista desde el lado
de los cables, con la traba arriba:

```
 1   2   3   4   5   6   7   8   9  10
11  12  13  14  15  16  17  18  19  20
```

Vista desde la cara del conector (donde se mide con un pin dupont), con la
traba arriba, queda espejada; el 10 (rojo/azul) sirve de referencia arriba a
la izquierda:

```
10   9   8   7   6   5   4   3   2   1
20  19  18  17  16  15  14  13  12  11
```

Para medir por la cara usar un pin dupont macho, no la punta del multímetro:
la punta abre el terminal hembra y crea un falso contacto.

## Bus de datos

- Tipo (CAN / K-line / UART / ninguno): probable CAN; ver
  [hallazgos-can-2026-11-02.md](hallazgos-can-2026-11-02.md). Sin medir en
  este conector.
- Pines: candidatos 07 y 08 (par trenzado). Por confirmar: unos 2.5 V cada uno
  con llave ON y 60 o 120 Ω entre ellos con la batería desconectada.
- Velocidad / baudios: pendiente.
- Evidencia y decodificación: pendiente.

## Factor de velocidad

- Pulsos por vuelta o por distancia: pendiente.
- Factor calibrado: pendiente.
- Referencia usada (RevScope/OBD u otra): pendiente.
- Error observado: pendiente.

## Observaciones

- 2026-12-08: la moto arranca y funciona con el tablero desconectado. La ECU
  no depende del tablero para encender ni para andar (no hay inmovilizador que
  pase por él), así que reemplazar el tablero no puede inmovilizar la moto.
  Sin tablero no hay velocímetro, testigo de ABS ni indicador de
  direccionales.

## Hipótesis por verificar

Sin medir; no se usan como evidencia.

- 07/08: bus CAN (par trenzado).
- 10 (rojo/azul): alimentación +12 V.
- No hay cable negro liso: la masa se identifica por resistencia, no por color.

## Pendientes

- Paso 2 de la guía de campo, pin por pin por la cara del conector: voltaje
  con llave OFF y con llave ON contra el negativo de la batería; con la
  batería desconectada, resistencia a masa y entre 07 y 08.
- Prueba con un bombillo de 21 W en cada alimentación de 12 V: un falso
  contacto por humedad marca 12 V en vacío y cae con carga.
- Confirmar el número de parte del conector (Molex MX150 33472-2001).
- Identificar señales sin evidencia suficiente.
- Exportar capturas útiles como PNG a `docs/fase0/img/`.
- Confirmar combustible, ABS, RPM, modo y botones.
