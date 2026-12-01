# 31 Días de Nosotros

## 1. Crear la base de datos gratis (Firebase) — 5 minutos
1. Entra a https://console.firebase.google.com e inicia sesión con tu cuenta de Google.
2. **Crear proyecto** → ponle un nombre (ej. `reto-31-dias`) → puedes desactivar Google Analytics.
3. Menú izquierdo: **Compilación → Realtime Database → Crear base de datos**. Elige la ubicación que prefieras y el modo **bloqueado**.
4. Pestaña **Reglas** → borra todo y pega esto → **Publicar**:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "reto31": {
      "$sala": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```
(Así nadie puede listar los datos; solo entra quien conozca el código secreto de ustedes.)

5. Pestaña **Datos**: copia la URL que aparece arriba, algo como  
   `https://reto-31-dias-default-rtdb.firebaseio.com`

## 2. Pegar la URL en la página
Abre `index.html` con un editor de texto (Bloc de notas sirve) y busca:

```js
const DB_URL = "";
```
Pega tu URL entre las comillas:
```js
const DB_URL = "https://reto-31-dias-default-rtdb.firebaseio.com";
```

## 3. Subir a GitHub
1. En https://github.com crea un repositorio nuevo (ej. `31-dias`), público.
2. **Add file → Upload files** → sube `index.html` → **Commit changes**.
3. **Settings → Pages** → *Branch: main* / carpeta *(root)* → **Save**.
4. En 1–2 minutos tendrás el enlace: `https://TU-USUARIO.github.io/31-dias/`

## 4. Usarla
1. Abran el enlace, escriban un **código secreto** que solo ustedes sepan (mínimo 6 caracteres) y pulsen **Entrar**.
2. Pulsen **Copiar enlace con el código** y envíenselo: al abrirlo en el otro celular ya entra directo.
3. Cada quien puede responder desde su teléfono; las respuestas se ven en ambos en unos segundos.

Nota: el repositorio es público, pero las respuestas no están en el repositorio sino en Firebase, y solo se acceden con el código secreto.
