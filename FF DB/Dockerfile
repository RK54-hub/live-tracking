FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PORT=3000

WORKDIR /app

# Install Python dependencies
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source
COPY . /app

# Ensure DB file exists so app can open it (container runtime should mount volume for persistence)
RUN touch /app/bus_tracking.db || true

EXPOSE 3000

CMD ["/bin/sh", "-c", "gunicorn server:app --workers 4 --bind 0.0.0.0:$PORT"]
