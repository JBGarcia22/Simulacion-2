![Portada — Simulación de Panadería](Img-Vids/portada.png)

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
   - Prepara `parametros_simulacion.xlsx` para ejecutar $N = 1{,}000{,}$ corridas comparando el supuesto de demanda normal $D \sim \mathcal{N}(\mu, \sigma)$ frente al escenario truncado no negativo $D^+ = \max(D, 0)$.

3. **Simulación 3D en AnyLogic (`Simulacion_Panaderia/`):**
   - Modelo de simulación `Simulacion_Panaderia.alp` con base de datos interna, recursos gráficos 2D (`Imagenes/`) y entorno 3D (`Simulacion_Panaderia/3d/`).

## Desarrollo

### 1. Modelo matemático y su aplicación

En un establecimiento donde los productos son perecederos y la demanda diaria $D$ es incierta, los gastos por mermas (Producto no vendido) y el costo de oportunidad por faltantes afectan la utilidad del establecimiento. Para encontrar la cantidad optima de produccion se utiliza el **modelo del vendedor de periódicos (*Newsvendor*)**, un modelo de inventarios en los que no hay posibilidad de reorden (Los productos pueden guardarse para el periodo siguiente) cuyo objetivo es encontrar la cantidad óptima $Q^*$ que maximiza la ganancia diaria esperada.

Para cada producto se definen tres parámetros económicos: 

* precio de venta ($p$)
* costo de producción ($c$) 
* valor de recuperación o salvamento ($s$) 

de los cuales se obtienen los dos costos de decisión:

- **Costo por faltante** ($c_u = p - c$): ganancia que se deja de percibir por cada unidad demandada que no se pudo atender.
- **Costo por excedente** ($c_o = c - s$): pérdida neta por cada unidad producida que sobró al cierre.

El balance entre ambos riesgos determina la probabilidad crítica $p_c = \frac{c_o}{c_u + c_o}$. Asumiendo que la demanda diaria sigue una distribución normal con media $\mu$ y desviación estándar $\sigma$, el pedido óptimo se calcula como:

$$Q^* = \mu + z \cdot \sigma$$

donde $z$ es el valor de la distribución normal estándar que permite cubrir una proporción $1 - p_c = \frac{c_u}{c_u + c_o}$ de los días sin agotar inventario.

**Aplicación en el proyecto:**

- **Segmentación de la demanda:** Se estiman $\mu$ y $\sigma$ de forma independiente para cada uno de los 5 productos y para dos tipos de jornada (**entre semana** y **fin de semana**), reflejando el aumento de consumo en sábados y domingos.
- **Evaluación analítica:** Con cada $Q^*$ se calculan las ventas esperadas, los faltantes, los sobrantes y la ganancia diaria esperada:

$$E[\Pi(Q^\*)] = p \cdot E[\text{Ventas}] + s \cdot E[\text{Sobrante}] - c \cdot Q^\*$$

- **Validación mediante simulación:** Los parámetros resultantes se cargan en **AnyLogic** para simular miles de jornadas y verificar que el desempeño promedio del sistema coincide con el resultado teórico, evaluando tanto la aproximación normal directa ($D$) como el escenario más realista sin demandas negativas ($D^+ = \max(D, 0)$).

---

Para validar la implementación en **AnyLogic**, se contrastaron los resultados analíticos del modelo calculados en `modelo_teorico.ipynb` contra las simulaciones registradas en `Img-Vids/` para los cuatro escenarios evaluados: **Entre semana (Lun–Vie)** y **Fin de semana (Sáb–Dom)**, tanto bajo el supuesto de **demanda normal pura** ($D \sim \mathcal{N}(\mu, \sigma)$) como bajo **demanda normal censurada en cero** ($D^+ = \max(D, 0)$).


En la simulacion se determina la demanda al inicio del día (Asi como las metricas de venta, faltante y sobrantes) y la animacion se ejecuta siguiendo esa demanda. Cada agente muestra el producto que compró y si las existencias se agotaron una X aparece indicando faltante. 


https://github.com/user-attachments/assets/d1d98082-592f-4395-a80f-6dec785f35e4



### 2. Validación global de la utilidad diaria esperada

La siguiente tabla compara el *benchmark* teórico $E[\Pi]$ y su intervalo de confianza al 95% (para $N = 10{,}000$ días) contra la utilidad total promedio observada en la simulación:

