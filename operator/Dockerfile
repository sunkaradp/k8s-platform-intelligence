FROM python:3.11-slim
WORKDIR /app
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && apt-get purge -y --auto-remove python3-setuptools \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN python -m pip install --no-cache-dir --upgrade pip setuptools wheel \
    && pip install --no-cache-dir -r requirements.txt \
    && find /usr/local/lib/python3.11 -type d \( -iname 'setuptools*' -o -name 'pkg_resources' \) -prune -exec rm -rf {} + \
    && test -z "$(find /usr/local/lib/python3.11 -type d \( -iname 'setuptools*' -o -name 'pkg_resources' \) -print -quit)"
COPY app ./app
RUN useradd -u 10001 -m appuser
USER 10001
EXPOSE 8000
CMD ["python", "-m", "app.main"]
