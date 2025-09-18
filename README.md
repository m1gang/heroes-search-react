

# 🦸‍♂️ Heroes App

Aplicación web para explorar y buscar héroes de DC y Marvel. Incluye autenticación, rutas protegidas, filtrado y visualización de detalles de cada héroe.

![React](https://img.shields.io/badge/React-18.2.0-blue?logo=react)
![React-Router](https://img.shields.io/badge/React--Router-6.22.3-CA4245?logo=react-router)
![Animate.css](https://img.shields.io/badge/Animate.css-4.1.1-FF69B4?logo=css3)
![Query-String](https://img.shields.io/badge/query--string-9.0.0-4B8BBE?logo=javascript)

## ✨ Características

- 🔐 Autenticación simulada
- 🦸‍♂️ Listado de héroes por editorial (DC/Marvel)
- 🔎 Búsqueda de héroes por nombre
- 📄 Visualización de detalles de cada héroe
- 🎬 Animaciones con Animate.css
- 🚦 Rutas públicas y privadas
- 🖥️ Interfaz responsiva y moderna

## 🚀 Tecnologías Utilizadas

- **React 18.2.0**
- **React Router DOM 6.22.3**
- **Animate.css 4.1.1**
- **Query-string 9.0.0**
- **Bootstrap 5** (CDN)

## 📋 Prerrequisitos

- [Node.js](https://nodejs.org/) (v18 o superior)
- [npm](https://www.npmjs.com/) o [yarn](https://yarnpkg.com/)

## 🛠️ Instalación

1. **Clona el repositorio**
	```bash
	git clone https://github.com/tu-usuario/heroes-app.git
	cd heroes-app
	```
2. **Instala las dependencias**
	```bash
	npm install
	```
3. **Inicia la aplicación**
	```bash
	npm start
	```
	Accede a [http://localhost:3000](http://localhost:3000)

## 📁 Estructura del Proyecto

```
src/
├── auth/            # Contexto y reducer de autenticación
├── components/      # Componentes UI y pantallas
│   ├── dc/          # Pantalla DC
│   ├── heroes/      # Listado y detalles de héroes
│   ├── login/       # Pantalla de login
│   ├── marvel/      # Pantalla Marvel
│   ├── search/      # Pantalla de búsqueda
│   └── ui/          # Navbar
├── data/            # Datos de héroes
├── hooks/           # Custom hooks
├── routers/         # Rutas y navegación
├── selectors/       # Selectores para filtrar héroes
├── types/           # Tipos de acciones
└── index.js         # Entrada principal
```

## 🚦 Rutas Principales

- `/login` - Pantalla de autenticación
- `/marvel` - Listado de héroes Marvel
- `/dc` - Listado de héroes DC
- `/search` - Buscador de héroes
- `/hero/:heroeId` - Detalle de héroe

## 🧑‍💻 Uso

1. Inicia sesión con el botón "Login" (usuario simulado)
2. Navega entre Marvel y DC usando la barra de navegación
3. Busca héroes por nombre en la sección "Search"
4. Haz clic en "Más..." para ver detalles de cada héroe
5. Cierra sesión con el botón "Logout"

## 🛠️ Scripts Disponibles

- `npm start` - Ejecuta la app en modo desarrollo
- `npm test` - Ejecuta los tests
- `npm run build` - Compila la app para producción
- `npm run eject` - Expone la configuración de Create React App

## 🧪 Testing

La app incluye configuración para pruebas con React Testing Library:

```bash
npm test
```

## 🖼️ Créditos y Recursos

- Imágenes de héroes: [DC Comics](https://www.dccomics.com/) y [Marvel Comics](https://www.marvel.com/)
- Proyecto basado en el curso de React de Fernando Herrera

## 🤝 Contribución

1. Haz fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/NuevaFeature`)
3. Commit tus cambios (`git commit -m 'Agrega NuevaFeature'`)
4. Push a la rama (`git push origin feature/NuevaFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**MiGaNg**
- GitHub: [@MiGaNg](https://github.com/MiGaNg)

## 📞 Soporte

Si tienes alguna pregunta o problema:
1. Revisa la [documentación](https://github.com/tu-usuario/heroes-app#readme)
2. Busca en los [issues existentes](https://github.com/tu-usuario/heroes-app/issues)
3. Crea un [nuevo issue](https://github.com/tu-usuario/heroes-app/issues/new)

---

⭐ ¡Si te gusta este proyecto, no olvides darle una estrella!

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
