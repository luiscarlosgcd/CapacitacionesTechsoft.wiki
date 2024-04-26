# FUNDAMENTOS DE DESARROLLO DE SOFTWARE - TECHSOFT

En esta WIKI estaremos repasando algunos conceptos de gran importancia como introduccion a las capacitaciones. 
- Nombre: Luis Carlos Gutiérrez Calderón.
- Fecha: 21/04/2024


## Principios de Programación Orientada a Objetos

### ¿Que es?
Paradigma encargado de la creacion de objetos y su interaccion para resolver problemas en el software. Estos objetos representan entidades que permiten que el codigo tenga mayor flexibilidad y facilidad de mantenimiento mediante la **encapsulacion, la herencia, abstraccion y el polimorfismo** para resolver problemas de manera mas efectiva y eficiente.

### Encapsulacion
Principio que permite dar un **nivel de proteccion**(publico, privado o protegido) a tus objetos. De esta manera no puedes acceder o modificar a estos mas que atraves de algun **metodo** publico y seguro.

### Abstraccion
Principio con la finalidad de ocultar detalles complejos y mostrar solo la informacion esencial al usuario, dividiendo este en partes mas pequeñas reduciendo la interaccion entre objetos a interfaces simples.

### Herencia
Principio que permite la posibilidad de crear clases dentro de otras clases. Logrando la **reutilizacion** de codigo y **comportamiento** de clases base. 

### Polimorfismo
Este es la habilidad de un objeto de realizar una acción de diferentes maneras, utilizando métodos iguales que se implementen de forma diferente en varias clases.

## Principios SOLID

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/8baa548d-527d-4571-8fd2-7aea2c00383d)

> * S – Single Responsibility Principle (Principio de Responsabilidad Unica)
> * O – Open/Closed Principle (Principio de Abierto/Cerrado)
> * L – Liskov Substitution Principle (Principio de Sustitución de Liskov)
> * I – Interface Segregation Principle (Principio de Segregación de la Interfaz)
> * D – Dependency Inversion Principle (Principio de Inversión de Dependencias)

Serie de directrices en la programación orientada a objetos que facilitan la creación de sistemas de software más comprensibles, flexibles y mantenibles. Estos principios ayudan a los desarrolladores a evitar ciertos problemas comunes en la programación, como el acoplamiento rígido o la dependencia excesiva entre componentes del software.

### Principio de Responsabilidad Unica
Este principio hace referencia a _divide y venceras_, donde dice que una clase deberia tener una, y solo una, razón para cambiar. Dividiendo asi el software en partes mas pequeñas permitiendo que este sea mas manejable faciles de manipular.

### Principio de Abierto/Cerrado
Se propone que una clase debe ser capaz de extender su comportamiento sin tener que modificarse.

### Principio de sustitucion de Liskov
Este principio afirma que los objetos de una superclase o clase base deben ser sustituibles por objetos de sus subclases sin afectar la exactitud del programa.  

### Principio de Segregación de la Interfaz
Sugiere que una interfaz deberia ser especifica para un tipo de "cliente", en lugar de una interfaz general

### Principio de Inversión de Dependencias
Recomienda que dependas mayormente de abstracciones, y no de clases concretas; especialmente en modulos de alto nivel.



## Arquitectura Orientada a Dominio (DDD)
Metodologia de diseño de software enfocada en la complejidad de los procesos empresariales, especialmente para sistemas con **alto nivel de modularidad**. Donde coloca el dominio y logica en el centro del proceso de diseño, permitiendo reglejar reglas intrincadas y procesos del dominio empresarial sin necesidad de tener las conexiones a bases de datos.
Este es reconocido como una arquitectura en capas, donde tipicamente se incluye: 
- Capa de dominio: Logica y reglas del negocio. Libre de la logica relacionada con la aplicacion o base de datos, permitiendo la abstraccion y permitir que el software sea expandible sin necesidad de ser modificado. 
- Capa de presentacion:  Vistas del sistema. Interfaz del usuario.
- Capa de aplicacion: Intermedio entre la capa de presentacion y capa de dominio, gestionando el flujo de tareas y logica del software.
- Capa de infraestructura: Encargado de comunicaciones externas, como bases de datos, archivos, memoria temporal y otras interfaces necesarias.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/9a6b35d3-86ff-4019-90bf-b3f8549e5e34)



## Arquitectura Orientada a Pruebas (TDD)

