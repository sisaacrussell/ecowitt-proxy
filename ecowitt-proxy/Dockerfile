FROM python:3.12-alpine3.24

# Apply Alpine security fixes that may not yet be in the Python base image.
RUN apk upgrade --no-cache

WORKDIR /app
COPY requirements.txt /app/requirements.txt
RUN python -m pip install --no-cache-dir -r /app/requirements.txt

COPY app/ /app
RUN chmod +x /app/run.sh

CMD ["./run.sh"]
