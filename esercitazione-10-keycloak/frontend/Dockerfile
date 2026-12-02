FROM node:22-alpine AS build

RUN apk add --no-cache git

WORKDIR /app

RUN git clone --depth 1 --branch develop https://github.com/mmenapace/SomeBankingApp.git /repo

RUN cp -r /repo/frontend/. /app/

RUN sed -i "s|http://127.0.0.1:8000|http://localhost:8084/api|g" src/app/core/auth.ts

RUN sed -i "s|http://localhost:8080|http://localhost:8084/auth|g" src/app/core/auth.ts

RUN npm ci

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist/SomeBankingFrontend/browser /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]