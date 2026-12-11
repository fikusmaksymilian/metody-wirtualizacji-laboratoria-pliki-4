FROM python:3.12-slim
LABEL org.opencontainers.image.source="https://github.com/fikusmaksymilian/metody-wirtualizacji-laboratoria-pliki-4"
RUN useradd --system --no-create-home appuser
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
USER appuser
EXPOSE 5000
CMD ["gunicorn", "--bind", "127.0.0.1:5000", "--workers", "2", "--no-control-socket", "app:app"]
