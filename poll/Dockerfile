FROM python:3.12-alpine

WORKDIR /frontend

COPY requirements.txt .

RUN  python3 -m venv .venv \
    && source .venv/bin/activate \
    && pip install -r requirements.txt

COPY . .

RUN source .venv/bin/activate \
    # && flask run --host=127.0.0.1 --port=80 
    && gunicorn --bind 0.0.0.0:80 wsgi:app

EXPOSE 80

# RUN docker run -d --name redis -p 6379:6379 redis:8-alpine
