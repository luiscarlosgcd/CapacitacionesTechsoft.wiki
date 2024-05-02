# Nomenclaturas


![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/8f6454fe-3c21-4ab5-af32-6c5027884a44)


## Titulo de proyectos.
* Nomenclatura: PascalCase
* Explicacion: BiSoft.[Modulo].[Capa]
* Ejemplo: BiSoft.Consultorio.Presentacion

> Modulo: Hace referencia a que es, por ejemplo Ventas, Consultorio, etc.
> Capa: Que capa es. Por ejemplo Dominio, Aplicacion, Presentacion, etc.

<img width="485" alt="image" src="https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/3ba72a94-0d31-451f-bdad-a0bd504b33db">
<img width="489" alt="image" src="https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/195c2baf-5e30-455f-8f6d-ba210b92e8f0">

## Controles
Estos refieren a los tipos de herramientas. Por ejemplo un boton, gridView, etc.
* Nomenclatura: Hungara.
* Explicacion: <prefijo><Funcion>
* Ejemplo: btnGuardar

## Funciones
* Nomenclatura: PascalCase

## Variables
* Nomenclatura: camelCase
* Excepciones: Si es una variable privada se usa _camelCase

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/d88c4558-aa00-4e98-8a2a-43b0fe5b439f)

## APIs
* Nomenclatura: kebab-case
* Explicacion: api-funcion (no estoy seguro, mejor confirma)

### Rutas de APIs
* Nomenclatura: camelCase posiblemente es el kebab-case
* Explicacion: api/[sustantivo en plural]
* Ejemplo: api/clientes

### Nombre visual de APIs
* Nomenclatura: PascalCase y en español
* Explicacion: [funcion en español][Controlador que apunta][Otra informacion importante]

## Entidades (modelos)
* Nomenclatura: PascalCase con singularidad

###DTOs request
* Nomenclatura: PascalCase con singularidad
* Explicacion: [Sustantivo]Query
* Ejemplo: ClienteQuery

###DTOs response
* Nomenclatura: PascalCase con singularidad
* Explicacion: [Sustantivo]Create
* Ejemplo: ClienteCreate


### Variables de Modelos
* Nomenclatura: PascalCase con singularidad o pluralidad depende si estamos poniendo una lista o no

## Git

### Commits
* Explicacion: <Verbo en ingles>(<Modulo que se modifico>):Verbo en presente, tercera persona del singular en presente + <lo demas>
* Ejemplo: Modify(Presentacion): Refactoriza las funciones para GuardarCliente y GuardarDoctor.

## Encarpetado de archivos.
* Explicacion: Se agregan en español normalmente
* Ejemplo: En la arquitectura dd los repositorio su carpeta se llama "repositorio" o servicios c"servicio".

## Archivos
* Nomenclatura: PascalCase.
* Explicacion: Los conceptos de programacion suelen agregarse en ingles para no hacer confuciones con otros terminos comunes utilizados en otras areas.
* Ejemplo: ClientesController.cs, ClientesRepository.cs, Clientes.cs, ClienteService.cs, etc.


## Notas
* UpperCamelCase y PascalCase es lo mismo. 
* Hungara: Practica donde se agregan prefijos a los nombres de variables 