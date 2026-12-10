---
title: "DOM XSS using web messages and JSON.parse"
platform: "PortSwigger"
os: "Windows"
difficulty: "Medium"
ip: "10.10.10.XXX"
slug: "dom-xss-using-web-messages-and-jsonparse"
author: "Z4k7"
date: "2026-12-10"
year: "2026"
status: "pwned"
tags:
  - "XSS"
  - "DOM"
  - "BurpSuite_Academy"
  - "Web"
  - "JSON"
techniques:
  - "DOM XSS"
  - "postMessage"
  - "web messages"
  - "JSON.parse"
  - "javascript pseudo-protocol"
  - "iframe.src sink"
tools:
  - "Exploit Server PortSwigger"
  - "Browser DevTools"
flags_list:
  - label: "user"
    value: "hash_aqui"
  - label: "root"
    value: "hash_aqui"
summary: "Laboratorio de BurpSuite Academy: DOM XSS basado en mensajería web donde el listener de message parsea el dato recibido como JSON (JSON.parse(e.data)) y, según el campo type, asigna d.url al atributo src de un iframe sin validar su contenido. Cadena de ataque: source window.addEventListener('message') → deserialización con JSON.parse → switch sobre d.type === 'load-channel' → sink iframe.src = d.url → entrega vía Exploit Server con un mensaje JSON cuyo url es javascript:print().  ---"
steps:

  - id: "exploit_1"
    num: "01"
    title: "Objetivo"
    content:
      - kind: "note"
        text: |
          Este laboratorio utiliza mensajería web y analiza el mensaje como JSON. Para resolver el laboratorio, construya una página HTML en el servidor de explotación que explote esta vulnerabilidad y llame a la `print()` función.

  - id: "recon_1"
    num: "02"
    title: "Reconocimiento"
    content:
      - kind: "note"
        text: |
          Ingresamos al laboratorio para identificar el entorno y poder consultar alguna información relevante
      - kind: "image"
        src: "assets/images/DOM%20XSS%20using%20web%20messages%20and%20JSON.parse/file-20260406175144439.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Consultamos el código fuente de la web en centramos un apartado del código que utiliza `addEventListener`
      - kind: "code"
        lang: "JS"
        code: |
          <script>
              window.addEventListener('message', function(e) {
          	    var iframe = document.createElement('iframe'), ACMEplayer = {element: iframe}, d;
                      document.body.appendChild(iframe);
                          try {
                              d = JSON.parse(e.data);
                          } catch(e) {
                              return;
                          }
                          switch(d.type) {
                              case "page-load":
                                  ACMEplayer.element.scrollIntoView();
                                      break;
                              case "load-channel":
                                  ACMEplayer.element.src = d.url;
                                      break;
                              case "player-height-changed":
                                  ACMEplayer.element.style.width = d.width + "px";
                                  ACMEplayer.element.style.height = d.height + "px";
                                      break;
                                  }
                              }, false);
          </script>
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "Fíjate en la diferencia con los dos labs anteriores de la serie ([[DOM XSS using web messages]] e [[DOM XSS using web messages and a JavaScript URL]]): aquí el mensaje no es ni HTML crudo ni una URL en texto plano, es JSON estructurado. Eso añade una capa extra — primero hay que pasar el parseo (`JSON.parse` no debe lanzar excepción), y luego alcanzar la rama correcta del `switch` (`d.type === 'load-channel'`) antes de llegar al sink."

  - id: "enum"
    num: "03"
    title: "Enumeración"
    content:
      - kind: "note"
        text: |
          Ese fragmento de código implementa un listener de mensajes que crea y controla dinámicamente un iframe en la página. Vamos a desglosarlo:
      - kind: "code"
        lang: "JS"
        code: |
          window.addEventListener('message', function(e) {
              var iframe = document.createElement('iframe'), ACMEplayer = {element: iframe}, d;
              document.body.appendChild(iframe);
              try {
                  d = JSON.parse(e.data);
              } catch(e) {
                  return;
              }
              switch(d.type) {
                  case "page-load":
                      ACMEplayer.element.scrollIntoView();
                      break;
                  case "load-channel":
                      ACMEplayer.element.src = d.url;
                      break;
                  case "player-height-changed":
                      ACMEplayer.element.style.width = d.width + "px";
                      ACMEplayer.element.style.height = d.height + "px";
                      break;
              }
          }, false);

  - id: "step4_1"
    num: "04"
    title: "Desglose"
    content:
      - kind: "note"
        text: |
          Escuchador de mensajes (`message`): El navegador queda atento a mensajes enviados con `postMessage`.
          Creación dinámica de un iframe:
      - kind: "bullet"
        text: "Se genera un elemento <iframe> y se guarda en ACMEplayer.element."
      - kind: "bullet"
        text: "Se añade al document.body."
      - kind: "note"
        text: |
          Parseo del mensaje:
      - kind: "bullet"
        text: "Se intenta convertir e.data a objeto JSON."
      - kind: "bullet"
        text: "Si no es válido, se detiene la ejecución con return."
      - kind: "note"
        text: |
          Switch según `d.type`:
      - kind: "bullet"
        text: "'page-load': desplaza el iframe al área visible (scrollIntoView)."
      - kind: "bullet"
        text: "'load-channel': asigna la URL recibida (d.url) como src del iframe, cargando contenido externo."
      - kind: "bullet"
        text: "'player-height-changed': ajusta el tamaño del iframe según d.width y d.height."
      - kind: "callout"
        type: "warning"
        label: "Validación ausente en el sink"
        text: "No hay ninguna comprobación sobre `d.url` antes de asignarlo a `iframe.src`. A diferencia del lab de `location.href` (que al menos exigía `indexOf('http:')`), aquí cualquier valor de `url` llega directo al sink — incluyendo pseudo-protocolos."
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "El listener tampoco valida `e.origin`, así que cualquier página puede enviarle mensajes a este iframe sin restricción de dominio — es el mismo gap de origen que ya viste en los otros dos labs de la serie."

  - id: "exploit_1"
    num: "05"
    title: "Explotación"
    content:
      - kind: "note"
        text: |
          El contenido del mensaje debe ser un JSON. Por ejemplo:
      - kind: "code"
        lang: "JSON"
        code: |
          {
            "type": "load-channel",
            "url": "/"
          }
      - kind: "note"
        text: |
          Este mensaje activa el `case "load-channel"` y el iframe se renderiza como:
      - kind: "code"
        lang: "HTML"
        code: |
          <iframe src="/"></iframe>
      - kind: "note"
        text: |
          Si en lugar de `/` se envía:
      - kind: "code"
        lang: "JSON"
        code: |
          {
            "type": "load-channel",
            "url": "javascript:print()"
          }
      - kind: "note"
        text: |
          El iframe recibe como `src` la cadena `javascript:print()`, lo que provoca la ejecución inmediata de `print()` en el navegador. Esto demuestra cómo un atacante puede abusar de la falta de validación para ejecutar código arbitrario.
      - kind: "callout"
        type: "info"
        label: "Por qué no hace falta comentar nada aquí"
        text: "En el lab de `location.href`, el payload necesitaba un sufijo `// http:` para pasar la validación por subcadena. Aquí no hay validación alguna sobre `d.url`, así que `javascript:print()` funciona tal cual, sin relleno ni comentarios — la única barrera era llegar al `case` correcto del switch, no engañar un filtro."
      - kind: "note"
        text: |
          Ingresamos en este caso en el apartado de  `Go to Exploit Server` en dicho apartado nos permite simular un servidor  atacante .
      - kind: "code"
        lang: "HTML"
        code: |
          <iframe src=https://0ab1005a0469508b80eb12b600e9003c.web-security-academy.net// onload='this.contentWindow.postMessage("{\"type\":\"load-channel\",\"url\":\"javascript:print()\"}","*")'>
      - kind: "image"
        src: "assets/images/DOM%20XSS%20using%20web%20messages%20and%20JSON.parse/file-20260406182344179.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          una vez se cargue  el código arbitrario se guarda en el servidor y se envia a la victima en este caso para confirmar que la victima realizo dicho cambio validamos en el apartado de LOG para confirmar cambios en el servidor y la victima.
      - kind: "image"
        src: "assets/images/DOM%20XSS%20using%20web%20messages%20and%20JSON.parse/file-20260406182458314.jpg"
        caption: "Evidencia técnica"
      - kind: "note"
        text: |
          Se envía el formulario la victima
      - kind: "image"
        src: "assets/images/DOM%20XSS%20using%20web%20messages%20and%20JSON.parse/file-20260406182529910.jpg"
        caption: "Evidencia técnica"
      - kind: "image"
        src: "assets/images/DOM%20XSS%20using%20web%20messages%20and%20JSON.parse/file-20260406182537500.jpg"
        caption: "Evidencia técnica"
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "Alternativas de explotación con el mismo fin: - El mismo gap de validación aplica a cualquier campo del JSON que termine en un sink peligroso — aquí fue `url` → `iframe.src`, pero si `d.width`/`d.height` se interpolaran sin sanear en lugar de solo concatenarse a un string CSS, habría otra superficie distinta (CSS injection, no XSS). - Si la aplicación filtrara `javascript:` como string literal, probar `JaVaScRiPt:` (mayúsculas mixtas) o variantes de encoding del protocolo, igual que en el lab de `location.href`. - Si el `switch` tuviera más `case` con sinks distintos (por ejemplo uno que escriba a `innerHTML`), el mismo mensaje JSON podría probarse contra cada `case` cambiando solo `type`."

  - id: "exploit"
    num: "06"
    title: "Acceso Inicial"
    content:
      - kind: "note"
        text: |
          En este laboratorio, la explotación misma es el acceso inicial: no hay credenciales que capturar, el objetivo es demostrar ejecución de JavaScript arbitrario en el navegador de la víctima mediante `print()`.
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "En un engagement real, un mensaje JSON mal validado que controla el `src` de un iframe dinámico es equivalente a un open redirect o a una inyección de contenido externo, dependiendo del `case` alcanzado. Si el objetivo usa esta clase de 'mini-protocolo' de mensajes (varios `type` con comportamientos distintos), vale la pena enumerar TODOS los valores de `type` posibles, no solo el primero que funcione — cada uno puede tener un sink distinto."

  - id: "privesc"
    num: "07"
    title: "Escalada de Privilegios"
    content:
      - kind: "note"
        text: |
          No aplica — este laboratorio es de categoría DOM-based XSS y no contempla una fase de escalada de privilegios en sistema operativo.
      - kind: "callout"
        type: "tip"
        label: "Agente"
        text: "No confundas la ausencia de esta fase con que el lab 'no tenga impacto': en un escenario real, esta misma vulnerabilidad en una aplicación que maneja sesión o datos sensibles equivaldría a ejecución de código en el navegador de la víctima con todos sus privilegios de sesión."

