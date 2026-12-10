---
title: "DOM-based cookie manipulation"
platform: "PortSwigger"
os: "Windows"
difficulty: "Insane"
ip: "10.10.10.XXX"
slug: "dom-based-cookie-manipulation"
author: "Z4k7"
date: "2026-12-10"
year: "2026"
status: "pwned"
tags:
  - "XSS"
  - "DOM"
  - "BurpSuite_Academy"
  - "Cookie"
techniques:
  - "DOM-based cookie manipulation"
  - "cookie poisoning"
  - "meta refresh delivery"
  - "stored DOM XSS"
tools:
  - "Exploit Server PortSwigger"
  - "Browser DevTools"
flags_list:
  - label: "user"
    value: "hash_aqui"
  - label: "root"
    value: "hash_aqui"
summary: "Laboratorio de BurpSuite Academy: manipulación de cookies basada en DOM. La aplicación guarda la URL completa del producto visitado en la cookie lastViewedProduct sin sanitizar su contenido. Al navegar a una URL de producto con un payload XSS embebido en la query string, ese payload queda almacenado literalmente en la cookie. Cadena de ataque: sink de escritura (lastViewedProduct = URL completa sin encoding) → entrega vía <meta http-equiv='refresh'> en el Exploit Server, que fuerza a la víctima a visitar la URL envenenada sin interacción → la cookie queda contaminada con el payload → source de lectura en otra página del sitio, que renderiza el valor de la cookie sin encoding y dispara print().  ---"
steps:

  - id: "exploit_1"
    num: "01"
    title: "Objetivo"
    content:
      - kind: "note"
        text: |
          Este laboratorio demuestra la manipulación de cookies del lado del cliente basada en DOM. Para resolver este laboratorio, inyecte una cookie que cause XSS en una página diferente y llame a la `print()`función. Deberá utilizar el servidor de explotación para dirigir a la víctima a las páginas correctas.

  - id: "recon_1"
    num: "02"
    title: "Reconocimiento"
    content:
      - kind: "note"
        text: |
          Ingresamos al laboratorio para identificar el entorno y poder consultar alguna información relevante
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407205829260.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Consultando el funcionamiento de la web podemos evidenciar que al momento de ingresar en uno de los detalles de la tienda se almacena información en un cookie llamada  `lastViewedProduct`
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407210025958.jpg"
        caption: "Evidencia técnica"
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "Aquí el source y el sink están en páginas distintas, y eso es lo que hace a este lab diferente de los anteriores: no hay un único listener que lea y escriba en el mismo lugar. El sink de escritura (la cookie `lastViewedProduct`) está en la página de producto; el source de lectura probablemente vive en otra página (home o listado) que muestra 'último producto visto'. Antes de explotar, identifica ambos puntos por separado."

  - id: "exploit_1"
    num: "03"
    title: "Explotación"
    content:
      - kind: "note"
        text: |
          Lo relevante  de la información que se guarda al momento de ingresar en uno de los artículos es que se guarda es la url completa en este caso podríamos tratar de aplicar o adicionar información en dicha cookie
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407210147916.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Ya validando que es posible almacenar información en la cookie podremos entrar a consultar si podemos salir del código en la web.
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407210916940.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          enviamos esto desde consola
      - kind: "code"
        lang: "JS"
        code: |
          location="https://0a70009203a5bc0880080336002b000f.web-security-academy.net/product?productId=1&`'><script>print()</script>"
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407211802090.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Validamos y contamos con el `alert()`
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407211856137.jpg"
        caption: "Evidencia técnica"
      - kind: "callout"
        type: "warning"
        label: "Por qué el payload funciona sin codificación"
        text: "La aplicación guarda el valor completo de `location` (incluyendo la query string) en `lastViewedProduct` sin ninguna sanitización. Cuando otra página lee esa cookie y la escribe en el HTML sin escapar comillas ni corchetes angulares, el payload `'><script>print()</script>` cierra cualquier atributo o etiqueta abierta y permite inyectar un `<script>` nuevo. Esto confirma que el sink de la página que lee la cookie es un contexto HTML sin encoding — el mismo tipo de sink que cubre [[XSS#XSS entre etiquetas HTML]]."
      - kind: "note"
        text: |
          Ingresamos en este caso en el apartado de  `Go to Exploit Server` en dicho apartado nos permite simular un servidor  atacante .
      - kind: "code"
        lang: "HTML"
        code: |
          <meta http-equiv="refresh" content="0;url=https://0a70009203a5bc0880080336002b000f.web-security-academy.net/product?productId=1&'><script>print()</script>">
      - kind: "note"
        text: |
          Meta refresh
      - kind: "bullet"
        text: "La etiqueta <meta http-equiv='refresh'> le dice al navegador: “recarga esta página después de X segundos y ve a la URL indicada”."
      - kind: "bullet"
        text: "En este caso, el tiempo es 0, así que la redirección es inmediata."
      - kind: "note"
        text: |
          URL maliciosa
      - kind: "bullet"
        text: "La URL apunta a una página de producto del laboratorio, pero con un payload inyectado (`'><script>print()</script>`"
      - kind: "bullet"
        text: "Al visitar esa URL, el valor se guarda en la cookie lastViewedProduct."
      - kind: "note"
        text: |
          Efecto en la cookie
      - kind: "bullet"
        text: "Igual que con el iframe, el navegador de la víctima guarda la URL maliciosa como el valor de la cookie."
      - kind: "bullet"
        text: "Luego, cuando la víctima vuelva a la página de inicio, esa cookie se interpreta y ejecuta el JavaScript."
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407214254158.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          una vez se cargue  el código arbitrario se guarda en el servidor y se envia a la victima en este caso para confirmar que la victima realizo dicho cambio validamos en el apartado de LOG para confirmar cambios en el servidor y la victima.
      - kind: "image"
        src: "assets/images/DOM-based%20cookie%20manipulation/file-20260407214239896.jpg"
        caption: "Evidencia técnica"
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "Alternativas de explotación con el mismo fin: - En vez de `<meta http-equiv='refresh'>`, un `<iframe>` con `onload` que haga `location.replace()` lograría el mismo efecto de forzar la navegación sin que la víctima haga click — la elección entre ambos suele depender de si el lab bloquea iframes mediante `X-Frame-Options` o CSP `frame-ancestors`. - Si la cookie tuviera un límite de longitud estricto, se podría necesitar acortar el payload (`print` sin paréntesis vacíos adicionales, o usar `prompt()`/`confirm()` si el lab los acepta como prueba de ejecución)."

  - id: "exploit"
    num: "04"
    title: "Acceso Inicial"
    content:
      - kind: "note"
        text: |
          En este laboratorio, la explotación misma es el objetivo: no hay credenciales que capturar, el resultado esperado es la ejecución de `print()` en el navegador de la víctima cuando visita la página que lee la cookie envenenada.
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "En un engagement real, este patrón (escribir en una cookie un valor no confiable, luego leerlo y renderizarlo en otra página sin encoding) es un caso de XSS almacenado del lado del cliente: persiste entre páginas distintas igual que un XSS almacenado tradicional persiste en la base de datos del servidor, solo que aquí el 'almacenamiento' es la cookie del propio navegador de la víctima. Esto lo hace relevante incluso en aplicaciones que no tienen ningún almacenamiento server-side vulnerable."

  - id: "privesc"
    num: "05"
    title: "Escalada de Privilegios"
    content:
      - kind: "note"
        text: |
          No aplica — este laboratorio es de categoría DOM-based XSS y no contempla una fase de escalada de privilegios en sistema operativo.

lessons:
  - 'Una cookie puede ser tanto un sink (donde la aplicación escribe datos sin sanitizar) como un source (donde otra parte de la aplicación los lee y los usa sin encoding) — y ambos roles pueden estar en páginas completamente distintas del mismo sitio.'
  - 'Guardar la URL completa de navegación (incluyendo la query string) en una cookie, sin validar ni codificar su contenido, convierte cualquier parámetro controlable por el atacante en un vector de persistencia entre páginas.'
  - '`<meta http-equiv="refresh">` es un mecanismo de entrega igual de efectivo que un iframe con `postMessage` cuando el objetivo es forzar una navegación sin interacción del usuario — no todo ataque DOM-based necesita un listener de eventos.'
mitigation:
  - 'Nunca almacenar en una cookie, local storage u otro mecanismo persistente datos derivados directamente de la URL sin validar o codificar su contenido primero. Cualquier dato leído desde una cookie y destinado a renderizarse en el DOM debe tratarse como entrada no confiable y pasar por un proceso de encoding de HTML antes de insertarse, igual que cualquier otro dato proveniente del usuario. Aplicar una Content Security Policy que restrinja la ejecución de scripts inline reduce el impacto aunque el encoding falle en algún punto.'
---
