# 📡 free trading signals — daily picks: https://194-242-56-10.sslip.io/m/gh
# Static site: Vite build served by nginx
FROM node:22-alpine AS build
WORKDIR /web
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /web/dist /usr/share/nginx/html
EXPOSE 80
