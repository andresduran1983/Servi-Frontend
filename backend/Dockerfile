# Etapa 1: Construcción (Build)
FROM node:18-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

# Etapa 2: Ejecución (Seguridad y Privilegio)
FROM node:18-slim
WORKDIR /app
# Crear un usuario no root (IE1: Buenas prácticas de seguridad)
RUN useradd -m appuser
USER appuser
# Copiamos solo los archivos necesarios
COPY --from=build /app /app
EXPOSE 5000
CMD ["node", "server.js"]