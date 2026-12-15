
# Stage 1: Builder
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev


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
    MONGO_URL=mongodb://mongodb:27017/catalogue

# Non-root execution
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

