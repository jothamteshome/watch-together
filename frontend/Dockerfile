FROM node:24-slim

WORKDIR /app

COPY frontend/package*.json ./
RUN npm ci

COPY frontend/index.html frontend/vite.config.ts frontend/tailwind.config.ts frontend/tsconfig*.json ./
COPY frontend/public ./public
COPY frontend/src ./src
COPY shared /shared

ARG VITE_APP_BACKEND_URL
RUN npm run build

EXPOSE 5173

CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0", "--port", "5173", "--strictPort"]
