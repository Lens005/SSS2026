FROM node:22-alpine AS build

RUN apk add --no-cache git

WORKDIR /app

RUN git clone --depth 1 --branch main https://github.com/Lens005/SSS2026.git /repo

RUN cp -r /repo/esercitazione-03-somebanking/frontend/. /app/

RUN sed -i "s|http://127.0.0.1:8001|/api|g" src/app/core/services/bank.services.ts

RUN npm ci

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist/SomeBankingFrontend/browser /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]