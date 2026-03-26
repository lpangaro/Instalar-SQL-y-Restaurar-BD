-----

# 🐳 Guía de Instalación: SQL Server en macOS con Docker

Esta guía te permitirá configurar un entorno de SQL Server en tu Mac (especialmente para chips **Apple Silicon M1/M2/M3/M4**) utilizando Docker y VS Code, reemplazando el uso de SQL Server Management Studio (SSMS).

-----

## 🛠 Paso 1: Instalar Docker Desktop

Docker nos permitirá crear un contenedor para ejecutar SQL Server de forma aislada.

1.  Ve a la página oficial de [Docker Desktop](https://www.docker.com/products/docker-desktop/).
<img width="1470" height="956" alt="1 web docker" src="https://github.com/user-attachments/assets/62594f2d-d3cd-450e-8670-4c393a7ec262" />

2.  Descarga la versión **"Apple Silicon"** ([o directamente desde este link](https://desktop.docker.com/mac/main/arm64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module&_gl=1*1gm7s1g*_gcl_au*MzY0NTY0MjM3LjE3NzQ0ODQ2MDM.*_ga*MTI3MDY0MzQ3LjE3NzQ0ODQ2MDQ.*_ga_XJWPQMJYHQ*czE3NzQ0ODQ2MDQkbzEkZzEkdDE3NzQ0ODQ2MzEkajMzJGwwJGgw)).
3.  Abre el archivo `.dmg` y arrastra Docker a la carpeta de **Aplicaciones**.
<img width="1470" height="956" alt="2 instalar docker" src="https://github.com/user-attachments/assets/c91aaea9-76d0-43eb-8360-63f6af79a3f9" />
4.  Abrí la app Docker y seguí la instalación recomendada.
<img width="1012" height="932" alt="3 Abrir docker para terminar de instalarlo" src="https://github.com/user-attachments/assets/4af2d216-b785-4129-9d45-1c659d57a730" />
5. Luego podes iniciar sesion con la cuenta de google de la facu 😉
   <img width="1382" height="832" alt="4 Iniciar sesion con google" src="https://github.com/user-attachments/assets/9ba32926-8663-418b-aea8-972af305dfa3" />
6. Docker esta listo ✅
<img width="1382" height="832" alt="5 Docker listo" src="https://github.com/user-attachments/assets/c92d3433-b6b9-4ed2-a07f-72ab468c77f2" />

-----
## 🚀 Paso 2: Descargar e Iniciar SQL Server

Usaremos la imagen de **Azure SQL Edge**, que está optimizada para la arquitectura ARM de las nuevas Mac.
1.  Abre la **Terminal** de tu Mac.
2.  Copia y pega el siguiente comando:
<!-- end list -->
```bash
docker run --cap-add SYS_PTRACE -e "ACCEPT_EULA=1" -e "MSSQL_SA_PASSWORD=Pasword123" \
-p 1433:1433 --name sql_utn -d \
mcr.microsoft.com/azure-sql-edge
```
🤓 ¿Qué acabas de ejecutar?
  + docker run: Crea e inicia un nuevo contenedor basado en una imagen.
  + --cap-add SYS_PTRACE: Permite que SQL Server rastree procesos del sistema, algo necesario para que el motor de base de datos funcione correctamente en Linux/Docker.
  + -e "ACCEPT_EULA=1": Variable de entorno para aceptar la licencia de Microsoft (sin esto el contenedor se apaga solo).
  + -e "MSSQL_SA_PASSWORD=...": Define la contraseña del usuario administrador (sa).
  + -p 1433:1433: Mapeo de puertos. El puerto de tu Mac (izq) se conecta al puerto del contenedor (der). El 1433 es el estándar de SQL Server.
  + --name sql_utn: Le pone un nombre "humano" al contenedor para que no tengas que usar un ID largo y feo.
  + -d: Modo detached. Hace que el contenedor corra de fondo y no te bloquee la terminal.

> [\!IMPORTANT]
> **Sobre la contraseña:** Si, me di cuenta, escribi mal "Password" `Pasword123`. Pero si la cambias, **anótala**. La vas a necesitar cuando menos lo esperes y creeme que no queres terminar buscando tutoriales en YouTube de cómo restablecerla.
<img width="1092" height="744" alt="7 Iniciar Docker listo" src="https://github.com/user-attachments/assets/6d8b8f4a-0136-40c7-9861-6b4474bcabf3" />

-----

## 📂 Paso 3: Cargar el archivo .bak al Contenedor

A diferencia de Windows, aquí debemos "inyectar" el archivo de respaldo dentro del servidor virtual.

1.  Descarga el [archvio](https://github.com/lpangaro/Instalar-SQL-y-Restaurar-BD/blob/main/GD2015C1.bak) `.bak` proporcionado por la catedra 
2.  En la Terminal, ejecuta:

<!-- end list -->

```bash
docker cp ~/Downloads/GD2015C1.bak sql_utn:/var/opt/mssql/data/
```
🤓 ¿Qué hace este comando?
  + docker cp: Es el comando de "copia" entre tu computadora física y el mundo virtual de Docker.
  + ~/Downloads/GD2015C1.bak: Es la ruta de origen (donde está el archivo en tu Mac).
  + sql_utn:/var/opt/mssql/data/: Indica el destino. Le decimos: "Copia esto dentro del contenedor llamado 'sql_utn', específicamente en la carpeta interna donde SQL Server guarda sus datos".

<img width="1092" height="744" alt="8 Copiar BD a docker" src="https://github.com/user-attachments/assets/9c364567-f726-47d1-a05e-49c5e69aaeb0" />

-----

## 🔌 Paso 4: Configurar VS Code

Usaremos VS Code como nuestro cliente de base de datos. El manual de la catedra recomienza la app Azure pero Microsoft le esta dejando de dar soporte y recomineda usar VS Code 

1.  Instala la [extensión](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) **SQL Server (mssql)** de Microsoft.
<img width="1582" height="1035" alt="9 Extension VScode" src="https://github.com/user-attachments/assets/52194ff3-ed65-4418-b80b-ac72db68d465" />

2.  Haz clic en el icono de SQL Server en la barra lateral y presiona **Add Connection (+)**.

3.  Completa los datos de la siguiente manera:
      * **Server name:** `localhost`
      * **Authentication Type:** `SQL Login`
      * **User name:** `sa`
      * **Password:** `Pasword123` (o la que hayas puesto).
      * **Trust server certificate:** `True` (importante en entornos locales).
<img width="1582" height="1035" alt="10 Add conection" src="https://github.com/user-attachments/assets/8d99ad2f-1500-49bf-b630-dc4dae4a8839" />

>[!CAUTION]
Te va a salir un cartel de error, no importa, dale "Enable 'Trust Server Certificate'" y siga siga


<img width="1582" height="1035" alt="11 Aceptar" src="https://github.com/user-attachments/assets/b83ae21c-0b9e-432b-a9e5-b29507b7340d" />

-----

## 📥 Paso 5: Restaurar la Base de Datos

Finalmente, ejecutaremos el script para dar de alta los datos.

1.  Una vez conectado, haz clic derecho sobre `localhost` y selecciona **New Query**.
<img width="1582" height="1035" alt="12 New query" src="https://github.com/user-attachments/assets/989b986e-1403-45fa-815a-c1192215d203" />

2.  Copia, Pega el siguiente código:

<!-- end list -->

```sql
RESTORE DATABASE GestionDatosUTN 
FROM DISK = '/var/opt/mssql/data/GD2015C1.bak' 
WITH MOVE 'GESTION2009_Data' TO '/var/opt/mssql/data/GestionDatosUTN.mdf',
MOVE 'GESTION2009_Log' TO '/var/opt/mssql/data/GestionDatosUTN.ldf';
```
🤓 Explicación del Script SQL:
  + RESTORE DATABASE: Comando para crear una base de datos a partir de un backup.
  + FROM DISK: Le dice a SQL Server que el backup está en la ruta interna que usamos en el Paso 3.
  + WITH MOVE: ¡Este es clave! Como el backup fue creado en una PC ajena (posiblemente Windows con otras rutas), le estamos diciendo: "No busques las carpetas originales, mové los datos (.mdf) y los registros (.ldf) a estas nuevas carpetas dentro de mi Docker".

3. Para ejecutarlo le podes dar a "play" ▶︎ o seleccionas todo el texto y apretas ⌘+⇧+E
Se va a abrir una especie de terminal llamada Query Results con muchas lineas, eso es bueno!
4. En este momento ya deberías poder ver las tablas, para eso parate con el mouse sobre la carpeta "Databases" y presioná el boton de refresh ↻
<img width="1582" height="1035" alt="14 Refresh" src="https://github.com/user-attachments/assets/98899aff-0d6f-426b-b9f7-29dde553ab18" />

### ✅ ¡Listo\! Ahora andá a localhost > Databases > GestionDatosUTN > Tables
Ahí estan tus tablas.
<img width="1582" height="1035" alt="15 Ver tablas" src="https://github.com/user-attachments/assets/ff789833-e7ed-47eb-8962-6463dd1987d4" />

Ya puedes empezar a realizar tus consultas de SQL desde la comodidad de tu Mac.

Ahora recordá que cada vez que quieras utilizar esta base de datos tenes que primero abrir la app de docker, en el menú de la izquierda abrir "Containers" y darle a play. Una vez listo desde VS code en el icono de la extension SQL presionas "localhost" y se deberia conecar sin problema

<img width="1382" height="832" alt="Captura de pantalla 2026-03-26 a la(s) 10 07 13 a  m" src="https://github.com/user-attachments/assets/a97423ca-1715-4d0d-919d-46841b53f2b7" />

