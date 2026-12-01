FROM python:3.12-alpine

WORKDIR /poll

COPY requirements.txt .

RUN  python3 -m venv .venv \
    && source .venv/bin/activate \
    && pip install -r requirements.txt

COPY . .

EXPOSE 80

# RUN docker run -d --name redis -p 6379:6379 redis:8-alpine
