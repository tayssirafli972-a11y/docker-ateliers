FROM python:3.12-slim
WORKDIR /app
ENV APP_VERSION=1.2
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --create-home appuser
USER appuser
EXPOSE 5000
HEALTHCHECK --interval=5s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request as u; u.urlopen('http://localhost:5000/health')" \
        || exit 1
CMD ["python", "app.py"]