Metodologia con la finalidad de resolver la calidad del codigo y reducir problemas fomentando que los desarrolladores piensen como queiren que funcione su codigo antes de escribirlo. Este enfatiza el uso de pruebas unitarias y creacion de pruebas automatizadas antes de escribir el codigo a implementar (refactorizar). Los siguientes son los pasos para llevar a cabo esta practica.
- Escribir una prueba fallida:
Puesto que el codigo para la nueva funcionalidad aun no ha sido implementado, esta prueba no pasara lo que lo hace esperado y deseando.
- Hacer que la prueba pase: Escribir el codigo minimo necesario (KISS, DRY y YAGNI) con el objetivo que la prueba pase rapidamente, sin preocuparse por calidad o eficiencia del codigo. 
- Refactorizar: Mejorar y optimizar el codigo sin alterar su funcionalidad, eliminando redundancias, mejorando la legibilidad y la eficiencia. 

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/7cdc5fb7-9211-4ada-b71f-54f7b05159e4)



## Arquitectura Orientada a Comportamiento (BDD)
Metodologia agil con la finalidad de mejorar la comunicacion entre todo el equipo de tecnologia y equipo de negocio atraves de un lenguaje compartido para la comprension de los comportamientos deseados del sistema. De este deriva TDD y DDD. El proceso de BDD es el siguiente. 
1. Definion de comportamientos: Se discuten las necesidades y comportamientos deseados del sistema por todo el equipo de trabajo.
2. Escritura de escenarios: Los comportamientos deben ser transformados en escenariso escritos en lenguaje natural utilizando el formato "dado - cuando - entonces)
3. Automatizacion de pruebas: Los escenarios se transforman en pruebas automatizadas.
4. Desarrollo: Se escribe el codigo necesario para que las pruebas pase. 
5. Refinamiento continuo: Se actualiza el codigo.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/014618f1-750d-4cff-b548-afe15e9c20fb)

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/aba36c74-8cc4-4a06-b5a4-2a68db819f57)



## Tipos de Patrones de Diseño
![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/5d2fb784-e8b0-40ec-a5d8-89a5a14e60b4)

Son soluciones habituales a problemas comunes en el diseño de software. Cada patron es una guia para la solucion de un problema en especifico.
1. Patrones creacionales
> - Metodo de Fabrica: Creacion de objetos sin especificar la clase exacta del objeto que sera creado

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/082a5eb7-0f2a-4f61-8c59-ee2adfed788d)

> > Es decir que esta debera contar con:
> > * Clase creadora: **Declara** el metodo fabrica. Sus subclases deberan devolver una clase del objeto Producto, Ella solo tiene que devolver la interfaz de los productos. Es una clase base.
> > * Clase creadora concreta: Subclase de clase creadora. Sobreescriben la clase creadora para poder devolver un tipo de producto especifico (A). 
> > * Interfaz producto: Este es la **interfaz **de los productos concretos donde se claran todos los metodos en comun que deberan utilizar. 
> > * Producto concreto: Este debera ser una clase que se implementa de la interfaz producto. Configurando las funciones declaradas en la interfaz de acuerdo a su necesidad. 
> - Fabrica abstracta: Interfaz para crear familias de objetos relacionados sin especificar sus clases concretas.
> - Contructor: Separa la construcción de un objeto complejo de su representación, permitiendo el mismo proceso de construcción para crear diferentes representaciones.
> - Prototipo:  Permite copiar objetos existentes sin hacer el código dependiente de sus clases (DRY).
> - Singleton: Asegura que una clase solo tenga una instancia y proporciona un punto de acceso global a ella. Esta debe estar oculta del codigo cliente.
![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/1efc0918-1462-4d21-8c0b-9147a3b05336)

2. Patrones estructurales
> - Adaptador: Permite que interfaces incompatibles colaboren.
> - Puente: Desacopla una abstracción de su implementación para que las dos puedan variar independientemente.
> - Composicion: Permite que los clientes traten de manera uniforme los objetos individuales y las composiciones de objetos.
> - Decorador: Añade responsabilidades adicionales a un objeto de manera dinámica.
> - Fachada: Proporciona una interfaz unificada a un conjunto de interfaces en un subsistema, facilitando su uso.
> - Flyweight: Reduce el costo de crear y manipular una gran cantidad de objetos similares.
> - Proxy: Proporciona un sustituto o representante de otro objeto para controlar el acceso a este.
3. Patrones de comportamiento
> - Cadena de responsabilidad: Permite pasar solicitudes a lo largo de una cadena de posibles manejadores hasta que uno de ellos maneje la solicitud.
> - Comando: Convierte una solicitud en un objeto independiente que contiene toda la información sobre la solicitud.
> - Iterador: Proporciona una manera de acceder a los elementos de un objeto agregado secuencialmente sin exponer su representación subyacente.
> - Mediador: Reduce el acoplamiento entre clases al actuar como un intermediario.
> - Recuerdo: Permite guardar y restaurar el estado anterior de un objeto sin revelar los detalles de su implementación.
> - Observador: Permite que un objeto notifique a otros objetos sobre cambios en su estado.
> - State: Permite a un objeto alterar su comportamiento cuando su estado interno cambia.
> - Estrategia: Permite seleccionar un algoritmo en tiempo de ejecución.
> - Metodo de plantilla: Define el esqueleto de un algoritmo en la superclase pero permite que las subclases sobreescriban pasos específicos del algoritmo sin cambiar su estructura.
> - Visitante: Permite añadir nuevas operaciones a una clase existente sin modificarla.


