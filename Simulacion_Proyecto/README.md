# Simulación de Panadería — Optimización de Inventario (Modelo Newsvendor)

Proyecto de la materia **Simulación II** enfocado en el análisis estadístico de demanda, optimización de inventario mediante el modelo teórico del vendedor de periódicos (*Newsvendor*) y simulación 3D en **AnyLogic** para una panadería artesanal.

## Descripción del Proyecto

El proyecto se divide en tres etapas principales:

1. **Análisis estadístico de datos (`analisis_estadistico_datos.ipynb`):**
   - Utiliza el conjunto de datos **"The Bread Basket"** (Kaggle), compuesto por `20,507` registros y `9,465` transacciones únicas realizadas entre el `2016-10-30` y el `2017-04-09` (`159` días operativos).
   - Selecciona los 5 productos más vendidos: **Bread** (`3,325`), **Cake** (`1,025`), **Pastry** (`856`), **Medialuna** (`616`) y **Cookies** (`540`).
   - Evalúa sobredispersión ($CV > 30\%$, $\text{Var}/\text{Media} > 1$) y segmenta la demanda por tipo de día: **Entre semana (Lun–Vie)** vs. **Fin de semana (Sáb–Dom)**.

2. **Modelo teórico y preparación para simulación (`modelo_teorico.ipynb`):**
   - Define precios de venta ($p$), costos marginales ($c$), valores de salvamento ($s$), costos de carencia ($c_u = p - c$) y costos por excedente ($c_o = c - s$) en `Precios_Panaderia.csv`.
   - Calcula el tamaño óptimo de pedido $Q^*$ mediante la probabilidad crítica $p_c = \frac{c_o}{c_u + c_o}$ y la función de pérdida normal $L(z)$.
   - Prepara `parametros_simulacion.xlsx` para ejecutar $N = 10{,}000$ corridas comparando el supuesto de demanda normal $D \sim \mathcal{N}(\mu, \sigma)$ frente al escenario truncado no negativo $D^+ = \max(D, 0)$.

3. **Simulación 3D en AnyLogic (`Simulacion_Panaderia/`):**
   - Modelo de simulación `Simulacion_Panaderia.alp` con base de datos interna, recursos gráficos 2D (`Imagenes/`) y entorno 3D (`Simulacion_Panaderia/3d/`).

## Estructura del Repositorio

```text
Simulacion_Proyecto/
├── analisis_estadistico_datos.ipynb   # Análisis exploratorio y segmentación de demanda
├── modelo_teorico.ipynb               # Modelo Newsvendor y cálculo de parámetros óptimos
├── bread basket.csv                   # Dataset de transacciones ("The Bread Basket")
├── Precios_Panaderia.csv              # Precios, costos y valores de salvamento por producto
├── parametros_simulacion.xlsx         # Parámetros exportados para la simulación
├── Imagenes/                          # Íconos de productos usados en la interfaz
├── Modelo 3D/                         # Modelos 3D recopilados para la escena
└── Simulacion_Panaderia/              # Proyecto AnyLogic (.alp), base de datos y activos 3D
```

## Créditos y Modelos 3D Utilizados

Los siguientes modelos 3D forman parte de la escena de la panadería (ubicados en `Modelo 3D/` y `Simulacion_Panaderia/3d/`):

### Modelos de terceros (Sketchfab)

- **Commercial Coffee Machine** (`commercial_coffee_machine.glb`)
  - **Autor:** [M.Reslan](https://sketchfab.com/mreslan)
  - **Fuente:** [Sketchfab — Commercial Coffee Machine](https://sketchfab.com/3d-models/commercial-coffee-machine-bab05bc7805d4b0dbc2cdcbb48441956)
  - **Licencia:** [CC-BY-4.0](http://creativecommons.org/licenses/by/4.0/)

- **Minecraft Cash Register** (`minecraft_cash_register.glb`)
  - **Autor:** [fra146](https://sketchfab.com/fra146)
  - **Fuente:** [Sketchfab — Minecraft Cash Register](https://sketchfab.com/3d-models/minecraft-cash-register-666b5fd8d3af4fad80abc870a658f60c)
  - **Licencia:** [CC-BY-NC-4.0](http://creativecommons.org/licenses/by-nc/4.0/)

### Otros modelos y recursos 3D en el proyecto

- `coffeemakerrrr.glb` — Exportado con *Khronos glTF Blender I/O v4.1.62* (sin metadatos de autoría en el archivo).
- `Repisas.glb` — Exportado con *Microsoft GLTF Exporter 2.4.2.8* (sin metadatos de autoría en el archivo).
- `ped_3_m.glb`, `person.dae`, `vending_machine.dae` — Activos 3D integrados en `Simulacion_Panaderia/3d/` para la representación de agentes y mobiliario en AnyLogic.

## Fuente de Datos

- **The Bread Basket** (Kaggle): Registro histórico de transacciones de panadería (`bread basket.csv`).
