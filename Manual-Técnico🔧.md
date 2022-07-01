<br> <p align="center">
    <span>
      <a href="#" target="blank"><img src="https://github.com/dannielarenderos/WebMappingMunicipiosRiosCerrosES/blob/main/img/CrimeReporterLOGO.png" width="500" alt="Crime Reporter SV" /></a>
    </span>
    <br/> 
</p>

## Índice

1. [Bases teóricas ](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#1-bases-te%C3%B3ricas)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1. [Suport Vector Machine (SVM)](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#11-suport-vector-machine-svm)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - [**Hiperparametros en SVR.**](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#hiperparametros-en-svr)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2. [Support-Vector Regression (SVR)](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#12-support-vector-regression-svr)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2.1. [Ventajas de SVR](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#121-ventajas-de-svr)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2.2. [Desventajas de SVR](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#122-desventajas-de-svr)

2. [Implementación del Support-Vector Regression en Crime Reporter SV.](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#2-implementaci%C3%B3n-del-support-vector-regression-en-crime-reporter-sv)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. [Desarrollo del modelo](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#21-desarrollo-del-modelo)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.1. [Librerías necesarias](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#211-librer%C3%ADas-necesarias)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.2. [Lectura y limpieza de datos](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#212-lectura-y-limpieza-de-datos)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.3. [Modelo de predicción de homicidios dado un año con SVR.](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#213-modelo-de-predicci%C3%B3n-de-homicidios-dado-un-a%C3%B1o-con-svr)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2. [Desarrollo de la página web](https://github.com/CesarRosales16/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico-%F0%9F%94%A7/#22-desarrollo-de-la-p%C3%A1gina-web)

3.[Herramientas Nuevas](https://github.com/ReneMel/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico%F0%9F%94%A7#3-herramientas-nuevas)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1. [Tweetpy](https://github.com/ReneMel/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico%F0%9F%94%A7#31-tweetpy)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2. [Wit. Ai](https://github.com/ReneMel/CrimeReporter-SV/wiki/Manual-T%C3%A9cnico%F0%9F%94%A7#32-wit-ai)

# 1. Bases teóricas
## 1.1 Suport Vector Machine (SVM)
En el aprendizaje automático, las máquinas de vectores de soporte, en inglés, _Support Vector Machine (SVM)_, son modelos de aprendizaje supervisado con algoritmos de aprendizaje asociados que analizan los datos para el análisis de clasificación y regresión. En el caso de la regresión con vectores de soporte o apoyo, la línea que se requiere para ajustar los datos se denomina **hiperplano**, en ingles, _hyperplane_ y al modelo se le conoce como _**Support Vector Regression (SVR)**_.

El objetivo de este tipo de algoritmo es encontrar un hiperplano en un espacio n-dimensional que clasifique claramente los puntos de datos. Los puntos de datos a ambos lados del hiperplano que están más cerca del mismo se denominan _vectores de soporte_, e influyen directamente en la posición y orientación del hiperplano.

### **Hiperparametros en SVR.**

**1. Hiperplano:** Los hiperplanos son límites de decisión que se utilizan para predecir la salida del algoritmo.

**2. Núcleo:** En inglés kernel, es un conjunto de funciones matemáticas que toma los valores de entrada y los transforma en la forma requerida. Generalmente se utilizan para encontrar un hiperplano en el espacio dimensional superior. Los núcleos más utilizados son el lineal (linear), el polinómico (poly), la función de base radial (rbf), por sus siglas en ingles, y el sigmoide. Por defecto, se utiliza el RBF como núcleo y cada uno se utiliza en función del conjunto de datos.

**3. Líneas límite:** Son las dos líneas que se dibujan alrededor del hiperplano a una distancia de `ε` (épsilon). Se utiliza para crear un margen entre los puntos de datos.

## 1.2 Support-Vector Regression (SVR)
La idea básica de SVR es encontrar la línea de mejor ajuste. En SVR, la línea de mejor ajuste es el hiperplano que tiene el máximo número de puntos. Similar a como se puede apreciar en la imagen:


<p align="center">
  <img src="https://github.com/CesarRosales16/CrimeReporter-SV/blob/main/img/SVR-model.gif" alt="Support Vector Regression (SVR). Imagen de Semspirit"/>
</p>

<p align="center">Support Vector Regression (SVR). Imagen de referencia de:
<a href="http://www.semspirit.com/artificial-intelligence/machine-learning/regression/support-vector-regression/support-vector-regression-in-r/">Sem Spirit</a>.
</p>



A diferencia de otros modelos de regresión que tratan de minimizar el error entre el valor real y el predicho, el SVR trata de ajustar la mejor línea dentro de un valor límite. El valor del límite es la distancia entre el hiperplano y la línea límite. La complejidad del tiempo de ajuste de SVR es más que cuadrática `O(f(n)) > O(n^2)` con el número de muestras, lo que hace que sea difícil de escalar a conjuntos de datos con más de de 10,000 resgistros, según la propia documentación de `scikit-learn`.

Para conjuntos de datos grandes, se utiliza el SVR lineal o el regresor SGD. El SVR lineal proporciona una implementación más rápida que el SVR, pero sólo considera el núcleo lineal, lo cual no es muy útil para problemas cuya tendencia tiene poca o nula linealidad.

### 1.2.1 Ventajas de SVR
**1.** Es robusto ante los valores atípicos.<br>
**2.** El modelo puede actualizarse fácilmente.<br>
**3.** Tiene una excelente capacidad de generalización, con una alta precisión de predicción.<br>
**4.** Su implementación es sencilla.<br>

### 1.2.2 Desventajas de SVR
**1.** No son recomendados para grandes conjuntos de datos debido a su complejidad en tiempo de ejecución.<br>
**2.** En los casos en los que el número de características para cada punto de datos supera el número de muestras de datos de entrenamiento, el modelo SVR tendrá un rendimiento inferior.<br>
**3.** El parámetro gamma `γ` define hasta dónde llega la influencia del entrenamiento, con valores bajos que significan "lejos" y valores altos que significan "cerca".

# 2. Implementación del Support-Vector Regression en Crime Reporter SV.
Dado la gran complejidad de la mayoría de algoritmos de Machine Learning no es viable entrenar el modelo al momento de hacer peticiones a una pagina web, es por ello que la comunidad se apoya de librerías como `joblib` para guardar una instancia del modelo y que este persista una vez entrenado. El modelo se desarrolló en Google Colab y con ayuda de joblib este se guardó en un archivo `.pkl`, dicho modelo entrenado se utiliza para predecir al momento de hacer peticiones en la página web.

## 2.1. Desarrollo del modelo
Se puede acceder al modelo completo y documentado en el archivo [.ipynb](https://github.com/CesarRosales16/CrimeReporter-SV/blob/main/model/ModeloFinal.ipynb) en la carpeta [model](https://github.com/CesarRosales16/CrimeReporter-SV/tree/main/model) y para ejecutarlo puede hacer uso de [Google Colab](https://research.google.com/colaboratory/) o de [Jupyter Notebook](https://jupyter.org/), para su debida ejecución es necesario también los archivos `.csv` que se encuentran en la carpeta [model/data](https://github.com/CesarRosales16/CrimeReporter-SV/tree/main/model/data), el archivo `AllMunWithDept.csv` contiene los nombres de los municipios y los departamentos que se encuentran en los datos espaciales del [Geoportal del CNR](https://www.cnr.gob.sv/) mientras que el archivo `IMLHom.csv` contiene los registros de homicidios en El Salvador en el período de 2008 a 2018, los cuales se obtuvieron de una [recopilación de Bases de Datos sobre indicadores de criminalidad y justicia en el triángulo norte](https://www.aas.jjay.cuny.edu/single-post/base-de-datos?fbclid=IwAR3Itx49fRZJoazPUPWYLpASA3bag7UjRUCzey4pvtec5O9mjdwG9QLboUE), en este apartado se hará un recorrido de las partes mas relevantes para la implementación del modelo.

### 2.1.1. Librerías necesarias
```python
# Importando librerias necesarias para la creación del dataset
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np
```

### 2.1.2. Lectura y limpieza de datos
Los datos han sido extraídos de un archivo CSV recuperados de una recopilación de Bases de Datos sobre indicadores de criminalidad y justicia en el triángulo norte. Referencia: Academy for Security Analysis, John Jay College of Criminal Justice. (2020). _Recopilación de Bases de Datos sobre indicadores de criminalidad y justicia en El Salvador, Guatemala y Honduras_. 

Los registros cuentan con los datos de de homicidios desde Enero de 2008 hasta Diciembre de 2018, con un total de 44208 que se dividen en un total de 18 columnas: 'NoTotal', 'N', 'Mes', 'Fecha', 'Fecha_Completa', 'Dia','Hora', 'Rango_Horario', 'Codigo_Departamento', 'Codigo_Municipio', 'Rango_Edad', 'Clasificacion_Arma', 'Edad', 'Sexo', 'Tipo_Arma', 'Municipio', 'Departamento' y 'Año'. Para trabajar con los datos se utiliza la librería [Pandas](https://pandas.pydata.org/) para leer todos los datos y trabajar con ellos, inicialmente se filtraran los tipos de armas para dejar solo los 4 tipos mas comunes: arma de fuego, asfixia por estrangulación, objeto contundente y objeto corto contundente, ya que son lo que presentaban mayor frecuencia en la mayoría de municipios. 

```python
#Modifica el df a solo homicidios con los 4 tipos de armas que tenian más registros: ARMA DE FUEGO o ASF X ESTRANGULACION o OBJETO CONTUNDENTE o CORTOCONTUNDENTE
df = df[df.Tipo_Arma.str.contains('ARMA DE FUEGO|ASF X ESTRANGULACION|OBJETO CONTUNDENTE|CORTOCONTUNDENTE', regex=True)]
```

Seguidamente se eliminan las columnas innecesarias, para nuestro caso dado un año se busca predecir cuantos homicidios habrán en cada municipio:

```python
#Se eliminan las columnas innecesarias
df = df.drop(['NoTotal', 'N', 'Mes', 'Fecha', 'Fecha_Completa', 'Dia','Hora', 'Rango_Horario', 'Codigo_Departamento', 'Codigo_Municipio', 'Rango_Edad', 'Clasificacion_Arma', 'Edad', 'Sexo', 'Tipo_Arma'], axis=1)
```

Debido a que los nombres de municipios del conjunto de datos diferían en algunos casos de los nombres de los paquetes espaciales CNR, se procedió a ajustar los nombres para evitar conflictos al momento de mostrar los datos en el mapa:

```python
# Correcciones en nombres de departamentos y/o municipios para que esten acorde al geoJSON
df.loc[df.Departamento == 'CABAÑAS', 'Departamento'] = 'CABANAS'
df.loc[df.Municipio == 'CIUDAD DELGADO', 'Municipio'] = 'DELGADO'
df.loc[df.Municipio == 'SAN JOSE CANCASQUE', 'Municipio'] = 'CANCASQUE'
df.loc[df.Municipio == 'MERCEDES  LA CEIBA', 'Municipio'] = 'MERCEDES LA CEIBA'
df.loc[df.Municipio == 'MERCEDES LA CEIBA', 'Departamento'] = 'LA PAZ'
df.loc[df.Municipio == 'MERCEDES UMAÑA', 'Municipio'] = 'MERCEDES UMANA'
df.loc[df.Municipio == 'NAHUILINGO', 'Municipio'] = 'NAHULINGO'
df.loc[df.Municipio == 'NAHUILINGO', 'Municipio'] = 'NAHULINGO'
df.loc[df.Municipio == 'NUEVA EDEN DE SAN JUAN', 'Municipio'] = 'NUEVO EDEN DE SAN JUAN'
df.loc[df.Municipio == 'OSCICALA', 'Municipio'] = 'OSICALA'
df.loc[df.Municipio == 'SAN BUENAVENTURA', 'Municipio'] = 'SAN BUENA VENTURA'
df.loc[df.Municipio == 'AHUACHAPAN', 'Departamento'] = 'AHUACHAPAN'
df.loc[df.Municipio == 'COMALAPA', 'Departamento'] = 'CHALATENANGO'
```
Una vez los nombres de los municipios y departamentos eran consistentes en todas partes, se encontró con que hay municipios que se llaman exactamente igual perteneciendo a departamentos diferentes, un ejemplo de ellos es el municipio 'El Rosario', ya que hay un municipio con ese nombre en los departamentos de 'Morazán', 'La Paz' y 'Cuscatlán', por lo que se asocio el nombre del municipio con el nombre del departamento para darle carácter único a la ubicación de cada homicidio:

```python
# Se concatena el nombre de departamento y municipio para el df de homicidios
dept_mun_df = []
for depto, mun in zip(df['Departamento'], df['Municipio']):
  df_concat = depto+','+mun
  dept_mun_df.append(df_concat)

#Agrega la columna concatenada
dm_df_series = pd.Series(dept_mun_df)
df['dept_mun_str'] = dm_df_series.values
```

Hecho eso a cada registro del conjunto de datos se le agrego el total de homicidios para ese año, que sería nuestra variables a predecir:

```python
#Creamos la columna de total y la asignamos al df
total_array = []
for deptmun, año in zip(df["dept_mun_str"], df["Año"]):
  total_array.append(df_g.loc[deptmun,año].AñoAux)

total_values = pd.Series(total_array)
df['Total'] = total_values.values
```

El conjunto de datos ahora cuenta con las columnas de año, la asociación entre el nombre de departamento con el del municipio y el total de homicidios por año, solo faltaría categorizar la columna de municipio ya que la mayoría de algoritmos de ML trabajan mejor solo con variables numéricas, para ello inicialmente se creó un diccionario que asocia un código con la asociación de municipio y departamento:

```python
#Se crea un diccionario que tendra el codigo del la categoria como clave y la concatenacion de depto y mun como valor
encode_dict = {}
for i in range(0, 262):
  encode_dict[i] = dept_mun_array[i]
print(encode_dict)
```
Se agrega el código de la categoría a cada fila del dataset y finalmente se elimina la columna que asociaba al municipio con el departamento, que era de tipo cadena de texto:
```python
# Se agrega la columna de valores de categorias al df
encoded_series = pd.Series(encodes_array)
df['Municipio_encode'] = encoded_series.values
final_df = df.drop(['dept_mun_str'], axis = 1, inplace=False)
final_df = final_df.convert_dtypes()
```
Po último, se convierte los tipos de datos para que todos sean del tipo correcto, en este caso entero, quedando el dataset final con las columnas: Año, total de homicidios y el código del municipio al que pertenece.

### 2.1.3. Modelo de predicción de homicidios dado un año con SVR.
El objetivo del modelo es determinar si a través de un año y código de municipio es posible encontrar un patrón o relación histórica con la cantidad (total) de homicidios en el mismo.  Se indican las variables dependientes e independientes al modelo, y se divide el conjunto de datos en conjunto de entrenamiento (80%) y conjunto de prueba (20%).
```python
#Definimos las variables x e y, dado un año y municipio se busca predecir cuandos homicidios habran
x = final_df[['Año', 'Municipio_encode']]
y = final_df[['Total']]

#Separamos el data set en 80% train y 20% test
from sklearn.model_selection import  train_test_split
x_train, x_test, y_train, y_test = train_test_split(x,y, test_size=0.2, random_state=42)
```
Se crear el modelo de SVR utilizando como función el kernel RBF (Radial Basis Function) y se ajusta a los datos de entrenamiento.
```python
#Aplicamos el algoritmo de Epsilon-Support Vector Regression
from sklearn.svm import SVR

svr_rbf = SVR(kernel='rbf', C=100, gamma=0.1, epsilon=0.1)
svr_rbf.fit(x_train,y_train.values.ravel())

y_pred_rbf = svr_rbf.predict(x_test)

#Obtenemos el coeficiente de determinacion para evaluar cuanto se ajusta el modelo
from sklearn.metrics import r2_score

r2_score_train = svr_rbf.score(x_train,y_train)
print('R^2 train: '+str(r2_score_train))

r2_score_test = r2_score(y_test,y_pred_rbf)
print('R^2 test: '+str(r2_score_test))
```
Se obtiene un modelo bastante preciso con `92.43%` al entrenar el modelo y un `91.99%` al predecir los valores de `y` comparado con los valores reales del dataset.

El parámetro gamma `γ` define que tan lejos es llega la influencia del entrenamiento, es decir, la capacidad de predecir, siendo valores bajos lejos y valores altos cerca. Si el valor de gamma es muy pequeño, el modelo no puede capturar la complejidad de la forma de los datos, y se comportaría de forma aproximadamente lineal. El valor de `C` regula el correcto ajuste de los datos de entrenamiento, para valores de C grandes se esperan modelos mas precisos, mientras que a valores mas pequeños se obtienen modelos más sencillo. Dado que SVR es bastante sensible a los parámetros de `C` y de gamma `γ`, y sus combinaciones se aplica una búsqueda exhaustiva para encontrar los parámetros que mejor se ajustan al modelo. 
```python
from sklearn.svm import SVR
from sklearn.model_selection import GridSearchCV
parameters = {
    "kernel": ["rbf"],
    "C": [1,10,10,100],
    "gamma": [1e-8, 1e-7, 1e-6, 1e-5, 1e-4, 1e-3, 1e-2, 1e-1]
    }

grid = GridSearchCV(SVR(), parameters, cv=3, verbose=2, n_jobs=-1, scoring='r2', return_train_score=True)
grid.fit(x_train, y_train.values.ravel())
```
De esa búsqueda se obtuvo que los mejores parámetros tanto por precisión del modelo como por tiempo de ejecución era el modelo original, con parámetros de `C = 100` y `γ = 0.1`. Finalmente, con la librería de `joblib` se guarda el modelo entrenado así como el diccionario de datos que relaciona el código del municipio con su nombre.
```python
#Se guarda el modelo
import joblib

filename_model = 'modelo_rbf.pkl'
joblib.dump(svr_rbf, filename_model)

#Se guarda el diccionario que contiene el codigo de categoria como key y como value la concatenacion del departamento y municipio
filename_dict = 'encode_mun.pkl'
joblib.dump(encode_dict, filename_dict)
```
## 2.2. Desarrollo de la página web
Para el desarrollo de la pagina web se optó por el framework [Flask](https://flask.palletsprojects.com/en/2.0.x/) ya que es fácil de usar y utiliza python, al igual que el desarrollo del modelo.
Se importa el modelo y el diccionario de datos que se encuentras el los archivos `.pkl`
```python
import joblib

rbf = joblib.load("model/modelo_rbf.pkl")
mun = joblib.load("model/encode_mun.pkl")
```
Para el enrutamiento se tienen dos rutas `/` que renderiza la vista con el mapa interactivo de homicidios y la ruta `/predict` que es donde se realizan los trabajos de predicción al solicitarlo:
```python
@app.route('/')
def index():
    return render_template('index.html')

@app.route('/predict', methods=['POST'])
def predict():
    if rbf:
        try:
            json_request = request.json
            print(json_request)        
            year = int(json_request[0]["year"]) if type(json_request) == type([]) else int(json_request["year"])
            array_response = []
            for mun_enc in range(0,262):
                #print(mun.get(mun_enc))
                prediction = rbf.predict([[year, mun_enc]])[0]
                prediction_result = int(np.ceil(np.abs(prediction)))
                mun_split = mun.get(mun_enc).split(',')
                array_response.append({
                    "codigo_cat": mun_enc,
                    "nom_dpto": mun_split[0],
                    "nom_mun": mun_split[1],                    
                    "total": prediction_result
                })
            return jsonify(array_response)

        except:
            return jsonify({'trace': traceback.format_exc()})
    else:
        print('Train the model first')
        return ('No model here to use')
```
# 3. Herramientas Nuevas
## **3.1 Tweetpy:**
Es una librería de Python que nos va a permitir obtener datos desde la plataforma de Twitter de manera bastante rápida y eficiente para la obtención de estos. En general este tipo de conectores están mantenidos por la comunidad.

### **3.1.1 Logica de Tweetpy.** 

**1. Como Primer punto se necesita:** 
La función de Tweetpy es una libreria open source donde nosotros nos basamos en traer toda la información de todas las muertes que han  sido registradas a nivel nacional , mediante Tweets populares tales como #MuertesSv #AsesinatosSv #Homicidios, etc.
```python
import tweepy
import pandas as pd
from wit import Wit
import copy
import json
from csv import writer
```
**2. Posteriormente:** 
```python
# Esta es la funcion basica con la que se extrae cada Tweet.
def printtweetdata(n, ith_tweet):
    print()
    print(f"Tweet {n}:")
    print(f"Username:{ith_tweet[0]}")
    print(f"Tweet Text:{ith_tweet[1]}")
    print(f"Hashtags Used:{ith_tweet[2]}")

# Esta es la funcion con la que el bot procesa la data en un archivo .Json
def processdatawit(n, ith_tweet):


    try:
         print(f"Tweet {n}:")
         witre= Witcli.message(ith_tweet)
         print(str(witre))
         write_json(witre)
    except:
         print("Error, no detecta wit.ai el archivo.")


# Esta es la funcion con la que se crea CSV en el cual se va a leer ya la informacion.
def write_json(json_resp,filename='location_wit.csv'):
        location_tw =pd.DataFrame(columns=[
             'location', 'info'
        ])
        json_ent=json_resp['entities']
        print("data=" + str(json_ent['wit$location:location']));
        for item in json_ent['wit$location:location']:
            print("localizacion: "+item['body'])
            #text = json_resp['text']
            location = item['body']
            info = str(json_ent['wit$location:location'])

            ith_data=[ location, info]
            append_list_as_row(filename, ith_data)
            #location_tw.loc[len(location_tw)] = ith_data
            #location_tw.to_csv(filename)

# Esta es la funcion con la que se escriben registros en el CSV
def append_list_as_row(file_name, list_of_elem):
    # Open file in append mode
    with open(file_name, 'a+', newline='') as write_obj:
        # Create a writer object from csv module
        csv_writer = writer(write_obj)
        # Add contents of list as last row in the csv file
        csv_writer.writerow(list_of_elem)



# Extraer data haciendo uso de la API
def scrape( numtweet):
    # Crear un dataframe con pandas
    user_id="ultimahsv"
    search_terms = "#SeguridadCiudadana AND ultimahsv"
    date_since= "2019-01-01"
    db = pd.DataFrame(columns=['username',
                               'text',
                               'hashtags'])

    # Usando .cursor, funcionalidad de tweepy
    # esta tiene todos los componentes que se solicitarán.
    # se solicita la cantidad de tweets
    tweets = tweepy.Cursor(api.search_tweets,
                           #screen_name=user_id,
                           q=search_terms,#+" -filter:retweets",
                           #ince_id=date_since,
                           tweet_mode='extended').items(numtweet)


    list_tweets = [tweet for tweet in tweets]

    i = 1

    for tweet in list_tweets:
        username = tweet.user.screen_name
        hashtags = tweet.entities['hashtags']

        try:
            text = tweet.retweeted_status.full_text
        except AttributeError:
            text = tweet.full_text
        hashtext = list()
        for j in range(0, len(hashtags)):
            hashtext.append(hashtags[j]['text'])

        ith_tweet = [username,  text, hashtext]
        db.loc[len(db)] = ith_tweet
        printtweetdata(i, ith_tweet)
        processdatawit(i,ith_tweet[1])
        i = i + 1
    filename = 'scraped_tweets.csv'

    #db.drop_duplicates()
    db.to_csv(filename)

# Esta es la funcion main.
if __name__ == '__main__':
#aca llaves keys, falta agrregar .env



    auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
    api = tweepy.API(auth)

    numtweet = 1000

    scrape(numtweet)
    print('Scraping has completed!')
```
## **3.2 Wit. Ai:**
Es una herramienta de inteligencia artificial que responde tanto a comandos escritos como hablados, esta herramienta sirve para la construcción de bots para los usuarios.

### **3.2.1 Logica de Wit. Ai.** 
**1. Como Primer punto se necesita:** Mandar a llamar al Bot, para que este permita interactuar con sus productos mediante voz y texto.

```python
import dateutil
import tweepy
import pandas as pd
from wit import Wit
from csv import writer
from datetime import timedelta
from datetime import date
```
**2. Posteriormente:** 
```python
import dateutil
import tweepy
import pandas as pd
from wit import Wit
from csv import writer
from datetime import timedelta
from datetime import date




def printtweetdata(n, ith_tweet):
    print()
    print(f"Tweet {n}:")
    print(f"Username:{ith_tweet[0]}")
    print(f"Tweet Text:{ith_tweet[1]}")
    print(f"Hashtags Used:{ith_tweet[2]}")

def processdatawit(n, ith_tweet):
    load_dotenv()
    
    Wit_token = os.getenv('WITKEY')
    Witcli = Wit(Wit_token)

    try:
         print(f"Tweet {n}:")
         witre= Witcli.message(ith_tweet)
         print(str(witre))
         write_json(witre)
    except:
         print("Error, no detecta wit.ai el archivo.")



def write_json(json_resp,filename='./location_wit.csv'):

        json_ent=json_resp['entities']
        print("data=" + str(json_ent['wit$location:location']));
        for item in json_ent['wit$location:location']:
            print("localizacion: "+item['body'])
            #text = json_resp['text']
            location = item['body']
            info = str(json_ent['wit$location:location'])

            ith_data=[ location, info]
            append_list_as_row(filename, ith_data)
            #location_tw.loc[len(location_tw)] = ith_data
            #location_tw.to_csv(filename)

def append_list_as_row(file_name, list_of_elem):
    # Open file in append mode
    with open(file_name, 'a+', newline='') as write_obj:
        # Create a writer object from csv module
        csv_writer = writer(write_obj)
        # Add contents of list as last row in the csv file
        csv_writer.writerow(list_of_elem)



# Extraer data haciendo uso de la api
def scrape( numtweet):
    # Crear un dataframe con pandas
    user_id="ultimahsv"
    search_terms = "#SeguridadCiudadana AND ultimahsv"
    date_time_now = date.today()
    date_since = date_time_now - timedelta(30)
    print("Fecha desde la cual buscar" + str(date_since))
    db = pd.DataFrame(columns=['username',
                               'text',
                               'hashtags'])

    # Usando .cursor, funcionalidad de tweepy
    # esta tiene todos los componentes que se solicitarán.
    # se solicita la cantidad de tweets
    tweets = tweepy.Cursor(api.search_tweets,
                           #screen_name=user_id,
                           q=search_terms,
                           since_id=date_since,
                           until=date_time_now,
                           tweet_mode='extended').items(numtweet)


    list_tweets = [tweet for tweet in tweets]

    i = 1

    for tweet in list_tweets:
        username = tweet.user.screen_name
        hashtags = tweet.entities['hashtags']

        try:
            text = tweet.retweeted_status.full_text
        except AttributeError:
            text = tweet.full_text
        hashtext = list()
        for j in range(0, len(hashtags)):
            hashtext.append(hashtags[j]['text'])

        ith_tweet = [username,  text, hashtext]
        db.loc[len(db)] = ith_tweet
        printtweetdata(i, ith_tweet)
        processdatawit(i,ith_tweet[1])
        i = i + 1
    filename = './scraped_tweets.csv'
    #db.drop_duplicates()
    db.to_csv(filename)

def restart_csv_info(filename):
    location_tw = pd.DataFrame(columns=[
        'location', 'info'
    ])
    location_tw.to_csv(filename)


if __name__ == '__main__':
    load_dotenv(dotenv_path = 'token.env')
    consumer_key = os.getenv('CONSUMER_KEY')
    consumer_secret = os.getenv('CONSUMER_SECRET')
    
    restart_csv_info('./location_wit.csv')

    auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
    api = tweepy.API(auth)

    numtweet = 500

    scrape(numtweet)
    print('Scraping has completed!')
```
