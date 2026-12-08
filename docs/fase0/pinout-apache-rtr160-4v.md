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
| 15 | naranja |  |  |  | color: anotado en la moto |
| 16 | — (tapón, sin cable) | — | — | — | color: anotado en la moto |
| 17 | gris/verde |  |  |  | color: anotado en la moto |
| 18 | amarillo/negro |  |  |  | color: anotado en la moto |
| 19 | verde/amarillo |  |  |  | color: anotado en la moto |
| 20 | — (tapón, sin cable) | — | — | — | `conector-tablero-trasera.jpg` |

Colores como `base/raya`. En el par 07/08 falta anotar cuál cable tiene base
negra y cuál base blanca.

No hay un estándar universal de colores por función: ISO 6722-1 y DIN 72551
solo definen el cable, no qué significa cada color. TVS publica su código de
colores por modelo en el manual de servicio (el de la RTR 160 4V FI BS-VI trae
un índice de colores y el diagrama eléctrico); la convención japonesa (Honda:
verde = masa, rojo = batería) no sirve para asignar señales aquí sin medir.

## Conector (foto y numeración, vista desde el lado de los cables)

- Conector del lado del mazo (terminales hembra), 20 vías en dos filas de 10,
  15 cables y 5 tapones (06, 09, 11, 16, 20).
- La carcasa marca `33472-2001`: receptáculo Molex MX150 sellado, doble fila,
  20 circuitos, polarización A, paso 3.50 mm, sellado con mat-seal integral
  ([hoja de datos](https://www.farnell.com/datasheets/1717869.pdf),
  [RS Colombia](https://co.rs-online.com/product/molex-incorporated/33472-2001/70374545/),
  unos US$4-5 la carcasa).
- Contraparte para un adaptador enchufable sin cortar el mazo: carcasa macho
  `33482-2001` ("mates with 33472",
  [hoja de datos](https://datasheets.ibselectronics.com/33482-2001-Molex-datasheet-13770240.pdf)).
  Terminales MX150: hembra series 33001/33012, macho 33000/33011; tapón de
  cavidad `34345-0001`. Antes de pedir, confirmar en la hoja de datos qué
  terminal corresponde al calibre del cable y mirar qué tiene el tablero
  (header en PCB o cola con `33482`).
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

- Tipo (CAN / K-line / UART / ninguno): CAN 11 bits a 500 kbit/s confirmado
  en el puerto OBD ([hallazgos-can-2026-11-02.md](hallazgos-can-2026-11-02.md)).
  Falta confirmar que llega a este conector.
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
- Conseguir el manual de servicio de la RTR 160 4V FI BS-VI (concesionario
  TVS o copia comprada): su diagrama eléctrico confirmaría el pinout y el
  código de colores sin mapear a mano.
- Identificar señales sin evidencia suficiente.
- Exportar capturas útiles como PNG a `docs/fase0/img/`.
- Confirmar combustible, ABS, RPM, modo y botones.
