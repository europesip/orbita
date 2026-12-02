<p align="center"><img src="web/marca/orbita-logo.svg" alt="ÓRBITA" width="430"></p>

# ÓRBITA · Fichaje, Vacaciones, Gastos y Aprobaciones para HCL DX

<p align="center"><a href="https://artifacthub.io/packages/helm/orbita/hcl-dx-orbita"><img src="https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/orbita" alt="Artifact Hub"></a></p>

[English](README.md) · **Español** · [Manual (PDF)](docs/manual/orbita-explicada.es.pdf) · [Presentación (PDF)](docs/presentation/orbita-presentacion.es.pdf) · [Preguntas frecuentes](docs/faq.es.md) · [Historial de versiones](CHANGELOG.es.md) · [Contacto](#contacto-y-servicios)

**ÓRBITA** es una suite de intranet para **HCL DX Compose** (CF239), de **EUROPESIP**. Su interfaz React se publica
como diez **Script Applications**; la lógica y los datos están en una API REST (**`orbita-api`**, Open Liberty) con
PostgreSQL, que incluye también un **servidor MCP** para que **HCL DX IQ** responda y actúe en nombre del usuario. Todo
se instala con **un chart de Helm**, `hcl-dx-orbita`. Qué hace cada aplicación:
[docs/ESPECIFICACION.md](docs/ESPECIFICACION.md).

<p align="center"><img src="docs/images/theme-home.es.jpg" alt="ÓRBITA en HCL DX Compose: la página Mi intranet con el theme de ejemplo" width="100%"></p>

> **Versión 4.0.0** (sitio propio para usuarios autenticados, tema basado en Simple con ajustes en WCM). Necesita **PostgreSQL** (ver [Requisitos](#requisitos)); en las siguientes versiones se podrán
> usar otras bases de datos. La interfaz está en **español e inglés**, en el idioma del perfil de DX de cada usuario.
> Tiene **asistente de IA propio** ([más abajo](#qué-preguntarle-a-la-ia-sobre-órbita)), y la integración con HCL DX IQ es opcional.

| Página (solo usuarios con sesión) | URL en los labs de HCL DX Compose |
|---|---|
| Mi intranet | https://dx-demo.apps.promox.europesip-lab.com/wps/myportal/Home/mi-intranet |
| Fichaje | .../wps/myportal/Home/fichaje |
| Vacaciones | .../wps/myportal/Home/vacaciones |
| Gastos y viajes | .../wps/myportal/Home/gastos |
| Aprobaciones | .../wps/myportal/Home/aprobaciones |
| Comunicación con RRHH | .../wps/myportal/Home/comunicacion |
| Encuestas | .../wps/myportal/Home/encuestas |
| Personas | .../wps/myportal/Home/personas |
| Mis documentos | .../wps/myportal/Home/documentos |
| Quiosco de fichaje | .../wps/myportal/Home/quiosco |

## Contenido

- [Usuarios de la demo](#usuarios-de-la-demo) · [Funciones](#funciones) · [Arquitectura](#arquitectura)
- [Preguntas a la IA](#qué-preguntarle-a-la-ia-sobre-órbita) · [Requisitos](#requisitos) · [Instalación con Helm](#instalación-con-helm) ([sandbox: mi propio DX Compose](#sandbox--monta-mi-propio-dx-compose)) · [Integración con HCL DX IQ](#integración-con-hcl-dx-iq-el-servidor-mcp)
- [Actualizar y desinstalar](#actualizar-y-desinstalar) · [Repositorio](#repositorio) · [Desarrollo](#desarrollo)
- [Historial de versiones](CHANGELOG.es.md) · [Preguntas frecuentes](#preguntas-frecuentes) · [Licencia](#licencia) · [Contacto y servicios](#contacto-y-servicios)
- **Manual ilustrado (PDF)**: [Español](docs/manual/orbita-explicada.es.pdf) · [English](docs/manual/orbita-explained.en.pdf)

## Usuarios de la demo

La historia de la demo (quién pide vacaciones, quién olvida fichar, quién aprueba, quién paga) se escribe por
**papeles**, y cada papel lo hace un **usuario de DX que ya existe**: no hay que dar de alta usuarios en el directorio.
El reparto es el valor `demo.people` del chart; por defecto, los usuarios del OpenLDAP de los
[labs](https://github.com/europesip/hcl-dx-compose-labs):

| Papel | Usuario (labs) | Rol en ÓRBITA | PIN del quiosco |
|---|---|---|---|
| `rrhh` | `patricia` | RRHH: ve a toda la plantilla, exporta, restaura la demo | 1000 |
| `ventas-responsable` | `andres` | Responsable de Ventas: aprueba a su equipo | 2001 |
| `ventas-1` | `macarena` | Comercial | 1111 |
| `ventas-2` | `eduardo` | Comercial | 2222 |
| `tecnologia-responsable` | `enrique` | Responsable de Tecnología | 3001 |
| `tecnologia-1` | `jordi` | Desarrollador | 3333 |
| `administracion` | `german` | Administración: paga las notas de gasto | 6001 |
| `tecnologia-2`, `tecnologia-3` | (ficticios) | Aparecen en los datos; nadie entra con ellos | 4444, 5555 |

Cada persona ve su PIN y su tarjeta QR en *Fichaje › Mi tarjeta de quiosco*. Para repetir la demo desde cero: RRHH ›
*Fichaje* › *Informes* › **Restaurar datos de demostración**. Los datos son relativos al día en que se cargan.

## Funciones

- **Asistente «✨ Pregúntale a ÓRBITA»** (cabecera de todas las aplicaciones o del theme de ejemplo): el asistente
  propio de ÓRBITA en un panel lateral, con la sesión del portal (o el chat de HCL DX IQ, ver
  [Tres formas de poner IA en ÓRBITA](#tres-formas-de-poner-ia-en-órbita)). Responde con las herramientas del MCP de ÓRBITA como el usuario que pregunta
  («¿cuántas vacaciones me quedan?», «pídeme del 9 al 11 de diciembre»…).
- **Portada**: las **noticias** de la empresa, que son **contenido de HCL DX WCM** (una biblioteca, secciones y cinco
  plantillas que crea el chart: noticia, noticia breve, evento, bienvenida y logro de equipo), los **comunicados** de
  RRHH por confirmar, los próximos **eventos y festivos**, las celebraciones y reconocimientos de Personas, la encuesta
  abierta y los accesos. Cualquiera **propone una noticia** con una plantilla (formulario generado a partir de la
  plantilla de WCM, subida de imagen y un editor de texto sencillo); **RRHH la revisa** en ÓRBITA (publicar, devolver
  con un comentario o rechazar) y la publica en WCM desde el navegador, con sus permisos de editor de WCM. Los
  editores también pueden escribir en Content Composer.
- **Mi intranet**: saludo con fichaje rápido, horas de las últimas seis semanas, saldo de vacaciones, gastos del año por
  categoría, solicitudes por aprobar, quién falta los próximos 14 días y últimos avisos.
- **Fichaje**, **vacaciones y ausencias**, **gastos y viajes** (tickets con OCR en el navegador, con Tesseract.js),
  **aprobaciones** con conversación, **avisos** (campana) y **quiosco de fichaje** (PIN o tarjeta QR).
- **Comunicación con RRHH**: comunicados de RRHH a toda la plantilla, a un departamento o a un rol (con control de
  lectura y de confirmación), **consultas privadas a RRHH** que solo ven el empleado y RRHH (con respuestas sugeridas
  mientras se escribe) y las **preguntas frecuentes**.
- **Encuestas**: encuestas de clima **anónimas** con **plantillas** (pulso mensual, clima anual, bienestar,
  teletrabajo, incorporación), **ocho tipos de pregunta** (escala de acuerdo, escala, eNPS, sí o no, opción única y
  múltiple, matriz y texto), **dimensiones** y secciones, borrador, **vista previa** y **apertura programada**. La
  plantilla responde paso a paso, con barra de progreso y borrador en el navegador. El **informe** muestra la
  participación, el **índice de favorabilidad**, cada dimensión con su **tendencia** frente a la encuesta anterior, un
  **mapa de calor** por departamento, el eNPS y los comentarios (con sus temas y un resumen opcional por IA), y se exporta
  a CSV o PDF. Los resultados solo se ven a partir de un mínimo de respuestas. El **plan de acción** cuenta a la
  plantilla qué se hace con ellos.
- **Personas**: el **directorio** de la plantilla con buscador (nombre, puesto, habilidad, idioma o sede) y la
  **disponibilidad de hoy** de cada persona (en la oficina, teletrabajando, en pausa, fuera y cuándo vuelve, sin decir
  nunca el motivo), su **ficha** (contacto, línea de responsables, equipo, perfil que edita cada persona, **foto**
  opcional), el
  **organigrama**, las **celebraciones** (cumpleaños visibles, aniversarios e incorporaciones) y los **reconocimientos**
  públicos entre compañeros. RRHH da de alta las fichas nuevas y cambia los datos de organización.
- **Mis documentos**: la documentación de cada persona. **Nóminas** con sus importes (la última, comparada con la
  anterior, y el año en un gráfico con el bruto, el IRPF, la Seguridad Social y el neto), **informes de cotización**,
  **certificados de retenciones**, **contratos** y **certificados**, con un visor de PDF y el **recibí** cuando se pide.
  RRHH y Administración publican de uno en uno o **en lote** (cada fichero se asigna por su nombre y los importes llegan
  en un CSV). Cada persona **envía a RRHH** sus justificantes, titulaciones o datos bancarios, y RRHH los revisa o los
  devuelve con un motivo. **Su responsable no ve nada de esto.**

<p align="center"><img src="docs/images/time-off.es.jpg" alt="Vacaciones y ausencias: saldo, solicitudes y calendario del año" width="760"></p>

## Arquitectura

```
 Navegador ── https://<host de DX> ──┬── /wps/...         HCL DX: páginas con las 7 Script Applications (WCM)
                                     └── /orbita-api/v1   Ingress ──► orbita-api (Open Liberty, :9080)
                                                                        │  ¿quién es? ── cookie LtpaToken2 ──► API de perfil de DX
                                                                        └─ PostgreSQL: base "orbita" (Flyway)
 Integrator de DX IQ ── cookies de DX del usuario ──► orbita-api :9081 /mcp (solo dentro del clúster)
```

- **Quién es el usuario lo dice DX.** La API reenvía la cookie de sesión del usuario (`LtpaToken2`) a la API de perfil
  de DX. Sin claves LTPA compartidas, sin configuración de LDAP y sin credenciales de administrador de DX en la API.
- **Base de datos**: su propia base y su usuario, que crea el chart; las tablas las crean y actualizan **migraciones
  Flyway**. Nunca se borran datos al actualizar.
- **Servidor MCP**: `POST /mcp` y `GET /probe/ready` en el puerto 9081 del mismo pod, solo para el Integrator de IQ
  (NetworkPolicy). Las herramientas actúan como el usuario del chat de IQ, identificado por su sesión de DX.

## Qué preguntarle a la IA sobre ÓRBITA

El botón «✨ Pregúntale a ÓRBITA» de cada aplicación abre el **asistente propio de ÓRBITA**, que responde y actúa
**como el usuario que pregunta**, con **43 herramientas** ([eliges cuáles](#elegir-qué-herramientas-mcp-se-publican)): su día, el fichaje (también
fichar), las vacaciones (saldo, solicitudes, calendario del equipo), los gastos y viajes (notas, añadir gastos,
enviarlas), las aprobaciones (aprobar, rechazar, comentar), la comunicación con RRHH (comunicados, consultas), las encuestas (pendientes, informes, plan de acción),
el directorio de personas (buscar, organigrama, reconocimientos), sus documentos y nóminas y los avisos. Algunos ejemplos:

<p align="center"><img src="docs/images/assistant.es.jpg" alt="El asistente de ÓRBITA abierto junto a la página de Fichaje, con preguntas sugeridas" width="760"></p>

| Área | Pregunta, por ejemplo |
|---|---|
| Mi día | «¿Qué tengo hoy?» · «¿Tengo algo pendiente de aprobar?» |
| Fichaje | «Ficha mi entrada en teletrabajo» · «¿Qué días de este mes no cerré el fichaje?» · «El martes olvidé fichar la salida a las 18:05: pide la corrección» |
| Vacaciones | «¿Cuántos días de vacaciones me quedan?» · «Pídeme vacaciones del 9 al 11 de diciembre» · «¿Quién del equipo falta en diciembre?» |
| Gastos | «¿Cuánto me deben?» · «Crea una nota "Visita a Sevilla" y añade una comida de ayer de 42,80 €» · «Envíasela a mi responsable» |
| Aprobaciones | «¿Qué tengo que aprobar?» · «Aprueba las vacaciones de macarena» · «Rechaza el viaje a Barcelona: presupuesto más ajustado» |
| Comunicación con RRHH | «¿Tengo algo pendiente de RRHH?» · «¿Cómo cambio la cuenta bancaria de la nómina?» · «Pide a RRHH un certificado de empresa para el banco» · RRHH: «Resúmeme los comentarios del pulso de octubre» |
| Encuestas | «¿Tengo alguna encuesta pendiente?» · *RRHH:* «¿Qué dimensiones han empeorado en el clima de este año?» · «¿Qué se está haciendo con la encuesta de clima?» |
| Personas | «¿Quién sabe de Kubernetes?» · «¿Cuál es la extensión de Marta?» · «¿Quién de Ventas está hoy en la oficina?» · «¿Quién cumple años esta semana?» · «Dale las gracias a Javier por cubrirme la visita» |
| Mis documentos | «¿Cuánto cobré en octubre?» · «¿Cuánto IRPF llevo este año?» · «¿Tengo algún documento por firmar?» · «¿Ha revisado RRHH mi justificante?» |

**Pregunta en español o en inglés**: el asistente responde en el idioma de la pregunta. **Más de 60 preguntas de
ejemplo, por áreas: [docs/preguntas-ia.md](docs/preguntas-ia.md)** (en inglés: [docs/ai-questions.md](docs/ai-questions.md)). Lo que cambia datos
pide antes tu confirmación; pagar, restaurar la demo, borrar y exportar se quedan en la aplicación.

### Tres formas de poner IA en ÓRBITA

1. **El asistente propio de ÓRBITA (por defecto, el recomendado para la plantilla).** `orbita-api` habla con el modelo
   a través de **LiteLLM** con **solo las herramientas de ÓRBITA**, como el usuario de la sesión de DX. Su prompt es
   pequeño: sin las herramientas de HCL DX ni el prompt de sistema de IQ, así que **cada pregunta gasta muchos menos
   tokens**. El modelo es un alias de LiteLLM, por defecto el mismo que usa HCL DX IQ (`iq-general-purpose`), así que
   funciona con cualquier LiteLLM preparado para IQ. Registra otro alias para dar a ÓRBITA un modelo distinto (más
   barato, privado, propio…). No necesita HCL DX IQ.

   ```yaml
   assistant:
     backend: orbita            # orbita (asistente propio, por defecto) | iq (chat de HCL DX IQ) | none (sin botón)
     litellm:
       url: http://litellm.dx-shared.svc.cluster.local:4000   # LiteLLM o cualquier API compatible con OpenAI
       apiKeySecret: {name: litellm-env, key: PROXY_MASTER_KEY}
     model: iq-general-purpose  # alias de LiteLLM: por defecto el mismo que HCL DX IQ; registra otro solo para ÓRBITA
   ```

2. **El chat de HCL DX IQ (`assistant.backend: iq`).** IQ está pensado para los **profesionales de DX** que gestionan el
   portal. Su chat (el botón ✨ de DX) usa el modelo configurado en IQ y **todos los servidores MCP del Integrator** a la
   vez: las 55 herramientas de HCL DX (WCM, DAM, páginas) más las de ÓRBITA. Así una pregunta puede mezclar contenido del
   portal y datos de ÓRBITA, a cambio de un prompt mucho mayor. Necesita el parche de la lista de MCP que se explica
   abajo. Con `backend: iq`, el botón de las aplicaciones de ÓRBITA abre el chat de IQ.

3. **Con un chat de IA propio, aparte de IQ.** El servidor MCP de ÓRBITA es **MCP estándar** (Streamable HTTP,
   JSON-RPC) y la API REST está descrita en `api/rutas.json`, así que cualquier cliente MCP o un chatbot propio puede
   usarlos: un servicio de chat vuestro con cualquier LLM (directo o a través del mismo LiteLLM), Microsoft Copilot
   Studio, Claude, un bot de Teams o de WhatsApp… La única condición es la **identidad**: ÓRBITA actúa como el usuario
   de la sesión de DX que recibe. Un chat dentro de las páginas de DX (por ejemplo, el panel de ÓRBITA apuntando a
   vuestro propio back end) puede reenviar esa sesión; un chat fuera de DX necesita un intercambio de identidad (OAuth /
   token), que EUROPESIP puede construir dentro de los servicios de abajo.

## Requisitos

> Las instrucciones y guías de ÓRBITA están orientadas a **HCL DX Compose**, la edición cloud native, que es la que
> aconsejamos. Si lo que deseas es instalarla en HCL DX tradicional (WebSphere), [contacta con nosotros](#contacto-y-servicios)
> y te ayudaremos. Por qué: [HCL DX tradicional y DX Compose](docs/faq.es.md#hcl-dx-tradicional-y-dx-compose).

| | |
|---|---|
| **HCL DX Compose** | CF239 en Kubernetes, con un Ingress (ingress-nginx) para su nombre de host. Un usuario **administrador** de DX para DXClient (sube las Script Applications y crea las páginas con XMLAccess) |
| **PostgreSQL** | **Obligatorio en la versión 2.x** (probado con PostgreSQL 18 / CloudNativePG), accesible desde el clúster, y un Secret con un **superusuario** (claves `username` y `password`) para que el chart cree su base de datos y su usuario. Si no lo tienes, los labs lo instalan en unos 3 minutos: [Dependencias externas](https://github.com/europesip/hcl-dx-compose-labs/blob/main/external-deps/GUIDE.es.md) (`external-deps/02-postgres.sh`). **En las siguientes versiones se podrán usar otras bases de datos** |
| **…o el PostgreSQL de HCL DX** | En lugar de tu PostgreSQL, ÓRBITA puede usar el que HCL DX instala para el DAM (su *persistencia*, `persistence-node`): ver [Base de datos: tu PostgreSQL o la persistencia de DX](#base-de-datos-tu-postgresql-o-la-persistencia-de-dx) |
| **Usuarios** | Los usuarios de DX de `demo.people` (en los labs, los del OpenLDAP del Lab 2A) |
| **HCL DX IQ** (opcional) | Para el asistente: IQ instalado (Lab 3 de los labs) |
| **Imágenes y chart** | Públicos, en `ghcr.io/europesip`: no hace falta iniciar sesión en el registro |
| **Herramientas** | `kubectl` y Helm 3.8 o superior (charts OCI) |

## Instalación con Helm

### Sobre tu HCL DX Compose

Se recomienda instalar ÓRBITA en un namespace diferente al de Digital Experience, a fin de separar ambos entornos,
pero es perfectamente posible instalarlo en el mismo namespace. Simplemente adapta las variables de abajo a tu
entorno:

```bash
# Ejemplo A (recomendado): ÓRBITA en su propio namespace, separado de DX
NS_ORBITA=dx-shared                                  # namespace de ÓRBITA (en los labs, junto a PostgreSQL)
NS_DX=dx-demo                                        # namespace de HCL DX Compose (y de HCL DX IQ)

# Ejemplo B: ÓRBITA en el mismo namespace que DX
NS_ORBITA=dx-demo
NS_DX=dx-demo

# En los dos casos
DX_HOST=dx-demo.apps.promox.europesip-lab.com        # nombre de host público de DX
PG_HOST=dx-pg-rw.dx-shared.svc.cluster.local         # PostgreSQL (requisito)
```

**1. Secrets** (una vez):

```bash
# Administrador de DX para DXClient (Script Applications y páginas)
kubectl -n $NS_ORBITA create secret generic orbita-dx --from-literal=username=wpsadmin --from-literal=password='<contraseña>'
# CA del certificado de DX (autofirmado o de una CA privada). En los labs: el propio certificado
kubectl -n $NS_DX get secret dx-tls-cert -o jsonpath='{.data.tls\.crt}' | base64 -d > dx-ca.crt
kubectl -n $NS_ORBITA create secret generic orbita-dx-ca --from-file=ca.crt=dx-ca.crt
```

**2. Valores** (`orbita-values.yaml`; cada valor está explicado en [values.yaml](chart/hcl-dx-orbita/values.yaml)):

```bash
cat > orbita-values.yaml <<VALUES
dx:
  host: $DX_HOST
  caSecret: orbita-dx-ca
database:
  host: $PG_HOST
  create:
    superuserSecret: dx-pg-superuser    # crea la base y el usuario "orbita" (un Secret en $NS_ORBITA)
mcp:
  networkPolicy:
    integratorNamespace: $NS_DX         # namespace de HCL DX IQ
scriptapps:                             # subchart hcl-dx-scriptapp: se repiten los datos de DX
  dx:
    host: $DX_HOST
    credentialsSecret: orbita-dx
    caSecret: orbita-dx-ca
  dxclient:
    acceptLicense: true                 # aceptas la licencia de HCL DXClient
# demo.people: quién hace cada papel (por defecto, los usuarios de los labs)
VALUES
```

**3. Instalar**:

```bash
helm upgrade --install orbita oci://ghcr.io/europesip/charts/hcl-dx-orbita --version 4.0.1 \
  -n $NS_ORBITA -f orbita-values.yaml --timeout 30m
```

Qué ocurre, por orden:

1. Un **Job** crea el usuario y la base de datos en PostgreSQL (idempotente). La contraseña de ÓRBITA la genera el
   chart y se conserva entre actualizaciones (Secret `orbita-db`).
2. Arranca **`orbita-api`**: Flyway crea las tablas y se cargan los datos de la demo. Además, el Service, el Ingress en
   `/orbita-api` del host de DX y la NetworkPolicy del MCP.
3. El **Job de scriptapps** sube las once Script Applications a WCM con HCL DXClient y después despliega el tema de
   ÓRBITA (una copia de Simple hecha a partir de tu DX), sus bibliotecas WCM (`ThemeDS`, `orbita`) y las imágenes, y
   crea el sitio propio de ÓRBITA `/wps/myportal/orbita/` con una página por aplicación y una página **Setting** oculta
   (solo administradores). Repetir `helm upgrade` no cambia nada de lo que ya existe y nunca pisa lo que hayas cambiado
   en Setting.

**4. Comprobar**: `kubectl -n $NS_ORBITA logs job/orbita-scriptapps-push -c dxclient | tail -3`, y
`https://<host de DX>/orbita-api/v1/salud` debe contestar `ok`. Después, entra en DX con un usuario de la demo y abre
`https://<host de DX>/wps/myportal/orbita/`. Como administrador de DX, abre la página **Setting** del sitio para
cambiar logos, colores y pie. Un paso a mano que DX no permite por API: en la interfaz de autoría de WCM, marca
«Mostrar recurso de activo digital» en los cuatro campos de imagen de la plantilla de área *Setting Site Area - ST*
(solo si DX tiene DAM).


**En los labs de HCL DX Compose**, lo mismo con un script (lee el `env.sh` de los labs y crea los secrets):

```bash
DXCLIENT_ACCEPT_LICENSE=yes scripts/instalar-en-labs.sh
scripts/verificar.sh
```

### Desde Artifact Hub

El mismo chart está en **[Artifact Hub](https://artifacthub.io/packages/helm/orbita/hcl-dx-orbita)**, el catálogo de
paquetes de Kubernetes de la CNCF. Instalar desde allí te da el mismo comando `helm` de arriba y, además:

- **Publicador verificado** (EUROPESIP): el paquete sale de nuestro repositorio.
- **Informe de seguridad** de las imágenes (`orbita-api`, `orbita-scriptapps`), que Artifact Hub actualiza.
- La **referencia de valores**, las capturas y los cambios de cada versión, antes de instalar.
- **Aviso de versiones nuevas**: pulsa *Subscribe* (la campana) y Artifact Hub te avisa por correo.

Abre la página, pulsa *Install* y usa el comando con tu `orbita-values.yaml` (paso 2 de arriba).

### Valores habituales y recomendados

Los valores que normalmente se ponen (todos, con comentarios: [values.yaml](chart/hcl-dx-orbita/values.yaml)):

| Valor | Recomendado | Qué hace |
|---|---|---|
| `dx.host` | **obligatorio** | Nombre público de DX (lo usan el Ingress `/orbita-api` y los enlaces de las apps) |
| `scriptapps.dx.host` | **obligatorio**, igual que `dx.host` | Host de DX para el subchart que sube las Script Applications |
| `scriptapps.dx.credentialsSecret` | **obligatorio** | Secret (claves `username`, `password`) de un **administrador** de DX: sube las apps, despliega el tema y el contenido WCM y crea el sitio |
| `scriptapps.dxclient.acceptLicense` | **obligatorio** `true` | Aceptas la licencia de HCL DXClient |
| `dx.caSecret` / `scriptapps.dx.caSecret` | si DX usa una CA autofirmada o privada | Secret con `ca.crt` para confiar en el certificado de DX |
| `database.type` | `external` (tu PostgreSQL) o `dxPersistence` (el PostgreSQL de DX) | Dónde guarda ÓRBITA sus datos; ver más abajo |
| `database.host` + `database.create.superuserSecret` | con `external` | Tu PostgreSQL y un Secret de superusuario para que el chart cree la base y el usuario `orbita` |
| `database.dxPersistence.release` / `.namespace` | con `dxPersistence` | Release y namespace de `hcl-dx-deployment` |
| `pages.mode` | `site` (por defecto) | `site`: sitio propio `/wps/myportal/orbita/` con una página Setting oculta; `home`: páginas bajo Home (como en el 3.x) |
| `pages.site.friendly` / `.title` | por defecto `orbita` / «ÓRBITA» | URL y título del sitio |
| `pages.site.anonymous` | `false` (por defecto) | `false`: solo los usuarios que han iniciado sesión ven el sitio y los anónimos van al login; `true`: los anónimos también lo ven (las apps siguen necesitando usuario). Setting es siempre solo para administradores |
| `theme.enabled` | `true` | Tema de ÓRBITA (copia de Simple hecha a partir de tu DX) y su contenido WCM; `false`: usas tu propio tema |
| `theme.hclLogo` / `theme.assistantButton` | `true` | «Powered by HCL Software» y el botón del asistente en la cabecera |
| `assistant.backend` + `assistant.litellm.url` | `orbita` (por defecto) con la URL de tu LiteLLM, o `none` | `orbita`: asistente propio de ÓRBITA (necesita un LiteLLM), `iq` (chat de HCL DX IQ) o `none` (sin botón) |
| `mcp.enabled` + `mcp.networkPolicy.integratorNamespace` | `true` con HCL DX IQ | Servidor MCP para el Integrator de IQ, accesible solo desde su namespace |
| `demo.people` | tus usuarios de DX | Quién hace cada papel de la demo (RR. HH., aprobadores, empleados) |
| `ingress.className` / `ingress.tlsSecret` | tu clase de Ingress / Secret TLS | Ingress de `/orbita-api` en el host de DX |

### Base de datos: tu PostgreSQL o la persistencia de DX

`database.type` elige dónde guarda ÓRBITA sus datos, como el bloque `configuration.database` del chart de HCL DX IQ:

| `database.type` | PostgreSQL | Qué usa el chart |
|---|---|---|
| `external` (por defecto) | el tuyo (en los labs: CloudNativePG `dx-pg`, PostgreSQL 18, TLS) | `database.host`, `port`, `sslMode`, `create.superuserSecret` |
| `dxPersistence` | el que HCL DX instala para el DAM (`persistence-node`) | host `<release>-persistence-headless-svc`, puerto 5432, sin TLS, superusuario `<release>-persistence-user` |

```yaml
database:
  type: dxPersistence
  dxPersistence:
    release: dx-deployment          # release de hcl-dx-deployment
    namespace: dx-demo              # su namespace (vacío: el de ÓRBITA)
    superuserSecret: dx-persistence-superuser   # solo si ÓRBITA está en otro namespace (ver abajo)
```

- **No hay que instalar nada más** y viene con DX. Pero: **PostgreSQL 16**, **sin TLS**, la gestiona DX (su versión
  e imagen cambian con cada actualización de DX) y está pensada para **una réplica** de `persistence-node`.
- ÓRBITA se conecta **directamente al nodo de base de datos** (servicio headless): el pool de conexiones de DX
  (pgpool) solo acepta los usuarios de DX.
- El Secret del superusuario de DX solo está en el namespace de DX. **Recomendado: instalar ÓRBITA en el namespace de DX**
  (no hay nada que copiar). Con ÓRBITA en otro namespace, copia el Secret, y vuelve a copiarlo si DX cambia esa contraseña:

  ```bash
  kubectl -n $NS_DX get secret dx-deployment-persistence-user -o json | python3 -c 'import json,sys
  s=json.load(sys.stdin); print(json.dumps({"apiVersion":"v1","kind":"Secret","metadata":{"name":"dx-persistence-superuser"},"data":s["data"]}))' \
    | kubectl -n $NS_ORBITA apply -f -
  ```

### Sandbox · Monta mi propio DX Compose

¿Aún no tienes un clúster Kubernetes con HCL DX Compose en el que probar ÓRBITA? El **[Instalador de HCL DX Compose](https://github.com/europesip/hcl-dx-compose-installer)**,
también de EUROPESIP, te lo monta en un entorno sandbox: en tu PC (WSL2 o Linux), en un clúster Kubernetes existente o
en la nube (AWS). Elige **Todo** (o **Personalizado** con ÓRBITA) e instala DX Compose y ÓRBITA juntos.

```bash
docker run --rm -p 8080:8080 ghcr.io/europesip/hcl-dx-compose-installer:2.0.0   # después abre http://localhost:8080
```

> Es un asistente **experimental**, todavía en desarrollo. La vía recomendada es el `helm upgrade --install` de arriba,
> sobre un HCL DX Compose que ya tengas; para una PoC, un entorno de desarrollo o pruebas, el asistente es perfectamente
> válido.

### Opciones: páginas y qué muestran las aplicaciones

**Páginas (opcional).** Desde la 4.0.0 el chart monta por defecto el **sitio propio** de ÓRBITA
`/wps/myportal/orbita/` (`pages.mode: site`): una página por aplicación y una página **Setting** oculta (solo
administradores) donde se cambian logos, colores y pie. `pages.mode: home` mantiene la disposición del 3.x (una página
por aplicación bajo *Home*). **Si actualizas desde el 3.x: pon `pages.mode: home` para mantener tus páginas bajo Home.**
Para colocar tú las once Script Applications, instala con `pages.create: false`: las apps se suben igualmente a WCM
(*Script Application Library › Script Applications*, títulos «ÓRBITA · …»); después ajusta `pages.base` y mantén los
nombres amigables `portada`, `mi-intranet`, `fichaje`, `vacaciones`, `gastos`, `aprobaciones`, `comunicacion`,
`encuestas`, `personas`, `documentos`, `quiosco` para que las apps se
enlacen entre sí. Detalle: [Sitio y tema](docs/site.es.md).

**Idioma.** Cada usuario ve ÓRBITA en el idioma de su perfil de DX (`preferredLanguage`). Si no lo tiene, ÓRBITA usa el
idioma con el que DX pinta la página y, después, el del navegador. Para cualquier idioma que no sea español ni inglés,
usa inglés. Mensajes, fechas, importes y avisos lo siguen. Los datos de la demo siguen en español.

**Ajustes de cada aplicación en su página.** Quien edita la página en DX (**modo edición**, con el rol Editor o
superior sobre la aplicación) ve «⚙ Ajustes de esta aplicación». Ahí elige, solo para esa instancia, las partes de la
cabecera, el pie y el idioma (*Automático*, Español, English). Se guardan como preferencias de la Script Application en
DX, se mantienen al actualizar el chart, y lo que no se cambie sigue los valores `ui.*` de abajo.

**Tema y ajustes en WCM.** Por defecto el chart despliega también el tema de ÓRBITA y su contenido WCM (a partir del
trabajo de Macarena, EUROPESIP):

- Una copia del tema **Simple** de HCL DX, hecha al instalar desde **tu propio DX** (solo WebDAV); su `theme.html` se
  genera a partir del `theme.html` de Simple de tu portal más las piezas de ÓRBITA, así que **ningún fichero de HCL
  forma parte de ÓRBITA**. Cabecera (con **«Powered by HCL Software»** y el **botón del asistente de ÓRBITA**), logo,
  menú y pie salen de **WCM** (bibliotecas `ThemeDS` y `orbita`).
- La cabecera muestra también la **foto del usuario conectado** (de Personas, o sus iniciales), enlazada con su ficha;
  si tiene foto, también sustituye el icono genérico del menú de perfil de la barra de herramientas de DX
  (`theme.userPhoto`).
- **Página Setting**: logos, colores, pie y copyright se cambian en DX; el chart mantiene lo que cambies.
- Imágenes en una **colección del DAM** (`orbita`), o componentes de imagen WCM si DX no tiene DAM. Se asigna solo a las
  páginas de ÓRBITA. Un tema del 3.x (copia de Portal 8.5) se migra al actualizar.

```yaml
theme:
  enabled: true          # false: sin tema ni contenido WCM
  hclLogo: true          # «Powered by HCL Software»
  assistantButton: true  # botón del asistente en la cabecera (solo en páginas con una aplicación de ÓRBITA)
  userPhoto: true        # foto del usuario conectado en la cabecera, enlazada con su ficha en Personas
```

**Noticias de la portada (WCM).** El Job de las Script Applications prepara también las noticias en WCM
(`news.enabled`, idempotente: lo que ya existe se conserva): la biblioteca `news.library`, que lee todo el mundo; los
grupos o usuarios de LDAP de `news.editors` reciben Editor y son quienes publican (deberían ser las personas con el
rol RRHH de ÓRBITA, que revisan las propuestas); cuatro secciones; cinco plantillas de autor con sus plantillas de
presentación, sin flujo de trabajo de WCM (la revisión se hace en ÓRBITA: la API REST de WCM de CF238 no deja a los
usuarios mover contenido por un flujo); y seis noticias de demostración con imágenes en una colección del DAM cuando la
biblioteca está vacía.

```yaml
news:
  enabled: true
  editors: ["cn=comunicacion,ou=groups,dc=example,dc=com"]   # quienes publican (Editor en WCM)
  demo: true
```

**Cabecera y pie.** Las aplicaciones van dentro de páginas de DX, así que tu tema puede mostrar ya parte de su
cabecera, como el nombre del usuario. Oculta en las aplicaciones lo que ya muestre el tema:

```yaml
ui:
  header:
    title: true          # logo de ÓRBITA, título y subtítulo de la app
    homeLink: auto       # enlace «Mi intranet» (auto: oculto con el theme de ejemplo, que lo tiene en su menú)
    assistant: auto      # botón del asistente de IA (auto: oculto si el theme de ejemplo lo muestra en la cabecera)
    notifications: true  # campana de avisos
    user: auto           # nombre, rol y avatar del usuario (auto: oculto con el theme de ejemplo, que ya lo muestra)
  footer: true
```

## Integración con HCL DX IQ (el servidor MCP)

Para que el asistente de IQ use ÓRBITA, el Integrator de IQ tiene que conocer el servidor MCP de ÓRBITA: hay que
añadir su URL base, `http://orbita-api.dx-shared.svc.cluster.local:9081` (`<release>-api.<namespace>`), a su **lista
de servidores MCP**. IQ añade `/mcp` y `/probe/ready` por su cuenta.

**Por qué hace falta un parche (bug de HCL DX IQ, caso CS1479102).** HCL documenta la variable `MCP_SERVER_LIST`
(`environment.pod.integrator` en el chart `hcl-dx-iq`) para esa lista, pero no tiene efecto: el chart genera además el
ConfigMap `<release de IQ>-integrator` con su propia lista fija (clave `dx.config.integrator.mcp_server_list`, solo con
el MCP de HCL), y esa es la lista que lee el Integrator. Sigue presente en CF239 (IQ 1.0.3). Hasta que HCL lo corrija,
la solución es **parchear esa clave del ConfigMap** y reiniciar el Integrator:

```bash
# Lista actual (se conserva lo que hay: el MCP de HCL y cualquier otro)
LIST=$(kubectl -n dx-demo get configmap dx-iq-integrator -o jsonpath='{.data.dx\.config\.integrator\.mcp_server_list}')
# Se añade ÓRBITA y se reinicia el Integrator (lee la lista y las herramientas al arrancar)
kubectl -n dx-demo patch configmap dx-iq-integrator --type merge \
  -p "{\"data\":{\"dx.config.integrator.mcp_server_list\":\"$LIST,http://orbita-api.dx-shared.svc.cluster.local:9081\"}}"
kubectl -n dx-demo rollout restart deployment/dx-iq-integrator
# Comprobar: tienen que aparecer las herramientas de ÓRBITA
kubectl -n dx-demo logs deploy/dx-iq-integrator | grep Fetched
#  Fetched 43 tools from http://orbita-api.dx-shared.svc.cluster.local:9081
```

En los labs, `scripts/registrar-mcp-en-iq.sh` hace exactamente esto (y no duplica la entrada).

- **Después de cada `helm upgrade` de IQ hay que volver a aplicar el parche**: el chart regenera la lista. Con Helm 4
  ese upgrade necesita además `--force-conflicts`, porque la clave pasa a pertenecer a `kubectl patch`.
- **Probar** en el chat de IQ, con un usuario de la demo: «¿Cuántos días de vacaciones me quedan?» ([más preguntas](docs/preguntas-ia.md)). Cada llamada queda
  auditada en el log de `orbita-api` (`ORBITA MCP auditoria herramienta=… usuario=…`).
- Herramientas y modelo de seguridad: [docs/mcp.md](docs/mcp.md).

### Elegir qué herramientas MCP se publican

Cada definición de herramienta que recibe el Integrator va en el prompt de **cada** llamada al modelo, así que cada
herramienta cuesta tokens (y dinero) aunque no se use. Las 43 de ÓRBITA son unos **7.800 tokens** (las de HCL, unos
30.000). Por defecto se publican todas; para publicar menos, usa `mcp.tools` en tus valores:

```yaml
mcp:
  tools:
    enabled: [vacaciones, fichaje]   # solo estas áreas o herramientas (vacío: todas)
    disabled: [fichar]               # menos estas
    readOnly: false                  # true: solo las 29 de consulta
```

| Área | Herramientas | ≈ tokens |
|---|---|---|
| `general` | quien_soy, resumen_dia, avisos, avisos_marcar_leidos | 470 |
| `fichaje` | fichaje_hoy, fichaje_mes, equipo_ahora, fichar, fichaje_corregir | 960 |
| `vacaciones` | vacaciones_saldo, vacaciones_solicitudes, ausencias_equipo, vacaciones_solicitar, vacaciones_cancelar | 910 |
| `gastos` | gastos_resumen, nota_gasto, nota_gasto_crear, gasto_anadir, nota_gasto_enviar, viaje_solicitar, viaje_cancelar, pagos_pendientes | 1.550 |
| `aprobaciones` | aprobaciones_pendientes, solicitud_resolver, solicitud_comentarios, solicitud_comentar | 780 |
| `comunicacion` | comunicados_pendientes, comunicado_leer, rrhh_buscar_respuesta, consultas_mias, consulta_crear | 840 |
| `encuestas` | pulso_pendientes, pulso_resultados, encuestas_plan_accion | 580 |
| `personas` | persona_buscar, persona_ficha, organigrama, celebraciones, reconocimientos, reconocimiento_enviar | 1.120 |
| `documentos` | mis_documentos, mis_nominas, documentos_por_revisar | 610 |
| `readOnly: true` | las 29 de consulta de todas las áreas | 4.500 |

Después de un `helm upgrade` que cambie las herramientas, reinicia el Integrator (`kubectl -n dx-demo rollout restart
deployment/dx-iq-integrator`) para que lea la lista nueva; el log de `orbita-api` dice qué herramientas están activas.

## Actualizar y desinstalar

- **Actualizar**: `helm upgrade orbita oci://ghcr.io/europesip/charts/hcl-dx-orbita --version <nueva> -n dx-shared -f
  orbita-values.yaml`. Las migraciones nuevas se aplican al arrancar y los datos se conservan. Las Script Applications
  se actualizan en sus páginas, y las páginas que ya existen conservan su diseño y los ajustes de cada aplicación.
- **De 3.x a 4.0**: lo que se instala por defecto pasa a ser el sitio propio de ÓRBITA (`pages.mode: site`) y el tema
  pasa a ser una copia de Simple; el tema del 3.x (copia de Portal 8.5, mismo nombre) se migra en su sitio. **Para
  seguir con las páginas bajo Home, pon `pages.mode: home`** antes de actualizar. Con `site`, las páginas antiguas bajo
  Home se quedan: bórralas en DX cuando ya uses el sitio. Desaparecen los valores `theme.damCollection`,
  `theme.logoAlt`, `theme.headerBackground` y `pages.layoutTemplate`. Detalles: [CHANGELOG](CHANGELOG.es.md).
- **De 2.x a 3.0**: el botón del asistente abre ahora el asistente propio de ÓRBITA, que necesita un LiteLLM
  (`assistant.litellm.*`). Sin LiteLLM, mantén el chat de IQ con `assistant.backend: iq` u oculta el botón con `none`.
  Los avisos creados desde la 3.0 se muestran en el idioma de cada usuario; los anteriores siguen en español.
- **Desinstalar**: `helm -n dx-shared uninstall orbita`. Se quedan la base de datos, su Secret `orbita-db`, las Script
  Applications y las páginas (puede haber páginas que las usen); borra las páginas en DX y la base en PostgreSQL si ya
  no las necesitas. Quita ÓRBITA de la lista de IQ con el mismo parche, sin su URL. También se quedan el tema (`orbita.theme`, WebDAV `OrbitaTheme`), las bibliotecas WCM `ThemeDS` y `orbita`, el sitio `orbita-site` y la colección del DAM `orbita` (`ÓRBITA` en el 3.x).

## Repositorio

```
api/                    back end (Maven, Java 21, Jakarta EE 10)
  rutas.json            contrato de la API REST: método + ruta → operación (lo usan el servidor y la interfaz)
  core/                 lógica (com.europesip.orbita.core): operaciones, permisos, Flyway, demo, sesión de DX
  rest/                 orbita-api.war: API REST (/orbita-api/v1)
  mcp/                  orbita-mcp.war: servidor MCP
web/                    interfaz React (Vite); scripts/scriptapps.mjs genera las 7 Script Applications
images/                 Dockerfiles: orbita-api (Open Liberty) y orbita-scriptapps (las apps construidas)
chart/hcl-dx-orbita/    chart de Helm
scripts/                ayudas para los labs (instalar, verificar, registrar el MCP en IQ)
docs/                   manual ilustrado (PDF, ES/EN), preguntas a la IA, especificación, MCP y pruebas con REST Client
```

## Desarrollo

- **Back end**: `mvn -f api/pom.xml package` (Java 21). **Interfaz**: `cd web && npm ci && npm run build:scriptapps`.
- **Imágenes**: CI construye y prueba las dos imágenes; un push a `main` publica `:main`, un tag `v3.1.1` publica
  `:3.1.1` y el chart.
- **Una operación nueva**: método en `Api.java` (o `Gastos.java`, `Comunicacion.java`, `Directorio.java`, `Documentos.java`, `Encuestas.java`), su ruta en `api/rutas.json`, y la interfaz la llama
  con `api('op', {...})`. **Un cambio de esquema**: un fichero nuevo `V<n>__descripcion.sql` en `db/migration` (nunca
  se edita uno publicado).
- La API responde 401 sin sesión de DX, 422 con `{"error", "aviso": true}` para los errores de negocio y 500 si algo
  falla. WCM elimina `[$…]` al servir el JavaScript: `web/scripts/scriptapps.mjs` lo escribe con escapes equivalentes.
  En Open Liberty, Flyway solo encuentra las migraciones si su carpeta tiene un fichero `flyway.location`.

## Preguntas frecuentes

Dudas habituales sobre instalación, coste y licencia, el theme y el DAM, la IA (también con tu propia IA soberana),
idiomas, seguridad, tecnología y servicios: **[Preguntas frecuentes](docs/faq.es.md)**. También explica las dos ediciones de HCL
DX (la tradicional sobre WebSphere y DX Compose, cloud native), por qué recomendamos DX Compose y por qué ÓRBITA usa
Script Applications y no portlets Java.

## Licencia

ÓRBITA es **software libre y de código abierto** con la **[licencia MIT](LICENSE)**: puedes usarlo, copiarlo,
**modificarlo**, distribuirlo y venderlo, también con fines comerciales y en tus propios productos, manteniendo el aviso
de copyright y de licencia. Los componentes de terceros mantienen sus licencias: ver [NOTICE](NOTICE).

**Atribución:** cualquier copia o redistribución de este código, modificado o no (también si se rehace con herramientas de IA), debe mantener el aviso de copyright (`Copyright (c) 2026 EUROPESIP`) y el texto de la licencia MIT.

## Contacto y servicios

**Aquí tienes todo lo necesario**: el código fuente completo, el chart de Helm y los procedimientos de instalación.
Puedes instalar y usar ÓRBITA por tu cuenta, sin ningún compromiso.

Si quieres ayuda, EUROPESIP, el equipo que hay detrás de ÓRBITA, ofrece servicios **opcionales** a su alrededor:

- **Puesta en marcha**: instalación en tu entorno, revisión de tus requisitos y valores, y una primera sesión de
  traspaso a tu equipo.
- **Personalización y branding**: tu imagen corporativa, nuevas funciones, tus propias reglas (política de
  vacaciones, límites de gastos, flujos de aprobación) e integración con tu tema de DX.
- **Integraciones** con tus sistemas corporativos: Microsoft Teams, CRM, RR. HH. y nómina, ERP, informes y métricas,
  tus propias bases de datos o modelos de IA.
- **Actualizaciones y soporte**: nuevas versiones de ÓRBITA, HCL DX y HCL DX IQ, y soporte con un tiempo de respuesta
  acordado.
- **Bolsas de horas** para cualquiera de lo anterior, que usas cuando las necesites.

📧 [info@europesip.com](mailto:info@europesip.com) · 🌐 [www.europesip.com](https://www.europesip.com)

Copyright © 2026 EUROPESIP.