lessons:
  - 'Una API de mensajería basada en JSON con un `switch` sobre un campo `type` multiplica la superficie de ataque: cada `case` puede tener su propio sink y su propia falta de validación, así que hay que enumerarlos todos, no solo el primero que parezca prometedor.'
  - '`JSON.parse` dentro de un bloque `try/catch` protege contra mensajes malformados, pero no valida en absoluto el contenido semántico del objeto resultante — pasar el parseo no significa que los datos sean seguros.'
  - 'Esta es la tercera variante de la serie de labs de `postMessage`: mismo source (`message` sin validar `e.origin`), pero el sink y el formato del dato cambian en cada lab (`innerHTML` con string plano, `location.href` con URL validada por subcadena, `iframe.src` con JSON sin validar). La causa raíz es siempre la misma: confiar en el origen del mensaje y en su contenido sin verificación.'
mitigation:
  - 'Validar siempre `event.origin` contra una lista exacta de dominios permitidos antes de procesar cualquier mensaje recibido, independientemente de si el dato llega como string plano o como JSON. Sobre el contenido ya parseado, tratar cada campo como entrada no confiable: para campos que terminen en un sink de navegación como `src` o `href`, parsear el valor con el constructor `URL()` y validar explícitamente su `protocol` contra una lista blanca, rechazando `javascript:`, `data:` y `vbscript:`. Considerar además validar la forma completa del mensaje contra un esquema esperado (tipos de `type` permitidos, campos obligatorios por tipo) en lugar de solo comprobar que el JSON sea sintácticamente válido.'
---
