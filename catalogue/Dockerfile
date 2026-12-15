FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install

FROM node:20-alpine
WORKDIR /app
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop
COPY --from=builder /app/node_modules ./node_modules
RUN chown -R roboshop:roboshop /app
COPY server.js .
ENV MONGO=true \
    MONGO_URL=mongodb://mongodb:27017/catalogue
USER roboshop
EXPOSE 8080
CMD ["node", "server.js"]


#FROM node:20
#WORKDIR /app
#COPY *.js .
#COPY *.json .
#RUN npm install
#ENV MONGO=true \
#    MONGO_URL="mongodb://mongodb:27017/catalogue"
#CMD ["node","server.js"]
#
#

