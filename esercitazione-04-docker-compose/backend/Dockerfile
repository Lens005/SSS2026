FROM python:3.12-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --depth 1 --branch main https://github.com/Lens005/SSS2026.git /repo

RUN cp -r /repo/esercitazione-03-somebanking/backend/. /app/

RUN pip install --no-cache-dir fastapi sqlalchemy uvicorn

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]