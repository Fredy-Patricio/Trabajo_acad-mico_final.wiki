## 4.1 Pasos para crear el primer dataset definitivo

* Instalación de librerías de análisis de datos
 import numpy as np
 import pandas as pd

* Librerias de visualización
  import matplotlib.pyplot as plt
  import seaborn as sns
  from PIL.ImageColor import colormap
  %matplotlib inline
#import pygwalker as pyg
  from bokeh.plotting import figure, output_notebook, show #que muestra el dibujo en el libro
  from bokeh.models import ColumnDataSource
  from bokeh.models.tools import HoverTool

#libreria manejo de base de datos
import sqlite3

#ignore warnings
import warnings
warnings.filterwarnings('ignore')


Se procede a guardar el dataframe en un nuevo archivo .csv final que se usara como la primera fuente de datos

data.to_csv('data.csv', sep=';')

## 4.2 Pasos para crear el segundo dataset definitivo
Importacion de librerias utilizadas import sqlite3 import pandas as pd from faker import Faker import unicodedata import random`
Creación de listas con datos personales de 500000 estudiantes.

## 4.3 Pasos para manipular las dos fuentes de datos
Leer la primera fuente de datos del archivo "data.csv"
articulos = pd.read_csv("DatosCSV/data.csv", sep=";")
Leer la base de datos de sqlite
conn = sqlite3.connect("DatosSQL/students.db")
alumnos = pd.read_sql("select * from personal_data", con=conn)
conn.close()
Unir las dos fuentes de datos con respecto al ID del Alumno
datos = pd.merge(articulos, alumnos, on="AlumnoID")