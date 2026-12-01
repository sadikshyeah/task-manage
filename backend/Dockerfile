# build context is the repo root (needed for package-lock.json and npm workspaces)
# docker build -f backend/Dockerfile -t task-manage-backend .

# --- build stage: install all deps and compile TypeScript ---
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json .npmrc ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace backend

COPY backend/ backend/
RUN npm run build --workspace backend

# --- runtime stage: only production deps + compiled code ---
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app

COPY package.json package-lock.json .npmrc ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace backend --omit=dev && npm cache clean --force

COPY --from=build /app/backend/dist backend/dist
# schema is read from src/db/schema.sql relative to the working dir
COPY backend/src/db/schema.sql backend/src/db/schema.sql

WORKDIR /app/backend
USER node
EXPOSE 5000
CMD ["node", "dist/server.js"]
