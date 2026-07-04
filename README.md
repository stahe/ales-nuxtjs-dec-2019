# Introducción al marco NUXT.JS con ejemplos

📘 **Accede a la documentación del curso:** [https://stahe.github.io/ales-nuxtjs-dec-2019/](https://stahe.github.io/ales-nuxtjs-dec-2019/)

---

Este documento contiene ejemplos del uso del marco NUXT.JS.

Con el marco [Nuxt.js](https://fr.nuxtjs.org/) podemos implementar el siguiente funcionamiento:

- Por ejemplo, la primera página de la aplicación web es servida por un servidor [node.js]. Además, el resto de páginas de la aplicación también se encuentran en el mismo servidor. Estas se sirven cuando el usuario ingresa manualmente la URL en el navegador. Estas páginas contienen una aplicación [Vue.js] (más o menos).
- Una vez que la primera página se carga en el navegador, la aplicación se comporta como una aplicación clásica de [Vue.js].

En definitiva, la aplicación se comporta como una aplicación de [Vue.js], excepto en el caso de la primera página y cuando el usuario ingresa las URL manualmente. En esos casos, la página se busca en el servidor. 

Cuando un motor de búsqueda solicita las distintas páginas de la aplicación, recibe las páginas del servidor. Estas pueden estar optimizadas para SEO (Search Engine Optimization). En una aplicación clásica de [vue.js], el motor de búsqueda recibe una página que tiene poca relevancia para el SEO.

## Metodología

Los scripts del documento están comentados y se simula su ejecución. En ocasiones se incluyen explicaciones adicionales. El documento requiere una lectura activa: para comprender un script, es necesario leer tanto el código como los comentarios y los resultados de la ejecución.