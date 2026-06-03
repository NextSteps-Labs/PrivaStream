# Documentacion Maestra de PrivaStream

Esta es la guia tecnica definitiva y consolidada para el ecosistema PrivaStream, una plataforma descentralizada diseñada bajo principios de soberania digital, privacidad absoluta y alto rendimiento en la transmision multimedia.

---

## 1. Vision y Objetivos del Proyecto

PrivaStream ha sido conceptualizado para ofrecer una alternativa robusta de comunicacion y streaming multimedia que devuelve el control absoluto del procesamiento y del almacenamiento al propio hardware del usuario.

*   **Privacidad de Extremo a Extremo**: Empleo de conexiones directas entre pares (P2P) para audio, video y mensajeria instantanea. El servidor de señalizacion unicamente facilita el encuentro inicial entre nodos.
*   **Independencia de Servicios Centralizados**: Eliminacion de dependencias de almacenamiento e infraestructura cloud de terceros. Los datos residen integramente en el hardware local de cada nodo (ej. laptops, Raspberry Pi).
*   **Optimizacion para Redes Domesticas**: Implementacion de protocolos modernos de baja latencia para transmision multimedia de alta calidad.

> [!NOTE]
> PrivaStream se encuentra actualmente en fase de definicion de arquitectura y desarrollo del MVP (Producto Minimo Viable).

---

## 2. Stack Tecnologico del MVP

El stack tecnologico ha sido seleccionado cuidadosamente para garantizar seguridad, tipado estatico fuerte y velocidad en entornos ligeros.

| Componente | Tecnologia Seleccionada | Proposito |
| :--- | :--- | :--- |
| **Lenguaje Core** | TypeScript | Tipado estatico riguroso para flujos de datos complejos. |
| **Entorno Backend** | Node.js / Express | Servidor de señalizacion y control local del sistema de archivos. |
| **Base de Datos** | SQLite | Base de datos relacional ultraligera para configuracion de privacidad e indices. |
| **Frontend UI** | React + Vite | SPA modular de arranque rapido e interfaz responsiva. |
| **Estilos** | Tailwind CSS | Diseño responsivo integrado con soporte nativo para modo oscuro. |
| **Protocolo P2P** | WebRTC + Socket.io | Transmision de medios directa e intercambio de señalizacion. |
| **Contenedores** | Docker | Estandarizacion del entorno de desarrollo y despliegue. |

<details>
<summary><b>Estructura del Repositorio</b></summary>

```text
PrivaStream/
├── backend/                # Logica del servidor Node.js
│   ├── src/                # Controladores, rutas y servicios
│   ├── config/             # Variables de entorno y configuracion de red
│   └── storage/            # Directorios fisicos de archivos (/data/)
├── frontend/               # Interfaz de usuario (React SPA)
│   ├── src/                # Componentes, hooks y assets de React
│   └── public/             # Archivos estaticos expuestos
├── scripts/                # Scripts de automatizacion de bases de datos e instalacion
├── docs/                   # Documentacion de flujos, API y arquitectura
│   └── referencias_antiguas/ # Documentos originales consolidados en este archivo
└── README.md               # Punto de inicio del desarrollo
```
</details>

---

## 3. Arquitectura de Despliegue y DevSecOps

Para mantener un perimetro de red local seguro, PrivaStream no requiere la apertura de puertos publicos en el router o gateway NAT local. Todo el trafico entrante se gestiona a traves de una arquitectura Zero Trust.

### Diagrama de Flujo de Red

```text
[ Internet - Clientes ]
          | (HTTPS / TLS 1.3 Strict)
          v
[ Cloudflare Edge / DNS ]
          | (Túnel Cloudflare Zero Trust)
          v
[ Servidor Local (UFW Activo) ] ---> [ Nginx Proxy (127.0.0.1:8080) ]
                                             |
                      +----------------------+----------------------+
                      | Ruta `/`             | Ruta `/api`          | Ruta `/media`
                      v                      v                      v
                [ Frontend SPA ]       [ Backend NodeJS ]     [ Servidor Estatico ]
```

### Directrices de Hardening y Seguridad

> [!IMPORTANT]
> Se prohibe estrictamente el uso de redireccionamiento de puertos convencional (Port Forwarding) para exponer el servidor directamente a internet, mitigando escaneos masivos en herramientas como Shodan o Censys.

*   **Túnel Seguro**: El agente local `cloudflared` encapsula el trafico entrante mediante conexiones salientes TCP persistentes hacia los servidores de Cloudflare.
*   **Cortafuegos (UFW)**: El firewall del servidor local deniega todo trafico entrante por defecto, habilitando exclusivamente el acceso local (127.0.0.1) y conexiones VPN internas seguras.
*   **Hardening del Proxy (Nginx)**: Se eliminan las cabeceras HTTP que revelan detalles sobre el sistema operativo o el motor web. Adicionalmente, las politicas de seguridad de contenido (CSP) restringen la ejecucion de scripts Javascript dentro del ambito multimedia.
*   **Validacion de Subidas**: Ademas de los limites de tamaño en Nginx (`client_max_body_size`), el backend realiza validaciones de la firma binaria (Magic Numbers) de cada archivo antes de guardarlo en disco para impedir inyecciones maliciosas.

