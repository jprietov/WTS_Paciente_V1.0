# WTS – Wearable Triage & Survival Kit · Nodo TX (Paciente V1.0)

Proyecto de hardware en **KiCad 9** del nodo TX (paciente) del sistema WTS,
desarrollado en la asignatura de Diseño Electrónico – Universidad Nacional de Colombia.

## Contenido

| Archivo | Descripción |
|---|---|
| `WTS_Paciente_V1.0.kicad_pro` | Archivo de proyecto: configuración general, clases de red y reglas ERC/DRC. |
| `WTS_Paciente_V1.0.kicad_sch` | Esquemático (hoja raíz). |
| `WTS_Paciente_V1.0.kicad_pcb` | Placa de circuito impreso (vacía, pendiente de layout). |
| `WTS_Paciente_V1.0.kicad_prl` | Preferencias locales del proyecto (ventanas, capas visibles, etc.). |

## Resumen del esquemático

- 36 símbolos colocados (aún sin cablear):
  - 1 × conector Raspberry Pi 2/3
  - 1 × MOSFET `IRLZ44N`
  - 1 × interruptor SPST
  - 2 × bornes de tornillo 1×2
  - 1 × conector 1×08, 4 × conectores 1×04, 8 × conectores 1×01
  - 3 × condensadores, 2 × resistencias
  - 13 × símbolos de GND
- Bibliotecas estándar de KiCad: `Device`, `Connector`, `power`, `Transistor_FET`, `Switch`.

## Cómo abrir el proyecto

1. Instala KiCad 9 o superior: https://www.kicad.org/download/
2. Clona este repositorio.
3. Abre `WTS_Paciente_V1.0.kicad_pro` desde KiCad (o el esquemático / PCB directamente).

---

_Contenido importado desde el archivo `WTS_Paciente_V1.0.zip`._
