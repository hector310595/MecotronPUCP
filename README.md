# Mecotron PUCP

Plataforma didáctica para cursos de Teoría de Control en la PUCP, basada en el Mecotron del grupo MECO de KU Leuven. El hardware se rediseñó desde cero alrededor de un ESP32-S3 y reemplaza al conjunto Arduino Mega 2560 + shield MEGA MECO rev3 por una sola tarjeta.

El robot se usa en dos variantes:

- **Péndulo**: carrito de dos ruedas motrices con un péndulo colgante y un sensor de distancia frontal.
- **Swivel**: carrito con rueda loca y dos sensores de distancia (frontal y lateral).

Con estas variantes los estudiantes trabajan identificación de sistemas, control PID, realimentación de estados y filtros de Kalman con el propio robot.

## Qué cambia respecto al MEGA MECO rev3

| | MEGA MECO rev3 (KU Leuven) | Mecotron PUCP |
|---|---|---|
| Controlador | Arduino Mega 2560 + shield | ESP32-S3-WROOM-1 en una sola placa |
| Drivers de motor | Pololu TB6612FNG | 2 × DRV8874 (protecciones integradas, salida de falla) |
| Corriente de motor | LMP8601, ±1,5 A | INA240 bidireccional por canal, hasta 2,8 A en ambos sentidos |
| Alimentación | 12 V por el VIN del Mega | Jack de 12 V con fusible, protección contra inversión, TVS y medición de VMOT |
| Lógica | Reguladores del Mega | Buck TPS54202 a 5 V, selección automática con USB (LM66100) y LDO de 3,3 V |
| PC | USB-B + QRoboticsCenter | USB-C y telemetría inalámbrica, con herramientas en Python y MATLAB |
| Sensores extra | — | IMU LSM6DS3TR-C, puerto Qwiic (I²C) y entrada analógica auxiliar |

La placa conserva el contorno del Arduino Mega R3 y cuatro de sus agujeros de montaje, así que se monta en los chasis existentes sin modificarlos. Los conectores de motor siguen el orden del cable de los motores JGA25-370 (M+, GND, encoder A, encoder B, 5 V, M−), que no es el del MEGA MECO rev3. El puerto del péndulo acepta tanto el potenciómetro original como un encoder magnético.

Los encoders de 5 V pasan por filtros RC y un 74LVC14 antes de llegar al ESP32-S3. Los sensores IR Sharp se escalan al rango del ADC.

## La placa

| | |
|---|---|
| Dimensiones | 101,6 × 53,34 mm, 1,6 mm de espesor |
| Capas | 4 (señal y potencia, GND, 3,3 V y VMOT, señal), stackup JLC04161H-7628 |
| Acabado | ENIG |
| Componentes | 164 montados, 108 en la cara superior y 56 en la inferior |
| Entrada | 12 V por el jack J1. La bornera J2 es una alternativa y no se monta |

El esquemático y la placa son los mismos para las dos variantes. El IMU (U13) solo hace falta en el Swivel.

## Estado

| Parte | Estado |
|---|---|
| Arquitectura, selección de componentes y BOM | Cerradas |
| Esquemático principal | Rev A, terminado |
| PCB principal | Rev A, diseño terminado. Todavía no se ha fabricado ni probado |
| Placa del encoder del péndulo | Pendiente |
| Firmware y herramientas de PC | Pendiente |

Las primeras placas servirán para probar el diseño y se ensamblarán en Lima, con dos esténciles (uno por cara) y horno de reflujo. Todos los componentes se eligieron del catálogo LCSC para poder pasar después al ensamblaje de JLCPCB sin rediseñar.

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
├── mecotron_pucp.kicad_dru     Reglas de diseño adicionales
├── PUCP.kicad_wks              Plantilla de hoja del esquemático
├── PUCP_PCB.kicad_wks          Plantilla de hoja de los planos de la PCB
├── ibom.config.ini             Configuración de InteractiveHtmlBom
├── board2pdf.config.ini        Configuración de Board2Pdf
├── fabrication-toolkit-options.json   Configuración de Fabrication Toolkit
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

## Archivos de fabricación

Los archivos de cada revisión se publican en [Releases](https://github.com/hector310595/MecotronPUCP/releases): Gerbers y taladros, lista de componentes con códigos LCSC, posiciones, BOM interactiva para el ensamblaje y los planos en PDF del esquemático y de la PCB.

Para volver a generarlos desde KiCad se usan estos complementos, que se instalan desde el *Plugin and Content Manager*:

- [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom), para la BOM interactiva.
- [Board2Pdf](https://gitlab.com/dennevi/Board2Pdf), para los planos de la PCB. Necesita la API de KiCad activada en *Preferences > Plugins*.
- [Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit), para los Gerbers, los taladros y las posiciones.

El PDF del esquemático se genera con *File > Plot* en el editor de esquemáticos. Después de usar InteractiveHtmlBom o Fabrication Toolkit conviene cerrar la placa sin guardar, porque Fabrication Toolkit deja cambiados algunos ajustes de la máscara de soldadura.

## Créditos

El Mecotron original y su material de curso son del grupo MECO del Departamento de Ingeniería Mecánica de KU Leuven ([meco-group/mecotron](https://github.com/meco-group/mecotron)). Este rediseño se desarrolla en la especialidad de Ingeniería Mecatrónica de la Pontificia Universidad Católica del Perú.

## Licencia

El hardware se publica bajo la [CERN Open Hardware Licence v2 – Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0). Se puede usar, modificar, fabricar y vender. Si se distribuye una versión modificada, sus fuentes deben publicarse bajo la misma licencia.
