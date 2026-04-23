FROM python:3.11-slim

WORKDIR /app

# Install dependencies first (better caching)
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# Copy app
COPY app.py .

# Use production server
EXPOSE 5000

CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]