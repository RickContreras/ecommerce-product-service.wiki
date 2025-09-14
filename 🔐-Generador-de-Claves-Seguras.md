## Descripción

El script `scripts/generate_secrets.py` es una herramienta de seguridad que genera claves criptográficamente seguras para el proyecto. Utiliza el módulo `secrets` de Python para garantizar la aleatoriedad criptográfica adecuada.

## 📍 Ubicación

```
/workspaces/ecommerce-product-service/scripts/generate_secrets.py
```

## 🎯 Propósito

- Generar claves secretas para JWT y autenticación
- Crear contraseñas seguras para bases de datos
- Generar templates `.env` completos para producción
- Eliminar credenciales hardcodeadas del código fuente

## 🚀 Uso

### Modo Interactivo

```bash
python scripts/generate_secrets.py
```

El script mostrará un menú interactivo con las siguientes opciones:
1. Clave secreta general
2. Clave JWT
3. Contraseña de base de datos
4. Template completo `.env.production`
5. Todos los secretos individuales

### Comandos Específicos

```bash
# Generar clave secreta principal
python scripts/generate_secrets.py key

# Generar clave JWT
python scripts/generate_secrets.py jwt

# Generar contraseña de base de datos (16 caracteres por defecto)
python scripts/generate_secrets.py password

# Generar contraseña de longitud específica
python scripts/generate_secrets.py password 24

# Generar template .env.production completo
python scripts/generate_secrets.py template

# Mostrar ayuda
python scripts/generate_secrets.py help
```

## 📋 Tipos de Secretos Generados

| Tipo | Descripción | Longitud | Uso |
|------|-------------|----------|-----|
| `SECRET_KEY` | Clave principal de la aplicación | 32 bytes | Sesiones, cookies, cifrado general |
| `JWT_SECRET_KEY` | Clave específica para tokens JWT | 64 bytes | Autenticación JWT |
| `DB_PASSWORD` | Contraseña de base de datos | Configurable (16 por defecto) | Conexión a PostgreSQL |
| `RANDOM_TOKEN` | Token hexadecimal | 32 bytes | APIs, webhooks |

## 🛡️ Características de Seguridad

- **Aleatoriedad criptográfica**: Usa `secrets.token_urlsafe()` y `secrets.token_hex()`
- **URL-safe**: Las claves generadas son seguras para URLs
- **Caracteres seguros**: Evita caracteres problemáticos en contraseñas de DB
- **Longitud configurable**: Permite ajustar la longitud según necesidades

## 📄 Ejemplo de Salida

### Clave Individual
```bash
$ python scripts/generate_secrets.py key
SECRET_KEY=vQj8xR3mN2pL5sK9tY6wE1rT4uI7oP0aS3dF6gH9jK2lM5nB8vC1xZ4
```

### Template Completo
```bash
$ python scripts/generate_secrets.py template
```

Genera un archivo `.env.production` con:
```env
# Database Configuration
DATABASE_URL=postgresql://app_user_x4k8n2m9:P@ssw0rd123!vTz7&Qm@localhost:5432/app_db_w5r2t8

# Security Configuration - GENERADO AUTOMÁTICAMENTE
SECRET_KEY=vQj8xR3mN2pL5sK9tY6wE1rT4uI7oP0aS3dF6gH9jK2lM5nB8vC1xZ4
JWT_SECRET_KEY=mK7nH4jU9iY3tR6eW2qA5sD8fG1hJ0kL3zA9xC6vB5nM2pO4iU7yT1rE...
```

## ⚠️ Consideraciones de Seguridad

### ✅ Buenas Prácticas

- **Ejecutar solo en entornos seguros**
- **Nunca commitear las claves generadas**
- **Usar claves diferentes para cada entorno**
- **Rotar claves regularmente**
- **Almacenar en servicios de secretos (AWS Secrets Manager, Azure Key Vault)**

### ❌ Qué NO hacer

- No usar en desarrollo las mismas claves de producción
- No compartir claves por email o chat
- No hardcodear claves en el código
- No commitear archivos `.env.production`

## 🔄 Rotación de Claves

Para rotar claves en producción:

1. Generar nuevas claves:
   ```bash
   python scripts/generate_secrets.py template
   ```

2. Actualizar variables de entorno en el servidor

3. Reiniciar la aplicación

4. Verificar que todo funciona correctamente

## 🔗 Archivos Relacionados

- [`app/core/config.py`](../../app/core/config.py) - Configuración de la aplicación
- [`.env.example`](../../.env.example) - Template público de variables
- [`.gitignore`](../../.gitignore) - Archivos ignorados por Git
- [`alembic.ini`](../../alembic.ini) - Configuración de migraciones

## 🐛 Troubleshooting

### Error: `ModuleNotFoundError: No module named 'secrets'`
**Solución**: El módulo `secrets` está disponible desde Python 3.6+. Verifica tu versión:
```bash
python --version
```

### Error de permisos al crear archivos
**Solución**: Ejecuta desde la raíz del proyecto:
```bash
cd /workspaces/ecommerce-product-service
python scripts/generate_secrets.py
```

### Las claves se ven "raras"
**Explicación**: Es normal. Las claves usan codificación base64 URL-safe que incluye letras, números, guiones y guiones bajos.

## 📚 Referencias

- [Python secrets module](https://docs.python.org/3/library/secrets.html)
- [OWASP Key Management](https://owasp.org/www-project-cheat-sheets/cheatsheets/Key_Management_Cheat_Sheet.html)
- [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/)

---

**📝 Nota**: Este script es parte del sistema de seguridad del proyecto. Mantén siempre actualizada esta documentación cuando modifiques el script.