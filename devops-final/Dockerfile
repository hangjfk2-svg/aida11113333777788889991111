FROM node:20-alpine

WORKDIR /app

# Слой с зависимостями: кэшируется, пока package*.json не изменились
COPY package*.json ./
RUN npm ci --omit=dev

# Слой с исходным кодом: меняется чаще, поэтому ниже
COPY src/ ./src/

EXPOSE 3000

CMD ["node", "src/server.js"]
