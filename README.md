# Tecnicas de Regresion e Interpolacion Espacial: Conjunto de Datos del Río Mosa (Meuse)

Este repositorio contiene un análisis exploratorio y espacial desarrollado en Jupyter Notebook sobre el clásico conjunto de datos **Meuse**, el cual registra las concentraciones de metales pesados en la capa superficial del suelo y diversas variables ambientales en la llanura aluvial del río Mosa, cerca de la localidad de Stein (Países Bajos).

## 📊 Vista rápida del Notebook

* **[Ver Notebook interactivo en nbviewer](https://nbviewer.org/github/Gio0938/Tecnicas-de-Regresion-e-Interpolacion-Espacial/blob/main/tecnicas-de-regresion-e-interpolacion-espacial.ipynb)**

---

## 🌍 Descripción del Dataset

Los datos provienen de muestras compuestas recolectadas en parcelas de aproximadamente $15\text{ m} \times 15\text{ m}$ (155 observaciones en total). El sistema de coordenadas utilizado corresponde al sistema topográfico neerlandés **Rijksdriehoek (RDH / EPSG:28992)**.

### Diccionario de Variables

| Variable      | Tipo       | Descripción                                                                                           | Unidad / Categorías                                                                                    |
|:------------- |:---------- |:----------------------------------------------------------------------------------------------------- |:------------------------------------------------------------------------------------------------------ |
| **`x`**       | Numérica   | Coordenada Este (Easting) en sistema RDH                                                              | Metros (`m`)                                                                                           |
| **`y`**       | Numérica   | Coordenada Norte (Northing) en sistema RDH                                                            | Metros (`m`)                                                                                           |
| **`cadmium`** | Numérica   | Concentración de cadmio en suelo superficial *(valores cero desplazados a 0.2)*                       | `mg/kg` (ppm)                                                                                          |
| **`copper`**  | Numérica   | Concentración de cobre en suelo superficial                                                           | `mg/kg` (ppm)                                                                                          |
| **`lead`**    | Numérica   | Concentración de plomo en suelo superficial                                                           | `mg/kg` (ppm)                                                                                          |
| **`zinc`**    | Numérica   | Concentración de zinc en suelo superficial                                                            | `mg/kg` (ppm)                                                                                          |
| **`elev`**    | Numérica   | Elevación relativa sobre el lecho local del río                                                       | Metros (`m`)                                                                                           |
| **`dist`**    | Numérica   | Distancia normalizada al río Mosa (derivada de `meuse.grid`, precisión 20 m)                          | Rango `[0, 1]`                                                                                         |
| **`dist.m`**  | Numérica   | Distancia al río Mosa obtenida durante el levantamiento en campo                                      | Metros (`m`)                                                                                           |
| **`om`**      | Numérica   | Contenido de materia orgánica en el suelo                                                             | Porcentaje (`%` o `kg/100 kg`)                                                                         |
| **`ffreq`**   | Categórica | Clase de frecuencia de inundación                                                                     | `1`: 1 vez cada 2 años<br>`2`: 1 vez cada 10 años<br>`3`: 1 vez cada 50 años                           |
| **`soil`**    | Categórica | Tipo de suelo (mapa 1:50,000 de los Países Bajos)                                                     | `1`: Rd10A (Fluvisol gléyico)<br>`2`: Rd90C/VII (Fluvisol háplico)<br>`3`: Bkd26/VII (Luvisol háplico) |
| **`lime`**    | Binaria    | Presencia de caliza (prueba de campo con HCl al 5%)                                                   | `0`: Ausente<br>`1`: Presente                                                                          |
| **`landuse`** | Categórica | Clase de uso de suelo *(ej. `W`: pastizal, `Ah`/`Am`/`Ab`: agricultura, `B`: bosque, `Fw`: frutales)* | Códigos de clase                                                                                       |

### Notas Metodológicas

* **Identificadores:** Los nombres de fila (`row.names`) corresponden al número original de muestra.
* **Escala cartográfica:** Las unidades de suelo fueron mapeadas con un ancho mínimo de delineación de $150\text{ m}$, generalizando ligeramente el paisaje.
* **Nivel freático:** Las unidades `Rd90C` y `Bkd26` presentan aguas subterráneas a $>80\text{ cm}$ de profundidad en invierno y $>120\text{ cm}$ en verano.

---

## 🛠️ Requisitos y Ejecución

Para ejecutar este notebook de manera local, asegúrate de tener instalados los siguientes paquetes:

```bash
# Si usas Python:
pip install jupyter pandas numpy matplotlib seaborn geopandas pykrige

# Si usas R (mediante kernel IRkernel):
install.packages(c("sp", "gstat", "ggplot2"))
```

1. Clona este repositorio:

   ```bash
   git clone https://github.com/Gio0938/Tecnicas-de-Regresion-e-Interpolacion-Espacial.git
   ```
2. Inicia Jupyter Notebook o JupyterLab:

   ```bash
   jupyter notebook
   ```
3. Abre el archivo `tecnicas-de-regresion-e-interpolacion-espacial.ipynb` y ejecuta las celdas en orden.

---

## 📚 Referencias Bibliográficas

* **Rikken, M. G. J., & Van Rijn, R. P. G. (1993).** *Soil pollution with heavy metals - an inquiry into spatial variation, cost of mapping and the risk evaluation of copper, cadmium, lead and zinc in the floodplains of the Meuse west of Stein, the Netherlands.* Doctoraalveldwerkverslag, Dept. of Physical Geography, Utrecht University.
* **Burrough, P. A., & McDonnell, R. A. (1998).** *Principles of Geographical Information Systems.* Oxford University Press.
* **Stichting voor Bodemkartering (STIBOKA) (1970).** *Bodemkaart van Nederland: Blad 59 Peer, Blad 60 West en 60 Oost Sittard: schaal 1 : 50 000.* Wageningen, STIBOKA.
* Documentación original del paquete `sp` / `gstat`: [gstat.org](http://www.gstat.org/)
