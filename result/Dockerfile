### APPLICATION
FROM node:24

WORKDIR /result

COPY package*.json .

RUN apt update && npm ci

COPY . .

CMD ["npm","run","start"]

EXPOSE 3000
