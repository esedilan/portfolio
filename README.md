# Portfolio — Néstor Dilan Durán Martínez

Portfolio personal (diseño y desarrollo de software). Sitio estático de una sola página.

- Fuente: artefacto web "portfolio" de Muse, export fresco del 2026-12-08 20:52 CST
  (transformación total del master prompt + pulido mobile + candado del editor
  + "CEO de KYVA Agency"). index.html es byte-idéntico al export.
- index.html: 554492 bytes, MD5 96941cf2a965f42c44e6b9136f470652,
  SHA1 97cb189a41cb163a7339547cea8075258383f1a1.
- Despliegue: subir este directorio tal cual a Vercel (o importar el repo
  esedilan/portfolio en Vercel, proyecto "portfolio", equipo kyva, plan Hobby).
  No requiere build: `index.html` es autocontenido.
- Verificado en el export: 10 casos (DIA AI, KYVA Agency, Mexico Business
  Community incluidos), 17 menciones de "CEO", ES/EN, claro/oscuro,
  candado del Súper Admin presente, cero referencias a sandbox://.
- Aviso: los botones "Descargar C.V." apuntan a un PDF alojado en Muse que
  expira el 2026-12-10 17:10 UTC. Antes de esa fecha hay que volver a subir el
  PDF y actualizar el enlace en `index.html`.
- BLOQUEO CONOCIDO (2026-12-08): el conector de Vercel no puede subir este
  archivo directo (la CLI solo acepta --arguments-json por argv, límite
  128 KB por argumento; el base64 son ~739 KB) y el conector de GitHub no
  puede crear el repo esedilan/portfolio (403 "Resource not accessible by
  integration"). Desbloqueo: crear el repo en github.com (navegador, login
  guardado de Dilan) y luego push-files + create_git_project en Vercel.