## Patron Model-View-Controller (MVC) 
Este patron es utilizado para desarrollar interfaces de manera ordenada y modular. Este se divide en modulo, vista y controlador donde todos estos trabajan en equipo para regresar un resultado al cliente desde el servidor. Aqui explico lo que hace cada componente: 
1. Modelo: Responsable de gestionar los datos, la logica y reglas o validaciones de la aplicacion.
2. Controladores: Intermediario entre el Modelo y la Vista. Recibe este las entrada de los usuarios por la vista y los procesa para decidir que acciones tomar. Gestionando la logica de control y las decisiones de entrada.
3. Vista: Representacion de salida de informacion como una interfaz grafica. Este muestra datos al usuario y envia acciones al controlador. 
 
![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/a8220aa8-32ee-470a-8491-6c0b55478f6c)



## ¿Que es Arquitectura Orientada a los Servicios (SOA)?
Tipo de diseño de software que permite reutilizar los elementos debido a las interfaces de servicios que se comunican a traves de la red con un lenguaje comun. 
Un servicio es una unidad independiente de una o mas funciones para una tarea especifica.Es decir que integra los elementos del software que se implementan y se mantienen por separado, y permite que se comuniquen entre sí y trabajen en conjunto para formar aplicaciones de software en distintos sistemas.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/ecfd0fc9-e786-47d8-b758-349f7da65695)



## ¿Que es un API REST
Solucitudes HTTP para realizar funciones tipo CRUD (Create, Remove, Update y Delete) como intercambio de datos. 
REST es una arquitectura de software que impone como debe de funcionar una API con los siguientes 6 principios.
> 1. Arquitectura cliente-servidor: remitente y receptor son independientes entre si en lo que respecta de tecnologias o plataformas.
> 2. En capas: El servidor puede tener varios intermediarios para completar la solicitud.
> 3. Interfaz uniforme: Se regresan los datos en un formato estandar completo y utilizable.
> 4. Sin estado: La API debe ser independiente a otras APIs o solicitudes anteriores.
> 5. Posibilidad de cache: Una respuesta de la API puede ser almacenada en cache.
> 6. Codigo bajo demanda: La API puede regresar un fragmento de codigo en caso de ser necesario.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/57bd5899-cd59-47da-8a12-ece2ab3ac505)



## ¿Que es un API SOAP?
Protocolo con reglas o estandares de comunicacion rigidas. Por ejemplo:
> 1. Web Services Security: Especifica medidas de seguridad como los "tokens".
> 2. Web Services Addressing: Rquiere informacion de enrutamiento como metadatos.
> 3. WS/ReliableMessaging: Estandariza la gestion de errores.
> 4. Web Services Description Language: Describe alcance y funcion de servicios web SOAP.
Normalmente estos mensajes son mas grandes y complejos. Permitiendo solamente formatos XML entre aplicaciones. Ademas que esta requiere que las aplicaciones almacenen el estado entre las solicitudes, aumentando requisitos en ancho de banda y memoria.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/a8c3eec4-69ad-41e9-90dd-14422d8c1349)



## Token JWT

### ¿Que es un token?
Mecanismo para propragar de forma seguridad con una serie de claims o privilegios; codificados en objetos de tipo JSON, incrustados dentro del payload o cuerpo del mensaje.
Este es una gran cadena de texto codificada en Base64 dividida en 3 partes. 

### ¿Como se compone un token JWT?
1. Header: Encabezado donde se indica por lo menos el algoritmo y el tipo de token. 
2. Payload: Donde aparecen los datos de usuario y privilegios, asi como toda la informacion que nos interesa o creamos convenientes.
3. Signature: Firma que permite verificar si el token es valido. Donde podemos verificar que el remitente es quien dice ser, y que el mensaje no ha sido modificado en el camino. 



## ¿Que es Markdown?
Lenguaje de marcado que facilita la aplicacion de formato a un texto empleando caracteres de forma especial. Pensado especialmente para trabajar en la web con mayor rapidez y sencillez sin necesidad de trabajar con HTML.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/4a08a460-9012-4ee4-b036-486f3150a1d5)


## Comandos Basicos de Git
1. `git init` / `git init [nombre proyecto]`
Crea un repositorio local. Ya sea que si no le pones el nombre se crea en la carpeta situada o con el nombre para crear una carpeta y crearse en ese nuevo directorio.


