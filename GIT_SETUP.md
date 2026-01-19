# Configuración de Git y GitHub

## ✅ Git ya está configurado con:
- Usuario: ashepocket
- Email: asshepocket@gmail.com

## 🔑 Crear un Personal Access Token (PAT) en GitHub

1. Ve a GitHub.com e inicia sesión
2. Haz clic en tu foto de perfil (esquina superior derecha)
3. Selecciona **Settings**
4. En el menú lateral izquierdo, ve a **Developer settings**
5. Haz clic en **Personal access tokens** → **Tokens (classic)**
6. Haz clic en **Generate new token** → **Generate new token (classic)**
7. Dale un nombre al token (ej: "Mi PC - Git")
8. Selecciona el scope **repo** (esto te dará acceso completo a repositorios)
9. Haz clic en **Generate token** al final
10. **¡IMPORTANTE!** Copia el token inmediatamente (solo se muestra una vez)

## 📝 Usar el token

Cuando hagas `git push` y te pida credenciales:
- **Username**: ashepocket (o tu username de GitHub)
- **Password**: Pega aquí el Personal Access Token (NO tu contraseña de GitHub)

## 🔄 Alternativa: Configurar credenciales manualmente

Si prefieres guardar las credenciales:

```bash
git config --global credential.helper store
```

Luego cuando hagas push, ingresa:
- Username: ashepocket
- Password: [tu Personal Access Token]

Las credenciales se guardarán automáticamente.

## 🚀 Inicializar tu repositorio actual

Si quieres inicializar este proyecto:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/ashepocket/test.git
git push -u origin main
```

Cuando te pida credenciales, usa el Personal Access Token como contraseña.
