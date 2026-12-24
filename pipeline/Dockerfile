# 📡 free trading signals — daily picks: https://194-242-56-10.sslip.io/m/gh
# Full pipeline: sources -> raw -> dbt -> simulation -> lab -> export
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app

# editable install: the package stays in /app/pipeline and finds warehouse/ and dados/ from the root
COPY pipeline/pyproject.toml pipeline/
COPY pipeline/lastro pipeline/lastro
RUN pip install -e ./pipeline

COPY warehouse warehouse
RUN mkdir -p dados web/public/data

WORKDIR /app/pipeline
CMD ["python", "-m", "lastro", "tudo"]
