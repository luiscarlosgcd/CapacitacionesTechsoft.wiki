# DDD
Estructura:
* Aplicacion (1 Capa?)
> * Contexto
> * Fabricas: /ClientesContextFabrick.cs - Private context? (Utilizamos las interfaces y sus herencias)
> * Repositorio
* Dominio (1 capa)
> * Contratos (Reglas del negocio/proyecto) - Interfaces - abstracciones
> * Entidades (Otras veces llamados Models, Modelos o Dtos
> * Guard (Validaciones)
* Presentacion (1 capa o mas. Depende de que presentaciones quieres para su aplicacion, un windows form, una consola, pagina, 2 windows forms,  Etc)
> * Forms
> * Migracion
* Infraestructura (1 capa o mas. Depende de que infraestructuras tendra tu proyecto como bd o cache. Por ejemplo una para guardar en sql server, otra para sqlite, mysql, etc)




BISoft.CitasMedicas.Infraestructura.FlatFile
BISoft.CitasMedicas.Infraestructura.SQLite
BISoft.CitasMedicas.Infraestructura.SQLServer
