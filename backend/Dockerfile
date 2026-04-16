FROM python:3.9-slim
WORKDIR /app
RUN  apt-get update -y && apt-get install -y --no-install-recommends tini \
     && groupadd appgroup \
     && useradd -m  -g appgroup appuser
     
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && chown -R appuser:appgroup /app 
COPY . .
USER appuser 
ENTRYPOINT [ "tini","--" ]
CMD [ "python","app.py" ]
