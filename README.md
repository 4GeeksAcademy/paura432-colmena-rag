# El asistente de Colmena Coworking

Proyecto RAG del bootcamp AI Engineering de 4Geeks, hecho a partir del template [`machine-learning-python-template`](https://github.com/4GeeksAcademy/machine-learning-python-template). El asistente responde las preguntas de los miembros de Colmena Coworking usando solo sus documentos internos, cita de dónde saca cada dato y admite cuando no lo sabe.

> En preparación: faltan los documentos de Colmena en `data/raw/docs/`, las 5 preguntas de prueba propias, el notebook y `src/rag.py`.

## Configuración

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # y rellenar la clave y los modelos; .env no se sube
```

`.env` necesita `LLM_API_URL`, `LLM_API_KEY`, `EMBEDDING_MODEL` (id completo del modelo pplx-embed) y `LLM_MODEL` (id completo de un modelo de chat), sin espacios alrededor del `=`.
