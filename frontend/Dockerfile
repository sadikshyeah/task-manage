# build context is the repo root (needed for package-lock.json and npm workspaces)
# docker build -f frontend/Dockerfile --build-arg VITE_API_URL=http://localhost:5001/api -t task-manage-frontend .

# --- build stage: build static files with Vite ---
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json .npmrc ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace frontend

COPY frontend/ frontend/

# vite puts this into the JS at build time, so it has to be a build arg
ARG VITE_API_URL=http://localhost:5001/api
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build --workspace frontend

# --- runtime stage: serve the static files with nginx ---
FROM nginx:alpine
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/frontend/dist /usr/share/nginx/html
EXPOSE 80
