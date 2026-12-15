# Stage 1: Builder
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install      #use npm ci when use package.json.lock file


# Stage 2: Production
FROM node:20-alpine
WORKDIR /app
# Create roboshop user
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop
# Copy production dependencies
COPY --from=builder /app/node_modules ./node_modules
# Copy application code with ownership
COPY --chown=roboshop:roboshop server.js ./
# Environment variables
ENV MONGO=true \
    REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
# Non-root execution
USER roboshop
EXPOSE 8080
CMD ["node", "server.js"]




















#FROM node:20
#WORKDIR /app
#COPY *.js .
#COPY *.json .
#ENV MONGO=true \
#    REDIS_URL="redis://redis:6379" \
#    MONGO_URL="mongodb://mongodb:27017/users"
#RUN npm install
#CMD ["node","server.js"]
