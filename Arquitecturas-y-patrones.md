# DDD
Estructura:
* Aplicacion (1)
> * Fabricas/: /ClientesContextFabrick.cs - Private context? (Utilizamos las interfaces y sus herencias)
> * Servicios/ Especifica que proyecto de "infraestructura" se debera **aplicar**
* Dominio (1) (Puedes usar una biblioteca de clases .net standard)
> * Contratos/ (Reglas del negocio/proyecto) - Interfaces - abstracciones - Como IClientesRepository
> * Entidades/ (Otras veces llamados Models, Modelos o Dtos
> * Guard/ (Validaciones)
* Presentacion (1 capa o mas. Depende de que presentaciones quieres para su aplicacion, un windows form, una consola, pagina, 2 windows forms,  Etc)
> * Forms - Interaccion del usuarion y la vista 
> * Migracion/
* Infraestructura (1 capa o mas. Depende de que infraestructuras tendra tu proyecto como bd o cache. Por ejemplo una para guardar en sql server, otra para sqlite, mysql, etc)
> * Repositorio/ (hara la consulta especifica para esa infraestructura)
> * Contexto/ (en caso de conectarnos a una base de datos)
Por ejemplo: 
> BISoft.CitasMedicas.Infraestructura.FlatFile
> BISoft.CitasMedicas.Infraestructura.SQLite
> BISoft.CitasMedicas.Infraestructura.SQLServer
![image](https://github.com/luiscarlosgcd/CapacitacionesTechsoft/assets/107891064/356d3a12-b888-4c8a-bd1b-9fe4c9bdfaa2)
