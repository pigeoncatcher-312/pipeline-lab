# Базовый образ обновлен с python:3.8-slim: на нем Trivy находил
# CRITICAL-уязвимости, поддержка Python 3.8 прекращена.
FROM python:3.12-slim

# OpenSSL и glibc в базовом образе отстают от security-обновлений Debian.
# Подтягиваем только их, остальные пакеты не трогаем (см. .trivyignore).
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends --only-upgrade \
        libssl3t64 openssl openssl-provider-legacy libc6 libc-bin \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
