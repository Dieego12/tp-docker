# TP Integrador de Docker – Mini aplicación HTML con Nginx

# Objetivo del TP
- Reforzar el manejo de Git y repositorios remotos.
- Comprender el ciclo de vida de un contenedor Docker.
- Integrar una aplicación simple dentro de un entorno contenerizado reproducible.
- Documentar el proceso técnico y los comandos empleados.

# Descripción
Este proyecto es una **página HTML estática** servida por **Nginx** dentro de un contenedor Docker.
Se utiliza una **imagen base oficial** de Docker Hub (`nginx:alpine`) y se construye una **imagen personalizada**
que copia `index.html` dentro del contenedor.

# Requisitos
- Docker instalado (Docker Desktop / Engine).
- Git para clonar el repositorio.

# Ejecución rápida
```bash
# Clonar repo
git clone https://github.com/Dieego12/tp-docker.git
cd tp-docker

# (Opcional) Traer explícitamente la imagen base
docker pull nginx:alpine

# Construir imagen personalizada
docker build -t tp-docker:1.0.0 .

# Ejecutar contenedor mapeando puerto
docker run --name web-tp -d -p 8080:80 tp-docker:1.0.0