---

## 4. Arquitectura de Datos y Sistema de Indexacion

Para asegurar el rendimiento en dispositivos con recursos limitados (como una Raspberry Pi), PrivaStream implementa un sistema de indexacion asincrona basado en archivos estaticos JSON.

### Reglas de Almacenamiento Fisico
*   Todos los recursos multimedia del usuario deben ubicarse obligatoriamente dentro de la ruta `/data/`.
*   No se permiten archivos sueltos en la raiz de `/data/`. Cualquier archivo que no se encuentre dentro de un subdirectorio categorizado (ej. `/data/video/`, `/data/audio/`, `/data/img/`, `/data/tex/`) sera completamente ignorado por la API.

### Indexacion en Cache Asincrona
Realizar lecturas en disco cada vez que un usuario solicita un listado de archivos es ineficiente en directorios con alto volumen. Para solucionar esto:
1.  El backend genera indices en formato `.json` (como cache local).
2.  La indexacion se ejecuta bajo demanda la primera vez que se consulta la ruta, o mediante triggers automaticos ante eventos de escritura (FS Watchers).
3.  Se generan indices especificos segmentados por categoria (`@vi.json`, `@img.json`, `@ad.json`, `@tex.json`) y un indice maestro global (`@ls.json`).

> [!TIP]
> Durante la generacion inicial de los indices en directorios pesados, el backend envia una señal de procesamiento al frontend para desplegar un spinner de carga en la UI.

---

## 5. Especificaciones de la API REST v1.0

La API de PrivaStream expone sus recursos bajo la ruta `/api/v1/`.

### 5.1 Listar Recursos
Obtiene el indice JSON correspondiente a la categoria solicitada.

*   **Endpoint**: `/api/v1/list/:category`
*   **Metodo**: `GET`
*   **Categorias Validass**: `video`, `img`, `audio`, `tex`
*   **Ejemplo de Respuesta (200 OK)**:
    ```json
    {
      "categoria": "video",
      "total_archivos": 2,
      "lista": [
        {
          "id": 1,
          "nombre": "clip-ejemplo.mp4",
          "tamano": "15.50 MB",
          "formato": "video/mp4",
          "url_acceso": "/media/video/clip-ejemplo.mp4",
          "fecha_indexacion": "2026-04-16T12:00:00.000Z"
        }
      ]
    }
    ```

### 5.2 Subida de Archivos
Permite enviar archivos multimedia que se categorizan de forma automatica segun el tipo MIME detectado.

*   **Endpoint**: `/api/v1/upload`
*   **Metodo**: `POST`
*   **Payload**: `multipart/form-data` con campo `file`
*   **Limite**: Maximo 5GB (gestionado a nivel Nginx)

### 5.3 Acceso Estatico a Multimedia (Streaming)
Nginx sirve de forma directa el contenido multimedia sin saturar el hilo de Node.js.

*   **Endpoint**: `/media/:category/:filename`
*   **Metodo**: `GET`
*   **Protocolo**: Soporte para la cabecera `Range` (`Range: bytes=...`) para permitir la reproduccion por streaming (seeking) sin descargar el archivo por completo.

### 5.4 Codigos de Error
| Codigo HTTP | Causa Principal |
| :--- | :--- |
| **403 Forbidden** | Acceso denegado por reglas del WAF de Cloudflare o Nginx. |
| **404 Not Found** | El recurso o la categoria no existe en el sistema de almacenamiento. |
| **413 Payload Too Large** | El archivo excede el tamaño limite configurado en el proxy. |
| **502 Bad Gateway** | El servidor de Node.js se encuentra inactivo o el puerto esta mal direccionado. |

---

## 6. Estandares de Git y Desarrollo

El equipo de desarrollo debe adherirse rigurosamente a las siguientes convenciones para mantener el orden del codigo:

### Flujo de Trabajo en Git
1.  **Proteccion de Main**: Esta prohibido realizar commits directos sobre la rama `main`.
2.  **Ramas de Desarrollo**: Todo cambio debe emerger desde `previous_version`. Crea tu rama con:
    ```bash
    git checkout -b nombre-de-la-tarea
    ```
3.  **Integracion**: El codigo se integra unicamente mediante un Pull Request revisado y aprobado hacia `previous_version`.

### Convenciones de Nomenclatura
*   **Variables, Clases y Funciones**: Uso estricto de camelCase (ej. `obtenerIndexacionArchivos`).
*   **Archivos y Carpetas**: Uso estricto de kebab-case (ej. `video-player-component.tsx`).
*   **Auditoria de Logs**: Nginx conserva la IP real del cliente a traves de la cabecera `CF-Connecting-IP`. Revisa siempre `/var/log/nginx/access.log` para monitorear intentos de intrusion.
