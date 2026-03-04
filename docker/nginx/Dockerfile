FROM node:20-alpine AS frontend-builder
WORKDIR /app

COPY vpluse_front_clean/package*.json ./
RUN npm ci

COPY vpluse_front_clean/ ./
ARG VITE_API_URL
ARG VITE_SENTRY_DSN
ENV VITE_API_URL=$VITE_API_URL
ENV VITE_SENTRY_DSN=$VITE_SENTRY_DSN
RUN npm run build

FROM nginx:1.27-alpine
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=frontend-builder /app/dist /usr/share/nginx/html
