FROM node:26.15.0-alpine@sha256:df75aada7d777a1df91caffb68473c444bd6c9704280d878e6d66b4f638a58d3

WORKDIR /app

COPY . .

RUN npm ci

USER node
