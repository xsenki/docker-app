# docker-app

Imagen Docker de la web biblioteca-web (Apache + PHP 8.2) para desplegarla en cualquier servidor con Docker.
Autor/a: Steven Arce · 2º DAW · Despliegue de Aplicaciones Web

## Requisitos

- Docker Engine
- Git

## Estructura

- `apache/Dockerfile`: imagen de la web con Apache, PHP 8.2 y la extensión pdo_mysql.
- `apache/biblioteca-web/`: la web; tiene su propio repositorio, por eso no está aquí y se clona aparte.
- `red-biblioteca`: red puente para conectar los contenedores `web` y `bd`.
- Volumen de datos MySQL: almacenamiento persistente montado en `/var/lib/mysql` del contenedor `bd`..

## Puesta en marcha

1. Clonar:

```
git clone https://github.com/xsenki/docker-app.git
cd docker-app/apache
git clone https://github.com/AnaFlames/biblioteca-web.git
```

2. Construir y arrancar:

```
docker build -t my-php-image .
docker run -d --name my-php-container -p 8090:80 my-php-image
```

3. Construir y arrancar la web (`web`) conectada a `red-biblioteca`:

```
docker network create red-biblioteca
docker volume create datos-biblioteca
docker run -d --name bd --network red-biblioteca -v datos-biblioteca:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=<password> -e MYSQL_DATABASE=biblioteca biblioteca-mysql
```

4. Abrir `http://192.168.56.102:8090`.

## Puertos

| Servidor | Contenedor | Servicio |
|----------|------------|----------|
| 8090     | 80         | Apache (web) |
| —        | 3306       | MySQL (bd) |
