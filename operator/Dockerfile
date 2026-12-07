FROM python:3.11-slim
WORKDIR /app
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*
RUN python -m pip install --no-cache-dir --upgrade pip setuptools wheel
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && python -m pip uninstall -y setuptools
COPY app ./app
RUN useradd -u 10001 -m appuser
USER 10001
EXPOSE 8000
CMD ["python", "-m", "app.main"]
