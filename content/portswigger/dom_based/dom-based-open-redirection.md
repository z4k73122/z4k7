---
title: "DOM-based open redirection"
platform: "PortSwigger"
os: "Windows"
difficulty: "Hard"
ip: "10.10.10.XXX"
slug: "dom-based-open-redirection"
author: "Z4k7"
date: "2026-12-10"
year: "2026"
status: "pwned"
tags:
  - "DOM"
  - "Open"
  - "BurpSuite_Academy"
  - "Regex"
techniques:
  - "DOM-based open redirect"
  - "regex extraction"
  - "location.href sink"
tools:
  - "Exploit Server PortSwigger"
  - "Browser DevTools"
flags_list:
  - label: "user"
    value: "hash_aqui"
  - label: "root"
    value: "hash_aqui"
summary: "Laboratorio de BurpSuite Academy: open redirect basado en DOM en un enlace 'Back to Blog' dentro de los comentarios de un post. Un handler onclick usa una expresión regular (/url=(https?:\/\/.+)/) para extraer un parámetro url= de la URL actual y lo asigna directamente a location.href, sin validar que el destino pertenezca a un dominio confiable. Cadena de ataque: source location (parámetro url en la query string) → regex .exec() sin restricción de dominio → sink location.href → entrega de un enlace con url= apuntando al Exploit Server, que la víctima sigue al hacer click en 'Back to Blog'.  ---"
steps:

  - id: "exploit_1"
    num: "01"
    title: "Objetivo"
    content:
      - kind: "note"
        text: |
          Este laboratorio contiene una vulnerabilidad de redirección abierta basada en DOM. Para resolverlo, explote esta vulnerabilidad y redirija a la víctima al servidor de explotación.

  - id: "recon_1"
    num: "02"
    title: "Reconocimiento"
    content:
      - kind: "note"
        text: |
          Ingresamos al laboratorio para identificar el entorno y poder consultar alguna información relevante
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407184403496.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Validando el apartado de la web en el codigo fuente en la web home no registra ninguna información relevante
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407184540004.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Validando en el apartado de los foros podemos evidenciar el siguiente codigo que nos llama la atención  frente a la manipulación del DOM
      - kind: "code"
        lang: "HTML"
        code: |
          <a href="#" onclick="returnUrl = /url=(https?:\/\/.+)/.exec(location); location.href = returnUrl ? returnUrl[1] : &quot;/&quot;">Back to Blog</a>
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "Fíjate que el source aquí no es `e.data` de un `postMessage` (como en los labs de los días anteriores), sino la propia `location` del navegador — el ataque se entrega como un parámetro extra en la query string, no como un mensaje entre ventanas. Dos sources completamente distintos pueden llevar al mismo tipo de sink (`location.href`), así que no asumas que 'DOM-based' implica siempre `postMessage`."

  - id: "exploit_1"
    num: "03"
    title: "Explotación"
    content:
      - kind: "code"
        lang: "JS"
        code: |
          returnUrl = /url=(https?:\/\/.+)/.exec(location); location.href = returnUrl ? returnUrl[1] : &quot;/&quot;
      - kind: "note"
        text: |
          Regex + exec
      - kind: "bullet"
        text: "La expresión /url=(https?:\/\/.+)/ busca dentro de la URL actual (location) un parámetro que empiece con url= seguido de una dirección http:// o https://."
      - kind: "bullet"
        text: ".exec(location) devuelve un array si encuentra coincidencia:"
      - kind: "bullet"
        text: "[0] → la coincidencia completa, por ejemplo: 'url=https://otro.com/page'."
      - kind: "bullet"
        text: "[1] → el grupo capturado, es decir, solo 'https://otro.com/page'."
      - kind: "bullet"
        text: "Si no encuentra nada, devuelve null."
      - kind: "note"
        text: |
          Asignación
      - kind: "bullet"
        text: "returnUrl recibe ese array o null."
      - kind: "note"
        text: |
          Redirección
      - kind: "bullet"
        text: "location.href = returnUrl ? returnUrl[1] : '/';"
      - kind: "note"
        text: |
          Esto significa
      - kind: "bullet"
        text: "Si returnUrl existe (es decir, hubo coincidencia), redirige el navegador a la URL capturada (returnUrl[1])."
      - kind: "bullet"
        text: "Si no existe, redirige al root ('/', la página principal del sitio actual)."
      - kind: "callout"
        type: "warning"
        label: "Validación insuficiente del destino"
        text: "La regex solo exige que la cadena capturada empiece con `http://` o `https://` — no exige que el dominio coincida con el sitio actual ni con ninguna lista de dominios confiables. Cualquier URL externa con un esquema HTTP(S) válido pasa la condición, lo que convierte esto en un open redirect clásico, solo que ejecutado del lado del cliente en vez de en el servidor."
      - kind: "note"
        text: |
          Con lo anterior podemos validar si en la url principal adicionamos  url el script puede tomar esa url y redireccionar al usuario
          Realizamos el proceso adicionando el apartado de URL en el link real de la web  lo enlazaos con el link del servidor brindado por el laboratorio
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407192828947.jpg"
        caption: "Evidencia técnica"
      - kind: "code"
        lang: "R"
        code: |
          https://0ae100c3030d3fbe80cd0d16000e0058.web-security-academy.net/post?postId=8&url=https://exploit-0adc0074035b3fd5808c0c7f01b300c3.exploit-server.net/
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407192858773.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          se completa el laboratorio
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407192949771.jpg"
        caption: "Evidencia técnica"
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "Alternativas de explotación con el mismo fin: - Si el filtro exigiera que el dominio apareciera en alguna parte de la cadena (no solo el esquema), un payload como `url=https://target-lab.com.attacker.net/` o `url=https://target-lab.com@attacker.net/` podría colar un dominio malicioso disfrazado como subdominio o userinfo del dominio legítimo — vale la pena probarlo aunque este lab concreto no lo exija. - El mismo patrón de regex permisiva (exige esquema pero no dominio) es explotable igual en sinks como `window.open()`, `location.assign()` o `location.replace()`, no solo `location.href`."
      - kind: "note"
        text: |
          Enviando este link se puede visualizar lo siguiente
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407193119014.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Una vez el usuario le de click en el apartado de   `Back to Blog`
      - kind: "code"
        lang: "JS"
        code: |
          [Back to Blog](https://0ae100c3030d3fbe80cd0d16000e0058.web-security-academy.net/post?postId=8&url=https://exploit-0adc0074035b3fd5808c0c7f01b300c3.exploit-server.net/#)
      - kind: "note"
        text: |
          Se ejecuta la validación y tomaría el link #1 el cual redirecciona a la web atacante
      - kind: "image"
        src: "assets/images/DOM-based%20open%20redirection/file-20260407193443849.jpg"
        caption: "Evidencia técnica"

  - id: "exploit"
    num: "04"
    title: "Acceso Inicial"
    content:
      - kind: "note"
        text: |
          En este laboratorio, la explotación misma es el objetivo: no hay credenciales que capturar, el resultado esperado es que la víctima sea redirigida al Exploit Server tras hacer click en el enlace manipulado.
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "En un engagement real, un open redirect rara vez es crítico por sí solo, pero es un componente muy valioso de cadenas de ataque más largas: phishing con un enlace que parece legítimo (mismo dominio hasta el parámetro `url=`), bypass de validaciones de 'redirect seguro' en flujos OAuth, o como paso previo a un robo de token si el flujo de autenticación reenvía parámetros sensibles al destino redirigido."

  - id: "privesc"
    num: "05"
    title: "Escalada de Privilegios"
    content:
      - kind: "note"
        text: |
          No aplica — este laboratorio es de categoría DOM-based open redirect y no contempla una fase de escalada de privilegios en sistema operativo.

lessons:
  - 'Validar que una URL "empiece con http:// o https://" no es equivalente a validar que el dominio destino sea confiable — una regex puede confirmar el esquema sin decir nada sobre el host.'
  - 'El source de una vulnerabilidad DOM-based no siempre es un mensaje entre ventanas (`postMessage`); la propia `location` del navegador —incluyendo parámetros de query string que el atacante controla en el enlace que entrega— es un source igual de válido y mucho más simple de explotar, porque no requiere un iframe intermedio.'
  - 'Un open redirect del lado del cliente se entrega de la misma forma que uno del lado del servidor: basta con que la víctima siga un enlace con el parámetro malicioso ya incluido.'
mitigation:
  - 'Nunca validar un parámetro de redirección verificando solo que la cadena capturada tenga un esquema HTTP(S) válido. Usar una lista blanca explícita de rutas o dominios de destino permitidos, y comparar el resultado exacto contra esa lista antes de asignarlo a cualquier sink de navegación. Si la aplicación necesita soportar redirects relativos dentro del mismo sitio, preferir rutas relativas controladas por el servidor en vez de URLs absolutas controladas por el usuario. Donde sea posible, evitar por completo que un parámetro de URL determine el destino de una redirección automática sin interacción explícita del usuario.'
---
