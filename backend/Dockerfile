# Base image: official Python 3.13, the small "slim" variant
FROM python:3.13-slim

# Folder inside the container where the app will live
WORKDIR /app

# 1) Copy only the dependency list first...
COPY requirements.txt /app

# 2) ...and install it (use -r and --no-cache-dir)
RUN pip install --no-cache-dir -r requirements.txt

# 3) Now copy the application code (the app folder)
COPY app ./app

# Port the app listens on (documentation only)
EXPOSE 8000

# Start uvicorn – listen on all interfaces, not just localhost
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]