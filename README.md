# SharkieMaker

Generador CAD paramétrico en el navegador para diseñar **engranajes**, **poleas síncronas** y **sprockets** listos para exportar en formato **STEP (AP214)**, diseñado por **ElectroSharks — FTC Team #21544** (Venezuela).

> **Sitio web:** https://sharkiemaker.github.io/

*SharkieMaker is a free, zero-dependency, browser-based parametric CAD generator built by ElectroSharks (FTC #21544) for FTC, FRC, and robotics teams. Configure involute gears, timing pulleys, and roller-chain sprockets in seconds, inspect them in real-time 3D, calculate center-to-center distances, and export exact B-rep `.step` solids ready for Fusion, FreeCAD, SolidWorks, or Onshape.*

---

## Qué hace

Todo el cálculo geométrico y la exportación CAD ocurren **100 % en tu navegador** (sin servidores, cuentas ni instalaciones), dentro de un único archivo HTML autocontenido.

### 1. Engranajes de evolvente real (`.step` sólido B-rep exacto)
- **Formas disponibles:**
  - Recto exterior (`spur`)
  - Helicoidal exterior (`helical`) con ángulo y sentido configurables y módulo normal o transversal
  - Doble hélice (`herringbone`)
  - Corona interna recta y helicoidal (`internal` / `internal-helical`) con espesor de pared exterior ajustable
  - Cremallera lineal (`rack`) con base y perforaciones de montaje lineales opcionales
- **Módulos y pasos diametrales estándar:**
  - `MOD 0.8` (goBILDA, REV metal), `MOD 0.75` (REV plástico), `MOD 1.0` (Studica / ISO)
  - `32 DP` (AndyMark, TETRIX), `24 DP` (VEX V5), `20 DP` (AndyMark, REV ION, WCP), `16 DP` (AndyMark FRC), `12 DP` (VEXpro, WCP), `48 DP` (Actobotics)
  - Serie métrica **ISO 54** (`MOD 0.3` a `MOD 6.0`), pasos **64 / 10 / 8 / 6 DP** y módulo personalizado
- **Ajustes avanzados:** ángulo de presión (`14.5°`, `20°`, `25°`), corrección de perfil `x` y `backlash`.

### 2. Poleas para correas síncronas (12 perfiles)
- **GT2:** `2 mm` (goBILDA, Studica), `3 mm` (REV), `5 mm` (Studica)
- **HTD:** `3 mm` (goBILDA), `5 mm` (goBILDA, AndyMark), `8 mm` (WCP)
- **Trapezoidales imperiales y métricas:** `MXL`, `XL` (AndyMark), `L`, `T2.5`, `T5`, `AT5`
- Bridas opcionales (0, 1 o 2) y holgura de canal ajustable para impresión 3D.

### 3. Sprockets ANSI B29.1 / ISO 606 (10 cadenas)
- `#25` (1/4 in — REV, AndyMark, Studica), `8 mm 05B` (goBILDA), `#35` (3/8 in — AndyMark, VEXpro, WCP)
- Cadenas industriales y métricas: `#40`, `#41`, `#50`, `#60`, `06B`, `08B` y bici `1/2 in` (`081`).

### 4. Ejes, rodamientos y patrones de montaje FTC / FRC
- **Perfiles de eje paramétricos:** redondo, hexagonal, **REX** (`8 mm` y `12 mm`), **en D**, **Doble D** (`dd`), **cuadrado** (VEX `1/8 in` y `1/4 in`), **con chavetero** (`keyed`) y **estriado** (**REV MAXSpline 1/2 in**, servos `25T` y `24T`), además de medidas de rodamientos (`608`, `688`, `R188`, bridado `1/2 in`) y perfiles `A medida` con holgura ajustable.
- **Extras opcionales:** cuello (*hub*) y patrones de tornillos estándar (**goBILDA** `16 mm` y `32 mm`, **REV/AndyMark** `16 mm`, FRC `1.875 in`, **Studica** `24 mm`, **TETRIX**, **Actobotics**, **VEX V5** y personalizado).

### 5. Herramientas integradas de diseño
- **Visor WebGL 3D interactivo:** órbita, desplazamiento (*pan*), zoom con rueda/pellizco, gestos táctiles y de trackpad tipo Mac, y vistas rápidas (`Iso`, `Frente`, `Lado`).
- **Calculadora de centro a centro con diagrama técnico:** calcula distancia entre centros exacta para engranajes externos, coronas internas, altura sobre cremallera, largo comercial de correas y eslabones de cadena con detección visual de colisiones.
- **Errores visuales:** explica gráficamente en pantalla cuando los tornillos chocan con el eje, se salen de la pieza o el eje deja poca pared.
- **Interfaz bilingüe (`ES` / `EN`)** sin recargar la página.

---

## Cómo abrir los archivos `.step`

1. Configura tu pieza y pulsa **Descargar STEP**.
2. Importa el archivo `.step` directamente en tu software CAD:
   - **FreeCAD:** *Archivo -> Abrir* (gratuito y disponible en cualquier región).
   - **Autodesk Fusion:** *Archivo -> Abrir -> Abrir desde mi equipo*.
   - **SolidWorks:** *Archivo -> Abrir* seleccionando formato STEP.
   - **Onshape:** arrastra el `.step` dentro de tu documento o usa *+ -> Import* *(nota: en regiones donde `cad.onshape.com` devuelve `403`, utiliza FreeCAD, Fusion o SolidWorks)*.

---

## Arquitectura

- **Cero dependencias externas de ejecución:** geometría analítica (evolvente cúbica B-spline, curvas circulares/lineales y malla WebGL propia), generador STEP AP214 (`MANIFOLD_SOLID_BREP`) e interfaz autocontenidos en `index.html`.
- No requiere compilación ni backend para generar piezas CAD; incluye `google-apps-script.gs` (plantilla opcional) por si el equipo desea registrar estadísticas de uso en Google Sheets.

---

## Creadores

Desarrollado por **ElectroSharks — FTC Team #21544** (Venezuela) para facilitar el diseño mecánico rápido a equipos de *FIRST Tech Challenge*, *FIRST Robotics Competition* y robótica educativa.

- **Instagram:** [@electrosharks_ftc](https://www.instagram.com/electrosharks_ftc/)
- **Correo:** electrosharksvzla@gmail.com
