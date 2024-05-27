# Capacitacion 22/04/2024

## Diferencias entre .NET

1. .NET Framework
Este dejo de tener actualizaciones despues de 4.8.1. Se continua con .NET CORE

2. .NET CORE / .NET CORE Framework 
Actualmente si alguien dice .NET CORE 5 para arriba es inecesario pues ya solo es de NET CORE la actualizaciones. Entonces se puede decir por ejemplo .NET Framework 6 y entender que estamos hablando de NET CORE. 

3. .NET Estandar
Es un intermediario para que ambas versiones nuevas de .NET CORE y viejas de .NET sean compatibles

## Partial:
Declaracion de una clase entre archivos independiente permite trabajar en ella en varios lugares a la vez.

Indica que se puede definir en el espacio de nombres otros elemntos de la clase, estructura o interfaz.


## Internal: 
Es un **modificador de acceso**. Esto permite que solo se pueda acceder a los tipos o miembros internos dentros de los archivos del mismo ensamblado (assembly); un ensamblado es un archivo ejecutable o una biblioteca de enlace dinamico DLL en .NET . Sin el modificador internal estos si pudieran ser accedidos fuera del ensamblado.  
¿Por ejemplo en un windows form el designer y cs para poder trabajar en conjunto?.


Por ejemplo, podrías tener un conjunto de clases que manejan operaciones específicas de la base de datos internamente dentro de una biblioteca de funciones. Usando el modificador internal, puedes asegurar que estas clases no sean accesibles por otras aplicaciones que usan la biblioteca, manteniendo ocultos y protegidos los detalles de implementación.


## Static: 
"Asociado con un tipo en lugar de cualquier instancia del tipo"
Entonces hay un conjunto de variables estáticas para un tipo (dentro de un Dominio de aplicación) ya sea que tenga 0 instancias o un millón; **no necesita una instancia** para acceder a un miembro estático, etc. No necesita y no puede instanciar y usar dicha funcion. Debes trabajar con la clase y su funcion estatica. Por tanto no puedes trabajar con valores asignados en los atributos** de un objeto (no puedes trabajar con this).

Por ejemplo:

Sin static:
`public class Persona{`
    `public string Nombre {get;set;}`
    `public string Apellido {get;set;}`

    `public string getFullName()`
    `{`
        `return $"{this.Apellido}, {this.Nombre}";`
    `}`

 `}`

` Persona p1 = new Persona();`
 `p1.Nombre = "Andres";`
 `p1.Apellido = "Lopez";`
 `textbox1.Text = p1.getFullName();`

 con static:
` public class Persona`
 `{`
    `public string Nombre {get;set;}`
    `public string Apellido {get;set;}`

    `public static string getFullName(Persona p)`
    `{`
        `return $"{p.Apellido}, {p.Nombre}";`
    `}`

 `}`

 ``Persona p1 = new Persona();``
 ``p1.Nombre = "Andres";``
 ``p1.Apellido = "Lopez";``
 ``textbox1.Text = Persona.getFullName(p1);``


# Capacitacion 23/04/2024

## Metodos y clases genericas
Especiales para la reutilizacion de codigo, este tipo de "dato generico" permite aplazar la especificacion de uno o varios parametros hasta inicializar la clase o metodo en cuestion. Se trabaja con el valor de tipo "<T>" el cual puede representar cualquier tipo de dato deseado. Aqui anexo un sencillo ejemplo para mostrar su flexibilidad.

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/12a9a2b1-8227-40c8-812f-215361bd5789)

## Entity framework con store procedures
Pendiente

# Capacitacion 24/04/2024

## CODE FIRST -- Windows form & Entity framework Sqlite

### Nuggets necesarios (van algo asi los nombres):
Microsoft.EntityFrameworkCore 
Microsoft.EntityFrameworkCore.SQLite
Microsoft.EntityFrameworkCore.Tools

### Tenemos que crear nuestros modelos. 
* Posiblemente en una carpeta "Models" o "Modelos" con las clases de nuestros modelos. Seran las tablas que se crearan en la la nueva base de datos.
* Otra carpeta llamada "Context" o "Contexto" para añadir nuestro conexto y heredarlo de "DbContext" para ahi llamar como sera la base de datos con el modeling ademas de modificar la configuracion. Como la siguiente.
Por ejemplo: 

![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/11aeafca-cd73-47f3-ad17-aef5a65f5cfc)
![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/9e0a5392-42be-4c46-af31-9c973821abec)

* Ejecutamos los siguientes comandos en "Command Package Manager" o "Consola Manejadora de Paquetes" (mismo si haces sqlite o sqlserver)
1. `Enable migrations` (creo que ya no funciona)
2. `Add-Migration` [nombre para base de datos]
3. `Update-Database`

Para actualizar una clase o algo asi y volverlo a meter en la base de datos recomiendo:
1. Eliminar el contenido o la carpeta de migracion que se hizo en automatico a menos que hayas hecho una configuracion, esa se quedaria nomas.
2. Eliminar la base de datos vieja (opcional)
3. Remove-Migration
3. Enable Migrations (no se si asi es exactamente)
4. Add-Migration [nomrbe para base de datos]
4. Update-Database

* Gund, J. (2023). Code First Migrations in Entity Framework. Retrieved April 25, 2024, from C-sharpcorner.com website: https://www.c-sharpcorner.com/UploadFile/26b237/code-first-migrations-in-entity-framework/

# Capacitacion 29/04/2024
Consejos: Siempre que hagas un cambio en la base de datos, guardalo!. Picale guardar
En vez de usar .usesqlite usa .usesqlserver

## Notas
* **Instanciar un objeto** es inicializarlo. Por ejemplo: `Cliente cliente = new Cliente();`
* Override: Sobreescribe una funcion. Funciones que ya existen pero se desea cambiar la funcionalidad. 
* KISS (KEEP IT SIMPLE, STUPID)
* DRY (DONT REPEAT YOURSELF)
* YAGNI (YOU AINT GONNA NEED IT)



## Referencias bibliograficas:
* BillWagner. (2024, March 17). Clases y métodos parciales: Guía de programación de C# - C#. Retrieved April 24, 2024, from Microsoft.com website: https://learn.microsoft.com/es-es/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods
* BillWagner. (2024, April 3). internal: Referencia de C# - C#. Retrieved April 24, 2024, from Microsoft.com website: https://learn.microsoft.com/es-es/dotnet/csharp/language-reference/keywords/internal
* Jon Skeet. (2018, April 3). static? que es? y para que sirve? Retrieved April 24, 2024, from Stack Overflow en español website: https://es.stackoverflow.com/questions/152642/static-que-es-y-para-que-sirve
* Leandro Tuttini. (2018, April 3). static? que es? y para que sirve? Retrieved April 24, 2024, from Stack Overflow en español website: https://es.stackoverflow.com/questions/152642/static-que-es-y-para-que-sirve