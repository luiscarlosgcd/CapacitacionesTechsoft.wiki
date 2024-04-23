# FUNDAMENTOS DE DESARROLLO DE SOFTWARE - TECHSOFT

En esta WIKI estaremos repasando algunos conceptos de gran importancia como introduccion a las capacitaciones. 
- Nombre: Luis Carlos Gutiérrez Calderón.
- Fecha: 21/04/2024

## Principios de Programación Orientada a Objetos

### ¿Que es?
La programacion orientada a objetos es un paradigma encargado de la creacion de objetos y su interaccion para resolver problemas en el software. Estos objetos representan entidades que permiten que el codigo tenga mayor flexibilidad y facilidad de mantenimiento mediante la **encapsulacion, la herencia, abstraccion y el polimorfismo** para resolver problemas de manera mas efectiva y eficiente.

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


##Tipos de Patrones de Diseño
Son soluciones habituales a problemas comunes en el diseño de software. Cada patron es una guia para la solucion de un problema en especifico.
1. Patrones creacionales
> - Metodo de Fabrica
> - Fabrica abstracta
> - Contructor
> - Prototipo
> - Singleton
2. patrones estructurales



## Referencias bibliograficas
- iammalf. (2022, October 29). Los 4 principios fundamentales de la programación orientada a objetos (POO). Retrieved April 22, 2024, from Diseño de Paginas Web Cusco website: https://webdesigncusco.com/los-4-principios-fundamentales-de-la-programacion-orientada-a-objetos-poo/
- María José Martín. (2018, November 21). SOLID: los 5 principios que te ayudarán a desarrollar software de calidad. Retrieved April 22, 2024, from Profile Software Services website: https://profile.es/blog/principios-solid-desarrollo-software-calidad/
- xurxodev. (2014). Retrieved April 22, 2024, from Blogspot.com website: https://xurxodeveloper.blogspot.com/2014/01/ddd-la-logica-de-dominio-es-el-corazon.html
- de, C. (2005, November 10). Desarrollo guiado por pruebas. Retrieved April 23, 2024, from Wikipedia.org website: https://es.wikipedia.org/wiki/Desarrollo_guiado_por_pruebas
- Jose Ignacio Herranz. (2011, January 17). TDD como metodología de diseño de software. Retrieved April 23, 2024, from Paradigmadigital.com website: https://www.paradigmadigital.com/dev/tdd-como-metodologia-de-diseno-de-software/
- Sergio Darias. (2024, January 19). Retrieved April 23, 2024, from Intelequia website: https://intelequia.com/es/blog/post/cu%C3%A1ndo-usar-bdd-vs-tdd-diferencias-y-casos-de-uso#:~:text=BDD%20(Behavior%20Driven%20Development)%20es,de%20un%20lenguaje%20natural%20compartido.