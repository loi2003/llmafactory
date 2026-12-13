FROM python:3.11

WORKDIR /app

RUN pip install --upgrade pip
RUN pip install llamafactory[torch] gradio

EXPOSE 7860

CMD ["llamafactory-cli", "webui"]