| Escenario | Benchmark teórico $E[\Pi]$ | Desv. Est. diaria (SD) | IC 95% esperado ($N = 10{,}000$) | Simulación AnyLogic | Diferencia | Validación |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entre semana — Normal pura** | 423.17 | 213.01 | 418.99 – 427.34 (±4.18) | **423.30** | +0.13 (+0.03%) | Dentro del IC 95% |
| **Fin de semana — Normal pura** | 629.56 | 329.64 | 623.10 – 636.02 (±6.46) | **629.94** | +0.38 (+0.06%) | Dentro del IC 95% |
| **Entre semana — Censurada en 0** | 437.83 | 190.60 | 434.09 – 441.56 (±3.74) | **438.11** | +0.28 (+0.06%) | Dentro del IC 95% |
| **Fin de semana — Censurada en 0** | 649.02 | 291.51 | 643.31 – 654.74 (±5.71) | **649.14** | +0.12 (+0.02%) | Dentro del IC 95% |

En los cuatro escenarios la utilidad simulada converge prácticamente al valor teórico exacto, con desviaciones menores al `0.06%` y holgadamente dentro de los intervalos de confianza al 95%.

---

### 3. Comparación por producto — Escenario Normal pura ($D \sim \mathcal{N}(\mu, \sigma)$)

#### Entre semana (Lun–Vie)

![Resultados de simulación — Normal pura Entre semana](Img-Vids/Normal_LV.png)

| Producto (`Notebook` / `AnyLogic`) | Ventas Teóricas | Ventas Simuladas | Faltante Teórico | Faltante Simulado | Sobrante Teórico | Sobrante Simulado |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bread** / Pan | 17.005 | 17.00 | 1.508 | 1.51 | 3.975 | 3.98 |
| **Cake** / Pastel | 3.778 | 3.78 | 1.638 | 1.64 | 1.154 | 1.15 |
| **Pastry** / Hojaldra | 4.359 | 4.36 | 0.650 | 0.65 | 2.199 | 2.20 |
| **Medialuna** / Medialuna | 2.637 | 2.64 | 0.363 | 0.36 | 2.002 | 2.00 |
| **Cookies** / Galleta | 3.120 | 3.12 | 0.402 | 0.40 | 1.944 | 1.94 |

Los valores de ventas, faltantes y sobrantes simulados coinciden con la tabla teórica de `modelo_teorico.ipynb` hasta la segunda cifra decimal en todos los productos, confirmando la correcta implementación de las distribuciones y la regla de pedido óptimo $Q^*$.

#### Fin de semana (Sáb–Dom)

![Resultados de simulación — Normal pura Fin de semana](Img-Vids/Normal_SD.png)

| Producto (`Notebook` / `AnyLogic`) | Ventas Teóricas | Ventas Simuladas | Faltante Teórico | Faltante Simulado | Sobrante Teórico | Sobrante Simulado |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bread** / Pan | 24.660 | 24.67 | 2.145 | 2.15 | 5.653 | 5.65 |
| **Cake** / Pastel | 6.205 | 6.21 | 2.773 | 2.78 | 1.954 | 1.95 |
| **Pastry** / Hojaldra | 5.635 | 5.63 | 0.669 | 0.67 | 2.265 | 2.27 |
| **Medialuna** / Medialuna | 5.435 | 5.43 | 0.587 | 0.59 | 3.241 | 3.24 |
| **Cookies** / Galleta | 2.706 | 2.71 | 0.381 | 0.38 | 1.842 | 1.84 |

Al igual que entre semana, el incremento de demanda de fin de semana (especialmente en **Bread**, **Cake** y **Medialuna**) se reproduce con precisión en la simulación, manteniendo diferencias máximas de `0.01` unidades por producto.

---

### 4. Comparación por producto — Escenario Normal censurada en 0 ($D^+ = \max(D, 0)$)

Al truncar la demanda negativa en cero ($D^+ = \max(D, 0)$), se elimina la cola izquierda no física de la distribución normal. Esto mantiene **inalterados los faltantes** (pues dependen solo de $D > Q^*$), pero **incrementa las ventas esperadas y reduce los sobrantes** en los productos con mayor coeficiente de variación ($CV$), elevando la utilidad diaria esperada en `+$14.66` entre semana y `+$19.46` en fin de semana respecto al modelo normal puro.

#### Entre semana (Lun–Vie) — Normal censurada vs. Normal pura

