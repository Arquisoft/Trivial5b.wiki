# Proyecto Trivial5b

## 1. Planteamiento del problema:

Este repositorio se trata de un proyecto educativo para la asignatura de Arquitectura del Software en la Escuela de Ingeniería Informática de Oviedo.

La finalidad de este primer prototipo será transformar las preguntas en formato origen tipo GIFT a formato interno tipo JSON. Se utilizará para ello MongoDB.

La compañía se está planteando trabajar con más formatos, como el QTI, esta ampliación será opcional.

El material a entregar consta de:

* Documentación de la arquitectura.
* Codigo fuente del sistema y código de prueba.
* Manual de usuario y del sistema.

## 2. Metodología usada:

Se va a realizar un estudio de la arquitectura siguiendo el método de ADD (Atribute-Driven Design).

## 3. Identificación de los interesados (Stakeholders)

### 3.1. Responsables de la empresa NoGame:

#### 3.1.1. Se trata de las personas que financian la aplicación y los que encargaron el proyecto, son los que establecen los requisitos generales que debe tener el proyecto para salir al mercado. 
      
#### 3.1.2. Buscan que el coste y tiempo de desarrollo del proyecto sea lo más ajustado posible. 
   
#### 3.1.3. Aceptación, promoción y lanzamiento de la aplicación. Para ello podrán publicitar el juego en el mayor número de medios y plataformas posibles. 
   
   
### 3.2. Equipo de desarrolladores del juego:

#### 3.2.1. Este equipo será el responsable de desarrollar el sistema resultante de la arquitectura. Para ello crearán un Parser de GIFT a JSON para las preguntas.
   
#### 3.2.2. Desean aplicación en etapas para convertir a otros formatos (XML QTI, por ejemplo) en el futuro. 
   
#### 3.2.3. Conversión en dos etapas GIFT a formato intermedio y formato intermedio a formato de salida.
   
#### 3.2.4. Buscan construir una aplicación sencilla, de baja intensidad tecnológica, siendo un sistema fluido y predecible para los usuarios. No requiere que el proceso de conversión se realice de forma interactiva.
      
      
### 3.3. Encargados de creación de preguntas:

####  3.3.1. Desean hacerse con una base de preguntas suficiente para poder alimentar los diferentes juegos.
   
####  3.3.2. Los bancos de preguntas deben estar en formato GIFT.
   
####  3.3.3. Supervisan la ejecución de las etapas de generación del archivo JSON que posteriormente se almacenarán en una base de datos.
      
 
### 3.4 Operador encargado del procesamiento de los datos:   

####  3.4.1. Controlará la ejecución de las dos etapas de ejecución de la aplicación. La primera etapa analiza los ficheros con las preguntas y genera el formato intermedio y la segunda toma las preguntas en dicho formato intermedio y las almacena en la base de datos.
      
####  3.4.2. Decidirá cuándo ejecuta cada etapa e incluso podrá automatizar dicha ejecución para que se realice cada cierto tiempo (el procesamiento de los datos podrá realizarse de forma manual o automática).
      
#### 3.4.3. Garantizará que la conversión es correcta, de esta forma facilita la depuración del proceso de carga de preguntas (sin utilizar interfaz gráfica).
      
 
### 3.5. Usuarios del juego:

#### 3.5.1. Son los usuarios del sistema.
   
#### 3.5.2. Deberán ser capaces de contestar al mayor número de preguntas de forma sencilla y eficiente.


### 3.6. Gestor de la base de datos:

####  3.6.1. Se encargará de supervisar la seguridad en el acceso a los datos.

####  3.6.2. Diseñará una base de datos fácil de mantener y escalable, dado que el número de usuarios puede crecer en cualquier momento.
