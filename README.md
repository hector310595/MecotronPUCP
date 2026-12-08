# Mecotron PUCP

Plataforma didáctica para cursos de Teoría de Control en la PUCP, basada en el Mecotron del grupo MECO de KU Leuven. El hardware se rediseñó desde cero alrededor de un ESP32-S3 y reemplaza al conjunto Arduino Mega 2560 + shield MEGA MECO rev3 por una sola tarjeta.

El robot se usa en dos variantes:

- **Péndulo**: carrito de dos ruedas motrices con un péndulo colgante y un sensor de distancia frontal.
- **Swivel**: carrito con rueda loca y dos sensores de distancia (frontal y lateral).

Con estas variantes los estudiantes trabajan identificación de sistemas, control PID, realimentación de estados y filtros de Kalman sobre un sistema real.

## Qué cambia respecto al MEGA MECO rev3

| | MEGA MECO rev3 (KU Leuven) | Mecotron PUCP |
|---|---|---|
| Controlador | Arduino Mega 2560 + shield | ESP32-S3-WROOM-1 en una sola placa |
| Drivers de motor | Pololu TB6612FNG | 2 × DRV8874 (protecciones integradas, salida de falla) |
| Corriente de motor | LMP8601, ±1,5 A | INA240 bidireccional por canal, ±3 A |
| Alimentación | 12 V por el VIN del Mega | Jack de 12 V con fusible, protección contra inversión, TVS y medición de VMOT |
| Lógica | Reguladores del Mega | Buck TPS54202 a 5 V, selección automática con USB (LM66100) y LDO de 3,3 V |
| PC | USB-B + QRoboticsCenter | USB-C y telemetría inalámbrica, con herramientas en Python y MATLAB |
| Sensores extra | — | IMU LSM6DS3TR-C, puerto Qwiic (I²C) y entrada analógica auxiliar |

La placa conserva el contorno y los agujeros de montaje del Arduino Mega R3, así que se monta en los chasis existentes sin modificarlos. Los conectores de motor/encoder mantienen el orden de pines original, y el puerto del péndulo acepta tanto el potenciómetro original como un encoder magnético.

Los encoders de 5 V pasan por filtros RC y un 74LVC14 antes de llegar al ESP32-S3. Los sensores IR Sharp se escalan al rango del ADC.

## Estado

| Parte | Estado |
|---|---|
| Arquitectura, selección de componentes y BOM | Cerradas |
| Esquemático principal | Rev A |
| PCB principal | Pendiente |
| Placa del encoder del péndulo | Pendiente |
| Firmware y herramientas de PC | Pendiente |

La primera versión se ensambla en Lima con esténcil y horno de reflujo. Todos los componentes se eligieron del catálogo LCSC para poder pasar después al ensamblaje de JLCPCB sin rediseñar.

## Contenido del repositorio

```
mecotron_pucp/          Proyecto KiCad 10 de la placa principal
├── mecotron_pucp.kicad_pro
├── mecotron_pucp.kicad_sch     Hoja raíz (diagrama de bloques)
├── power_in.kicad_sch          Entrada de 12 V y protecciones
├── Power_Logic.kicad_sch       5 V y 3,3 V
├── usb.kicad_sch               USB-C
├── mcu.kicad_sch               ESP32-S3, reset/boot, LEDs, habilitación de motores
├── Motor_A.kicad_sch           Driver y sensado de corriente (se usa para A y B)
├── io.kicad_sch                Encoders, sensores IR, péndulo, IMU, Qwiic
├── mecotron_pucp.kicad_pcb
├── PUCP.kicad_wks              Plantilla de hoja
└── Library/                    Símbolos, footprints y modelos 3D propios
```

## Cómo abrir el proyecto

1. Instalar [KiCad 10](https://www.kicad.org/download/).
2. Clonar el repositorio:
   ```
   git clone https://github.com/hector310595/MecotronPUCP.git
   ```
3. Abrir `mecotron_pucp/mecotron_pucp.kicad_pro`.

Las librerías del proyecto usan rutas relativas (`${KIPRJMOD}/Library/...`), así que no hay que configurar nada más. El resto de componentes viene de las librerías estándar de KiCad.

Los Gerbers, la BOM y los archivos de posición de cada revisión fabricada se publicarán en [Releases](https://github.com/hector310595/MecotronPUCP/releases).

## Créditos

El Mecotron original y su material de curso son del grupo MECO del Departamento de Ingeniería Mecánica de KU Leuven ([meco-group/mecotron](https://github.com/meco-group/mecotron)). Este rediseño se desarrolla en la especialidad de Ingeniería Mecatrónica de la Pontificia Universidad Católica del Perú.

## Licencia

El hardware se publica bajo la [CERN Open Hardware Licence v2 – Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0). Se puede usar, modificar, fabricar y vender. Si se distribuye una versión modificada, sus fuentes deben publicarse bajo la misma licencia.
