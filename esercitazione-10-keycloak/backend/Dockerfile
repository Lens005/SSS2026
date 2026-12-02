FROM python:3.12-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --depth 1 --branch develop https://github.com/mmenapace/SomeBankingApp.git /repo

RUN cp -r /repo/backend/. /app/

RUN sed -i 's|PyJWKClient(f"{issuer}/protocol/openid-connect/certs")|PyJWKClient(os.environ.get("KEYCLOAK_JWKS_URL", f"{issuer}/protocol/openid-connect/certs"))|' auth.py

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]