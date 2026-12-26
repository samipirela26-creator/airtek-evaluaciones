# Instalación

Guía para levantar una instancia propia de GESTO. Se hace una sola vez.

## 1. Crear el proyecto de Firebase

1. Crea un proyecto en la [consola de Firebase](https://console.firebase.google.com).
2. En **Authentication → Sign-in method**, activa **Correo electrónico/contraseña**
   y, si quieres ofrecer ese acceso, **Google**.
3. En **Firestore Database**, crea la base de datos en modo **producción**.
4. En **Configuración del proyecto → Tus apps → Web**, registra la app.
5. Copia el objeto `firebaseConfig` en [`js/firebase.js`](../js/firebase.js) y
   cambia el identificador del proyecto en [`.firebaserc`](../.firebaserc).

La clave de `firebaseConfig` es pública por diseño: la protección de los datos
está en las reglas de Firestore, no en ocultarla.

## 2. Publicar reglas e índices

```bash
npm ci
```

```bash
npx firebase login
```

```bash
npx firebase deploy --only firestore
```

Esto publica [`firestore.rules`](../firestore.rules) y
[`firestore.indexes.json`](../firestore.indexes.json). Repítelo cada vez que
cambie alguno de los dos: publicar el sitio **no** los actualiza.

## 3. Crear el primer usuario

El primer `root` se crea a mano desde la consola:

1. En **Authentication → Users → Add user**, crea la cuenta y copia su **UID**.
2. En **Firestore**, crea la colección `usuarios` y un documento cuyo ID sea ese UID:

   ```text
   nombre: "Nombre y apellido"
   rol: "root"
   ```

El resto se da de alta desde la app: el root crea o invita a los coordinadores, y
cada coordinador crea o invita a sus supervisores.

Para sustituir a una persona conservando su historial, no crees una cuenta nueva:
sigue [reemplazar-usuario.md](reemplazar-usuario.md).

## 4. Publicar en GitHub Pages

En **Settings → Pages**, elige **Deploy from a branch**, la rama `master` y la
carpeta `/ (root)`. Después, agrega el dominio publicado en
**Authentication → Settings → Authorized domains** de Firebase para que funcione
el acceso con Google.
