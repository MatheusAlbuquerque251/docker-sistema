# imagem do Python 3.11, versão slim
FROM python:3.11-slim
WORKDIR /app
# primeiro, só o arquivo de dependências
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
# a porta em que a API escuta (veja o app.py)
EXPOSE 3000
# o arquivo que inicia a API
CMD ["python", "app.py"]
