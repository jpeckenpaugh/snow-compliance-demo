FROM python:3.12-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app

COPY pyproject.toml uv.lock .python-version ./
RUN uv sync --frozen --no-dev --no-install-project

COPY config ./config
COPY poc ./poc
COPY demo ./demo

EXPOSE 8000

CMD ["uv", "run", "--no-sync", "python", "poc/server.py"]
