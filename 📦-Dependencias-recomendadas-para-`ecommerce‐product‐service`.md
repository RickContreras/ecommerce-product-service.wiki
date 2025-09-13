## ⚡ Librerías esenciales (núcleo FastAPI)

Estas son el **corazón del microservicio**:

| Librería            | Uso                                                         |
|---------------------|--------------------------------------------------------------|
| `fastapi`            | Framework principal para construir APIs rápidas y tipadas   |
| `uvicorn`             | Servidor ASGI para correr FastAPI en desarrollo/producción |
| `pydantic` *(ya incluida en FastAPI)* | Validación de datos y configuración (.env) |
| `python-dotenv`      | Cargar variables desde `.env` durante desarrollo             |

📌 **Instalación mínima:**
```bash
pip install fastapi uvicorn pydantic python-dotenv
```

---

## 🗄️ Base de datos y ORM (persistencia)

Necesitarás conectarte a una base relacional (PostgreSQL recomendado):

| Librería                 | Uso                                                  |
|----------------------------|------------------------------------------------------|
| `SQLAlchemy`                 | ORM para definir modelos y hacer consultas        |
| `alembic`                        | Migraciones de base de datos                        |
| `psycopg2-binary` *(si usas PostgreSQL)* | Driver de base de datos                      |
| `databases` *(opcional)*       | Acceso async a DB, si quieres queries asíncronas |

📌 **Instalación:**
```bash
pip install sqlalchemy alembic psycopg2-binary
```

---

## 🧪 Testing y calidad de código

| Librería              | Uso                                         |
|----------------------------|---------------------------------------------|
| `pytest`                        | Framework de testing                            |
| `httpx`                           | Cliente HTTP asíncrono para tests de endpoints |
| `pytest-asyncio`                | Soporte async/await en tests                    |

📌 **Instalación:**
```bash
pip install pytest pytest-asyncio httpx
```

---

## 📦 Serialización, rendimiento y utilidades

| Librería                | Uso                                                       |
|-------------------------------|------------------------------------------------------------|
| `orjson`                              | Serialización JSON ultrarrápida (más rápida que `json`) |
| `python-multipart`              | Soporte para subir archivos/imágenes (si lo necesitas) |
| `loguru`                                     | Logging avanzado y simple                                  |

📌 **Instalación:**
```bash
pip install orjson python-multipart loguru
```

---

## 📡 Comunicación entre microservicios (opcional)

Esto es opcional, pero recomendado si vas a **emitir eventos** como `ProductoCreado`:

| Librería               | Uso                                      |
|-----------------------------|-------------------------------------------|
| `aiokafka`                       | Cliente Kafka asíncrono                         |
| `pika`                                      | Cliente RabbitMQ                                     |
| `faststream` *(moderna)*           | Framework para eventos en FastAPI                |

📌 Solo instala si vas a usar broker. Ejemplo con Kafka:
```bash
pip install aiokafka
```

---

## 🛡️ Seguridad y autenticación (opcional)

| Librería             | Uso                                                  |
|-----------------------------|---------------------------------------------------------|
| `python-jose`                        | Firmar/verificar JWT                                        |
| `passlib[bcrypt]`                         | Hasheo de contraseñas                                     |
| `fastapi-security` *(opcional)*   | Helpers para OAuth2, scopes, etc.         |

📌 Solo si vas a manejar auth desde este microservicio.

---

## 📝 Resumen — `requirements.txt` base recomendado

```txt
fastapi
uvicorn[standard]
pydantic
python-dotenv
sqlalchemy
alembic
psycopg2-binary
pytest
pytest-asyncio
httpx
orjson
python-multipart
loguru
```

*(Y si usas Kafka/RabbitMQ, añadir `aiokafka` o `pika` respectivamente.)*

