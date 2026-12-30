# Nebula

[English](README.md) | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | **Español**

Un almacén de contraseñas que funciona por completo en tu navegador. No hay cuenta ni servidor: las entradas se guardan en el `localStorage` de tu navegador, en tu propio dispositivo.

**Demo:** https://nebuula.vercel.app/

> **Las entradas no están cifradas.** Cualquiera que pueda abrir tu perfil del navegador puede leerlas. Úsalo como una pequeña herramienta local, no como sustituto de un gestor de contraseñas auditado.

## Funciones

- Guarda juntos el sitio, el usuario y la contraseña
- Genera contraseñas de 16 caracteres con los números aleatorios seguros del navegador
- Un medidor de fortaleza que va de débil a máxima mientras escribes
- Muestra, oculta y copia cada entrada
- Busca por sitio o usuario
- Edita entradas, y confirma antes de borrar una o vaciar el almacén
- Importa un CSV exportado desde Chrome, Brave o el Gestor de contraseñas de Google, o exporta el almacén en el mismo formato (`name,url,username,password,note`)

## Hecho con

React 18, Vite, Tailwind CSS 3, react-toastify y uuid.

## Ejecutarlo en local

```bash
npm install
npm run dev      # development server
npm run build    # production build
```

## Conviene saber

- El almacén se guarda en `localStorage` con la clave `nebula-v1`.
- Si borras los datos del navegador, se pierden todas las entradas. Exporta antes si quieres una copia.
- El CSV exportado contiene tus contraseñas en texto plano. Bórralo cuando termines.

## Contribuir y seguridad

Lee [CONTRIBUTING.md](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md) antes de abrir un pull request. Informa de los problemas de seguridad en privado, como se explica en [SECURITY.md](SECURITY.md).

## Licencia

Todos los derechos reservados. El código es público para que se pueda leer, pero no puedes copiarlo, modificarlo, redistribuirlo ni venderlo sin permiso por escrito. Consulta [LICENSE](LICENSE).
