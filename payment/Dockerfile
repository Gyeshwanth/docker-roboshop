# Stage 1: Builder
FROM python:3.12-alpine AS builder
WORKDIR /app
# Install build dependencies
RUN apk add --no-cache \
    build-base \
    linux-headers \
    python3-dev
# Copy requirements
COPY requirements.txt .
# Install Python dependencies
RUN pip install --no-cache-dir --prefix=/install \
    -r requirements.txt

# Stage 2: Production
FROM python:3.12-alpine
WORKDIR /app
# Runtime dependencies only
RUN apk add --no-cache pcre
# Create roboshop user and group
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop
# Copy installed dependencies
COPY --from=builder /install /usr/local
# Copy application files
COPY --chown=roboshop:roboshop payment.ini ./
COPY --chown=roboshop:roboshop *.py ./
# Environment variables
ENV CART_HOST=cart \
    CART_PORT=8080 \
    USER_HOST=user \
    USER_PORT=8080 \
    AMQP_HOST=rabbitmq \
    AMQP_USER=roboshop \
    AMQP_PASS=roboshop123 \

# Run as non-root user
USER roboshop
EXPOSE 8080
CMD ["uwsgi", "--ini", "payment.ini"]



















#FROM python:3
#WORKDIR /app
#COPY requirements.txt .
#COPY payment.ini .
#COPY *.py .
#RUN pip3 install -r requirements.txt
#ENV CART_HOST=cart \
#    CART_PORT=8080 \
#    USER_HOST=user \
#    USER_PORT=8080 \
#    AMQP_HOST=rabbitmq \
#    AMQP_USER=roboshop \
#    AMQP_PASS=roboshop123
#
#CMD ["uwsgi","--ini", "payment.ini"]
#
