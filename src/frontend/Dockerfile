FROM node:18-alpine3.17 AS build
WORKDIR /nsse-frontend
COPY package*.json ./
RUN npm ci --silent --only=production
COPY . .
RUN npm run build

FROM nginx/nginx-unprivileged:1.31.11-alpine
COPY --from=build /nsse-frontend/dist /usr/share/nginx/html
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx/nginx.conf /etc/nginx/conf.d/nginx.conf
USER nginx
HEALTHCHECK cmd curl --fail http://localhost:80/ || exit 1
EXPOSE 80
ENTRYPOINT ["nginx", "-g", "daemon off;"]