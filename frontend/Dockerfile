# Etapa 1: Construcción (Build)
FROM node:18-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build  # Esto genera la carpeta 'dist' o 'build'

# Etapa 2: Servidor de Producción (Optimización)
FROM nginx:alpine
# Copiamos solo lo necesario desde la etapa anterior
COPY --from=build /app/dist /usr/share/nginx/html
# Exponemos el puerto estándar para web
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]