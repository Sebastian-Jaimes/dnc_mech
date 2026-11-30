# Fuente del diseño mecánico

Todo lo de SolidWorks vive en Windows (`C:`), nunca en Linux. Este repo solo guarda exportes liberados y su documentación.

- **Ubicación de la fuente:** `C:\…\dnc_mech\` ⚠️ completar
- **Revisión de la fuente:** debe coincidir con la última carpeta de `exports/`.
- **Al liberar:** exportar STEP y planos PDF a `exports/rev-<X>/`, anotar en el `CHANGELOG` y etiquetar (`rev-<X>`).

## Material heredado del repo `DroneNavigationController`

Quedó en ese repo (etiqueta `monorepo-final`, carpeta `hardware/`) y en el respaldo `~/dev/_archivo/DroneNavigationController-monorepo.git`. No se copió aquí porque mezcla fuente propia y modelos de terceros:

| Ruta en el repo anterior | Qué es | Destino sugerido |
|---|---|---|
| `hardware/3d_models/Drone_Frame_Owner/` (`Brazo.SLDPRT`, `Rahmen.SLDASM`, tornillería `.ipt`) | Brazo propio y ensamble del frame | Fuente a `C:`; exportes STEP/STL a `exports/` al liberar ⚠️ confirmar cuáles son propios |
| `hardware/3d_models/Drone Frame/` (`*.SLDPRT`, `Arm.STL`, `Rahmen.STEP`) | Frame base | ⚠️ confirmar si es propio o de terceros |
| `hardware/3d_models/zmr250-quadcopter-frame/` | Frame ZMR250 de terceros | Fuera de git; enlazar el origen |
| `hardware/3d_models/brushless-*` | Motores 1806 de terceros | Fuera de git; enlazar el origen |
| `hardware/3d_models/3D/` | STEP de componentes electrónicos | Librería global de KiCad (KICAD-002) |
| `electronics/TopPlate.DXF` | Contorno de la placa superior del frame | `exports/` si es propio |
