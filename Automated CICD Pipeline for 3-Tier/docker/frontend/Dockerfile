FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Set ANGULAR_DIST_PATH to the folder containing index.html.
ARG ANGULAR_DIST_PATH=dist
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/${ANGULAR_DIST_PATH}/ /usr/share/nginx/html/
EXPOSE 80
