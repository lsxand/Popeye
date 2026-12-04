# POLL
FROM python:3.12-alpine AS base

WORKDIR /poll
COPY requirements.txt .
ENV PATH="/poll/.venv/bin:$PATH"

RUN python3 -m venv .venv \
&& pip install -r requirements.txt --no-cache-dir

RUN adduser -D -u 2000 poll
USER poll
COPY . .
EXPOSE 80


FROM base AS dev
CMD ["flask", "run", "--host=0.0.0.0", "--port=80"]

FROM base as prod
CMD ["gunicorn", "--bind", "0.0.0.0:80", "wsgi:app"]

