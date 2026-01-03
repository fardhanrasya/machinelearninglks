# Use an official Python runtime as a parent image
FROM python:3.9-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV FLASK_APP=app.py

# Set work directory
WORKDIR /app

# Copy requirements file
COPY requirements.txt .

# Install python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application
COPY . .

# Expose port (adjust if you change the bind port in CMD)
EXPOSE 80

# Run the application with Gunicorn
# Adjust workers/threads as needed for production
CMD ["gunicorn", "--bind", "0.0.0.0:80", "app:app"]