2. `git clone [url]`  / `git clone`
Permite copiar un repositorio, este puede ser local o bien en la nube.


3. `git add [nombre archivo]` / `git add .`
Agrega uno, algunos o todos los archivos actuales (.) en el area de preparacion (Staging area). 


4. `git commit -m"Initial commit"`
Crea una captura instantanea de los cambios y se guardara en el directorio de git local con el mensaje anexado.


5. `git status`
muestra una "status" de la rama del repositorio actual. Mostrando cuales son los archivos sin guardar o staging area.


6. `git push origin <master>`
Envia los commits a la rama maestra o la que hayas seleccionado.


8. `git pull`
Fusiona todos los cambios que han hecho en el repositorio remoto con tu repositorio local.


9. `git config`
Puede ser utilizado tanto como para modificar, establecer o visualizar la configuracion local (repositorio actual) o global (todos los repositorios). 
> 1. `git config --global`
> > `git config --global user.email alguncorreo@hotmail.com` -> estableces tu correo electronico
> 2. `git config --local`


10. `git checkout `
Permite crear ramas y o navegar entre ellas.
> `git checkout <branch name>` -> navegacion
> `git checkout -b <branch name>` -> creacion


11. `git remote`
Permite ver y navegar con los repositorios remotos
> `git remote` -v -> muestra repositorios con su URL
> `git remote add origin <remote URL>`


12. `git log`
Permite ver el historial de commits del repositorio con ciertos detalles como el SHA-1, autor y fecha de creacion.


13. `git merge`
Fusiona una rama con otra rama activa.


14. `git branch`
Puedes enlistar, crear o borrar ramas. 



## Referencias bibliograficas
- iammalf. (2022, October 29). Los 4 principios fundamentales de la programación orientada a objetos (POO). Retrieved April 22, 2024, from Diseño de Paginas Web Cusco website: https://webdesigncusco.com/los-4-principios-fundamentales-de-la-programacion-orientada-a-objetos-poo/
- BitBoss. (2021). Programación Orientada a Objetos (POO): Abstracción, Encapsulamiento, Herencia, Polimorfismo [YouTube Video]. Retrieved from https://www.youtube.com/watch?v=SI7O81GMG2A
- María José Martín. (2018, November 21). SOLID: los 5 principios que te ayudarán a desarrollar software de calidad. Retrieved April 22, 2024, from Profile Software Services website: https://profile.es/blog/principios-solid-desarrollo-software-calidad/
- xurxodev. (2014). Retrieved April 22, 2024, from Blogspot.com website: https://xurxodeveloper.blogspot.com/2014/01/ddd-la-logica-de-dominio-es-el-corazon.html
- de, C. (2005, November 10). Desarrollo guiado por pruebas. Retrieved April 23, 2024, from Wikipedia.org website: https://es.wikipedia.org/wiki/Desarrollo_guiado_por_pruebas
- Jose Ignacio Herranz. (2011, January 17). TDD como metodología de diseño de software. Retrieved April 23, 2024, from Paradigmadigital.com website: https://www.paradigmadigital.com/dev/tdd-como-metodologia-de-diseno-de-software/
- Sergio Darias. (2024, January 19). Retrieved April 23, 2024, from Intelequia website: https://intelequia.com/es/blog/post/cu%C3%A1ndo-usar-bdd-vs-tdd-diferencias-y-casos-de-uso#:~:text=BDD%20(Behavior%20Driven%20Development)%20es,de%20un%20lenguaje%20natural%20compartido.
- refactoring. (2014). Retrieved April 23, 2024, from Refactoring.guru website: https://refactoring.guru/es/design-patterns/catalog
- redhat. (2024). Retrieved April 23, 2024, from Redhat.com website: https://www.redhat.com/es/topics/cloud-native-apps/what-is-service-oriented-architecture
- IBM. (2024). Retrieved April 23, 2024, from Ibm.com website: https://www.ibm.com/mx-es/topics/rest-apis
- AWS. (2023). Retrieved April 23, 2024, from Amazon Web Services, Inc. website: https://aws.amazon.com/es/compare/the-difference-between-soap-rest/
- Miguel, L. (2020, January 17). Qué es Json Web Token y cómo funciona. Retrieved April 23, 2024, from OpenWebinars.net website: https://openwebinars.net/blog/que-es-json-web-token-y-como-funciona/
- Lasso, I. (2013, September 18). Qué es Markdown, para qué sirve y cómo usarlo. Retrieved April 24, 2024, from Genbeta.com website: https://www.genbeta.com/guia-de-inicio/que-es-markdown-para-que-sirve-y-como-usarlo
- B, G. (2017, April 18). Comandos de GIT Básicos - Guía Completa. Retrieved April 24, 2024, from Tutoriales Hostinger website: https://www.hostinger.mx/tutoriales/comandos-de-git