ARG BUILD_FROM=ghcr.io/hassio-addons/base:14.3.2
FROM ${BUILD_FROM}

# Instalar Node.js y npm
RUN apk add --no-cache nodejs npm

# Crear carpeta de la app
WORKDIR /usr/src/app

# Copiar archivos
COPY run.sh /run.sh
RUN chmod a+x /run.sh

CMD [ "/run.sh" ]
