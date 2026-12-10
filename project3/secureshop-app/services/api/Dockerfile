FROM cgr.dev/chainguard/python:latest-dev@sha256:d3a936559d7eb2e065acf7922094f2e256655cd72876527ed9603ee7398f3626 AS build
WORKDIR /app
RUN python -m venv /app/venv
ENV PATH="/app/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes --only-binary :all: -r requirements.txt && pip uninstall -y pip

FROM cgr.dev/chainguard/python:latest@sha256:f6d8571ccb3fb485211881399211d4d510cfc885d63950fc1400bc7d1b905685
WORKDIR /app
ENV PATH="/app/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
COPY --from=build /app/venv /app/venv
COPY app/ ./app/
EXPOSE 8080
USER 65532
ENTRYPOINT ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
