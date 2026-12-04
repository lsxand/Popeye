# POLL
FROM python:3.12-alpine

WORKDIR /poll

COPY requirements.txt .

RUN python3 -m venv .venv \
    && source .venv/bin/activate \
    && pip install -r requirements.txt --no-cache-dir

COPY . .

ENV PATH="/poll/.venv/bin:$PATH"

# CMD ["flask", "run", "--host=0.0.0.0", "--port=80"]
CMD ["gunicorn", "--bind", "0.0.0.0:80", "wsgi:app"]

EXPOSE 80
