paso a paso de la creacion del aplicativo
# 1. comprobar entorno dse herramientas

## comprobar Docker
docker --version

## Comprobar wsl
wsl --version

## 	Las distribuciones Linux instaladas y sus versiones
wsl -l -v

## informacion de Docker
docker info

## Contenedores que se estan ejecutando
docker ps

# 2. Descargar las imagenes de oracle
antes de descargar las imagenes validamos

## muestra el espacio libre de tu unidad C
Get-PSDrive C

## espacio utilizado por Docker
docker system df


## primera imagen de docker descargada
docker pull container-registry.oracle.com/database/free:latest-lite

## verificamos en docker
docker images

docker system df

## segunda imagen de docker
docker pull container-registry.oracle.com/database/free:latest

# 3. creamos los volumenes

## Volumen docker
docker volume create oracledbdata

## inspeccionemos el volumen
inspeccionemos el volumen

## comprobamos
docker volume ls

# 4. Crear el contenedor


## Comprobar que no exista otro contenedor con el mismo nombre
docker ps -a

## Comprobar que el volumen siga existiendo
docker volume inspect oracledbdata

## Comprobar que el puerto 1521 esté libre
Get-NetTCPConnection -LocalPort 1521 -State Listen -ErrorAction SilentlyContinue

## comando para crear el contenedor
docker run -d `
    --name oracle-free `
    --restart unless-stopped `
    -p 1522:1521 `
    --env ORACLE_PWD `
    -v oracledbdata:/opt/oracle/oradata `
    container-registry.oracle.com/database/free:latest

## verificamos
docker ps -a

## ver los logs
docker logs --tail 50 oracle-free

## ver logs en tiempo real
docker logs -f oracle-free

# 5. Crear el usuario desarrolador dentro de oracle
-- 1. Crear el usuario de la aplicación
CREATE USER LIFE_RPG
IDENTIFIED BY "Cambia_Esta_Clave_2026"
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP
QUOTA 100M ON USERS;

-- 2. Permitir que el usuario se conecte
GRANT CREATE SESSION TO LIFE_RPG;

-- 3. Permitir crear objetos de base de datos
GRANT CREATE TABLE TO LIFE_RPG;
GRANT CREATE SEQUENCE TO LIFE_RPG;
GRANT CREATE VIEW TO LIFE_RPG;
GRANT CREATE PROCEDURE TO LIFE_RPG;
GRANT CREATE TRIGGER TO LIFE_RPG;

## Inspeccionar base de datos
-- Identificar el usuario conectado
SELECT USER
FROM DUAL;

-- Identificar el servicio de conexión
SELECT SYS_CONTEXT('USERENV', 'SERVICE_NAME') AS SERVICE_NAME
FROM DUAL;

-- Consultar los privilegios del usuario
SELECT PRIVILEGE
FROM USER_SYS_PRIVS
ORDER BY PRIVILEGE;

# Comandos git
|Comando	|Responsabilidad|
| --- | --- |
|git status	|Consultar el estado
|git add	|Preparar cambios
|git diff --cached	|Revisar cambios preparados
|git commit	|Crear una versión local
|git push	|Publicar commits
|git pull	|Obtener cambios remotos
|git log	|Consultar el historial

## Cracion de las tablas
sql/ddlTablas.sql

## pruebas de reglas en base de datos