from python:3.9-slim
Workdir /app
Copy requirements.text .
Run pip install -r requirements.txt
Copy . .
Expose 8000
CMD ["python", "app.py"]