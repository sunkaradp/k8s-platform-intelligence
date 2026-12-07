FROM python:3.11-slim
WORKDIR /app
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && apt-get purge -y --auto-remove python3-setuptools \
    && rm -rf /var/lib/apt/lists/*
RUN python -m pip install --no-cache-dir --upgrade pip setuptools wheel
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && find /usr/local/lib/python3.11/site-packages /usr/lib/python3/dist-packages -maxdepth 1 \( -name 'setuptools' -o -name 'setuptools-*.dist-info' -o -name 'pkg_resources' \) -exec rm -rf {} +
COPY app ./app
RUN useradd -u 10001 -m appuser
USER 10001
EXPOSE 8000
CMD ["python", "-m", "app.main"]