![Resultados de simulación — Normal censurada Entre semana](Img-Vids/NormalCens_LV.png)

| Producto (`Notebook` / `AnyLogic`) | Ventas (Normal pura) | Ventas (Censurada en 0) | Faltante (Normal pura) | Faltante (Censurada en 0) | Sobrante (Normal pura) | Sobrante (Censurada en 0) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bread** / Pan | 17.00 | 17.01 | 1.51 | 1.51 | 3.98 | 3.97 |
| **Cake** / Pastel | 3.78 | 3.87 | 1.64 | 1.64 | 1.15 | 1.06 |
| **Pastry** / Hojaldra | 4.36 | 4.44 | 0.65 | 0.65 | 2.20 | 2.12 |
| **Medialuna** / Medialuna | 2.64 | 2.76 | 0.36 | 0.36 | 2.00 | 1.88 |
| **Cookies** / Galleta | 3.12 | 3.20 | 0.40 | 0.40 | 1.94 | 1.86 |

#### Fin de semana (Sáb–Dom) — Normal censurada vs. Normal pura

![Resultados de simulación — Normal censurada Fin de semana](Img-Vids/NormalCens_SD.png)

| Producto (`Notebook` / `AnyLogic`) | Ventas (Normal pura) | Ventas (Censurada en 0) | Faltante (Normal pura) | Faltante (Censurada en 0) | Sobrante (Normal pura) | Sobrante (Censurada en 0) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bread** / Pan | 24.67 | 24.66 | 2.15 | 2.14 | 5.65 | 5.65 |
| **Cake** / Pastel | 6.21 | 6.37 | 2.78 | 2.77 | 1.95 | 1.79 |
| **Pastry** / Hojaldra | 5.63 | 5.67 | 0.67 | 0.67 | 2.27 | 2.23 |
| **Medialuna** / Medialuna | 5.43 | 5.54 | 0.59 | 0.59 | 3.24 | 3.13 |
| **Cookies** / Galleta | 2.71 | 2.81 | 0.38 | 0.38 | 1.84 | 1.74 |

En ambos periodos se observa que **Bread** prácticamente no cambia al censurar en cero (al tener un $CV \approx 34\%$, la probabilidad de $D < 0$ es despreciable), mientras que **Cake**, **Medialuna**, **Cookies** y **Pastry** ($CV$ entre $52\%$ y $81\%$) reflejan el mayor ajuste positivo en ventas y la reducción equivalente en sobrantes, convergiendo exactamente a los *benchmarks* teóricos de `437.83` (simulado `438.11`) y `649.02` (simulado `649.14`).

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

- **Coffee Maker** (`coffeemakerrrr.glb`)
  - **Autor:** [liabooo](https://sketchfab.com/liabooo)
  - **Fuente:** [Sketchfab — Coffee Maker](https://skfb.ly/pDtnO)
  - **Licencia:** [CC-BY-4.0](http://creativecommons.org/licenses/by/4.0/)

- **Commercial Coffee Machine** (`commercial_coffee_machine.glb`)
  - **Autor:** [M.Reslan](https://sketchfab.com/mreslan)
  - **Fuente:** [Sketchfab — Commercial Coffee Machine](https://sketchfab.com/3d-models/commercial-coffee-machine-bab05bc7805d4b0dbc2cdcbb48441956)
  - **Licencia:** [CC-BY-4.0](http://creativecommons.org/licenses/by/4.0/)

- **Minecraft Cash Register** (`minecraft_cash_register.glb`)
  - **Autor:** [fra146](https://sketchfab.com/fra146)
  - **Fuente:** [Sketchfab — Minecraft Cash Register](https://sketchfab.com/3d-models/minecraft-cash-register-666b5fd8d3af4fad80abc870a658f60c)
  - **Licencia:** [CC-BY-NC-4.0](http://creativecommons.org/licenses/by-nc/4.0/)

### Modelos propios

- **Repisas** (`Repisas.glb`) — Diseño propio.

### Otros recursos 

- `ped_3_m.glb`, `person.dae`, `vending_machine.dae` — Activos 3D integrados en `Simulacion_Panaderia/3d/` para la representación de agentes y mobiliario en AnyLogic.

- Imagenes de referencia `/Imagenes` creadas con inteligencia artificial generativa.

## Fuente de Datos

- **The Bread Basket** (Kaggle): Registro histórico de transacciones de panadería (`bread basket.csv`).
