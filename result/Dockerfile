### APPLICATION
FROM node:24-alpine

WORKDIR /result

COPY package*.json .

RUN npm ci --omit=dev

COPY . .

CMD ["npm","run","start"]

EXPOSE 80
