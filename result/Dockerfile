### APPLICATION
FROM node:24-alpine

WORKDIR /result

COPY package*.json .

RUN npm ci --omit=dev

RUN adduser -D -H -u 2000 result

USER result

COPY . .

CMD ["node", "server.js"]

EXPOSE 80
