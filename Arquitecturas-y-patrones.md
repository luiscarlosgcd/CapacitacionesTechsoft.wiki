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
* Presentacion (1 capa)
> * Forms
> * Migracion
* Infraestructura (Tantos como sean necesarios)




BISoft.CitasMedicas.Infraestructura.FlatFile
BISoft.CitasMedicas.Infraestructura.SQLite
BISoft.CitasMedicas.Infraestructura.SQLServer
