 # Proyecto final e-commerce - trabajo Integrador

Este proyecto tiene como objetivo la creación de un sitio Web completo
   (SPA con Angular, consumo de API y POO con Django-Python

# Proyecto de trabajo FINAL
 - Entrega:

  Todo el código debe estar en un repositorio público en tu cuenta de Github. Te pedimos que registres todo el proceso de desarrollo con Commits en el 
  repositorio de tu equipo.

  A lo largo del cuatrimestre vamos a ir planteando entregas parciales de los avances del proyecto que van a desarrollar en el transcurso de esta 
  tecnicatura.

 - Idea de Negocio / Requerimientos:

  Desarrollarán un sitio de comercio electrónico (e-commerce) con la idea de realizar compras y ventas de los productos, servicios y/o suscripciones que 
  se ofrezcan. El e-commerce puede ser de un rubro específico o de varios rubros, por ejemplo, bicicletería, farmacia o supermercado, como también puede 
  ser del tipo Mercado Libre o Amazon que son polirubro.

  El sistema deberá guardar la información en una base de datos para futuras consultas.

  El modelo de datos mínimo requerido que deben llevar a cabo es el siguiente: Usuarios, Roles, Categorías de Productos/Servicios (tangibles e 
  Intangibles), puede tener datos de ciudades, provincias, paises (optativos). 


# SPRINT:

 ## Sprint 0
   Fecha Inicio = 10/04/2023 -  Fecha de Fin = 21/04/2023
   
   Se solicita incorporar un módulo de e-commerce para comercializar sus productos y/o servicios online.

   ANÁLISIS
  * Definir requerimientos para el nuevo módulo a desarrollar e-commerce (colocarlos en el Product Backlog del Project), a su vez revisar si han 
    cumplimentado todos los requerimientos previos, realizando mejoras del mismo
  * Plantear Historias de Usuarios y Tareas dependientes de las US para incorporarlas en el repositorio remoto GitHub. (Issues y Milestones) - Tener en 
    cuenta la redacción adecuada para las US y nomenclatura, ej “#US01 Como usuario quiero ingresar al carrito para poder comprar”  
  * Definir tareas dentro de las Historias de Usuario (GITHUB) ej dentro de las ISSUES  #TK01 revisar IEEE830.

 ## Sprint 1
   Fecha Inicio = 24/04/2023 -  Fecha de Fin = 05/05/2023

   Punto inicial de Implementación FRONTEND

  * Convertir los archivos .html del proyecto previo, en una SPA en Angular con módulos (Layouts/Shared y Pages son un ejemplo) con sus components 
    correspondientes. (HOME, REGISTRO, LOGIN, DASHBOARD)

  * Crear módulos y componentes para la tienda virtual o ecommerce. (PRODUCTO o SERVICIOS, PRODUCTO INDIVIDUAL, COMPRA).

  * Incorporar la navegabilidad de la aplicación mediante Routing con Angular.

   Diseño del BACKEND

     Subir en la carpeta documentación las tablas actualizadas de la base de datos: 

   - Diseño conceptual al que ya hemos visto como DER: Diagrama Entidad-Relación.
   - Diseño Lógico que consta de la Normalización y el Modelo Relacional.
   - Diseño Físico que es el script legible de la DB en MySQL.
   - Crear un Diagrama de Clases y Casos de Uso para facilitar el modelado en POO


 ## Sprint 2
  Fecha Inicio = 08/05/2023 -  Fecha de Fin = 19/05/2023 

   FRONTEND 

El goal de este sprint es construir un frontend dinámico. Por ello, se requiere crear servicios que provean los datos a los componentes. Para lograrlo, los servicios deben  consumir una API Rest de prueba (Ej. https://www.npmjs.com/package/json-server).

Se requiere:

 - Crear servicios que consuman un API Rest de prueba. Para realizar las peticiones http, utilizar el servicio de HttpClient. 
 - Inyectar a los componentes los correspondientes servicios a fin de que los componentes puedan acceder a los datos y mostrarlos en pantalla. Incluye enlace de datos (Data binding).
 - Incorporar la programación reactiva (asincrónica) mediante observables para la comunicación entre servicios y componentes.

   BACKEND

 - Establecer el modelo de base de datos del primer sprint en Django usando clases.
 - Establecer el sistema de usuarios en Django-Admin (registro, login y roles)
 - Crear un ABM de productos/servicios utilizando el panel de control de Django.