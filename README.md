# OpAmp discreto · Electrónica III

Amplificador operacional de **ocho transistores**, hecho etapa por etapa durante el semestre: primero un espejo de corriente, después el par diferencial, luego el amplificador con carga activa y su compensación, y al final una PCB probada como amplificador no inversor de ganancia 2.

Universidad del Norte - Electrónica III - Prof. Mauricio Pardo - 2026-30
Grupo Charlie: Santiago Pareja Orozco, Samuel Ortiz y Henry Blanco

Este mismo op-amp, en lazo abierto, es el comparador del medidor de capacitancia del proyecto final: [Charlec-CM-832065](https://github.com/santiagoparejaorozco/Charlec-CM-832065).

## Resultado

| | |
|---|---|
| Transistores | 8 (2N3904 / 2N3906), alimentación simple de 5 V (VEE = GND) |
| Referencia de corriente | R14 = 10 kΩ → Iref ≈ 439 µA |
| Compensación | Miller, C1 entre base y colector de Q26 |
| Prueba final en PCB | No inversor de ganancia 2: 1,44 Vpp de entrada → 2,88 Vpp de salida a 5 kHz |

## Semana por semana

| Carpeta | Qué se hizo | Archivos |
|---|---|---|
| [`semana-1-espejo-de-corriente`](semana-1-espejo-de-corriente) | Espejo de corriente con 2N3904, Rref = 10 kΩ, RL = 1 kΩ, Vcc = 5 V. Simulado: Iref ≈ 436,7 µA, Io ≈ 450,7 µA. Medido: Iref ≈ 439 µA, Io ≈ 440 µA. | fotos |
| [`semana-2-par-diferencial`](semana-2-par-diferencial) | Par diferencial con carga pasiva y luego activa; simulación y prueba en banco. | LTspice, fotos |
| [`semana-3-carga-activa-y-compensacion`](semana-3-carga-activa-y-compensacion) | 3A: op-amp con carga activa sin compensar; oscila de riel a riel. 3B: compensación Miller; la salida queda estable. | LTspice 3A y 3B, fotos |
| [`semana-4-pcb`](semana-4-pcb) | Esquemático y PCB de una cara, con vistas 3D. La placa se mandó a fabricar con los Gerber de `gerber/`. | Eagle / Fusion Electronics, Gerber, imágenes |
| [`semana-5-6-fabricacion-y-prueba`](semana-5-6-fabricacion-y-prueba) | Soldadura y prueba de la PCB con ganancia 2. | fotos |

## Cómo abrir los archivos

- **Simulaciones (`.asc`)**: LTspice. Usan los modelos 2N3904 / 2N3906 que trae LTspice.
- **PCB**: `eagle/electro-3-pcb.sch` y `.brd` abren en Eagle; `.fsch` y `.fbrd` en Fusion Electronics.
- **Gerber**: `semana-4-pcb/gerber/` tiene las capas (cobre, máscara, serigrafía, pasta y contorno) y el `gerber_job.gbrjob`; se pueden ver en cualquier visor Gerber.

## Equipos de laboratorio

Fuente Protek PL-3005T · generador BK Precision 4040B · osciloscopio Tektronix TBS1072B-EDU.

## Hojas de datos

- [2N3904](https://www.onsemi.com/pdf/datasheet/2n3903-d.pdf) (onsemi)
- [2N3906](https://www.onsemi.com/pdf/datasheet/2n3906-d.pdf) (onsemi)

## Más

- Página del proyecto: https://opampeleciii.netlify.app
