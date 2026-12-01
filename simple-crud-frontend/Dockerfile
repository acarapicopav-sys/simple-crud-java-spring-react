FROM node:14-bullseye
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
ENV HOST=0.0.0.0
ENV CI=true
EXPOSE 3000
CMD ["npm","start"]
