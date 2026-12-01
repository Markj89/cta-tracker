FROM node:18-alpine

LABEL maintainer="Marcus Jackson <marcusj98@gmail.com>"

WORKDIR /app

# Copy build files
COPY package.json .

#buildkit
RUN npm install --legacy-peer-deps

# Copy code files
COPY . .

RUN npm run build

EXPOSE 8080

CMD ["npm", "buiid"]
