FROM node:20
WORKDIR /app
COPY *.js .
COPY *.json .
ENV MONGO=true \
    REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
RUN npm install
CMD ["node","server.js"]
