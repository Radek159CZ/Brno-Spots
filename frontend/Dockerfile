# ---- Stage 1: build the React app with Node.js ----
FROM node:24-alpine AS build
WORKDIR /app

# Install dependencies first (cached until package files change)
COPY package.json package-lock.json ./
RUN npm ci

# Copy the rest of the source code and build it into /app/dist
COPY . .
ARG VITE_MAPY_API_KEY
RUN npm run build

# ---- Stage 2: serve the built files with nginx ----
FROM nginx:1.29-alpine
COPY --from=build /app/dist /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf