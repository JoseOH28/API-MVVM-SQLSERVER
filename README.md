# WEBAPI con SQL Server y c# .Net

Este proyecto es una api desarrollada en **c# .NET**
Nos permite Crear, Listar, Editar y Eliminar, esto lo permite atraves de Swagger, todos los datos son guardados en una bd en SQL Server

## Tecnologias utilizadas

- **Backend**: c#, .NET
- **Base de datos**: SQL Server
- **Librerias**: Microsoft.EntityFrameworkCore, Microsoft.EntityFrameworkCore.SqlServer, Microsoft.EntityFrameworkCore.Tools, Microsoft.VisualStudio.Web.CodeGeneration.Desing, Swashbuckle.AspNetCore

## Estructura del proyecto

WebAPI/

- DATA/
  - Migrations/
    - 20240820211914*Initial.cs *#Migración de nuestra base de datos\_
    - AppDbContextModelSnapshot.cs _#Creación de nuestra tabla_
  - AppDbContext.cs _#Conexión entre nuestros modelos y nustra base de datos_
- Models/
  - Person.cs _#Representa los datos y la lógica_
- WebAPI/
  - Controlers/
    - PersonController.cs _#Creación de nuestros endpoints y su comportamiento_
  - appsettings.json _#Conexión a nuestra base de datos_
  - Program.cs _#Creación de variable para nuestra cadena de conexión y registro de servicio_
- README.md _#Instrucciones_

## Instalación y ejecución

1. Deben clonar este repositorio:

- git clone https://github.com/JoseOH28/API-MVVM-SQLSERVER.git
- cd API-MVVM-SQLSERVER

2. Habralo en Visual studio e instale los paguetes NuGet **Microsoft.EntityFrameworkCore, Microsoft.EntityFrameworkCore.SqlServer, Microsoft.EntityFrameworkCore.Tools, Microsoft.VisualStudio.Web.CodeGeneration.Desing, Swashbuckle.AspNetCore** y ejecute la aplicación

## Funcionalidades

- Almacena datos personales como el nombre y la edad
- Lista las personas para que podamos visualizar los datos guardados
- Nos permite ver una persona mediante el id
- Edita los datos de las personas
- Elimina personas
