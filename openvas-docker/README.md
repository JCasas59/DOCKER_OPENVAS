<div align="center">

# 🛡️ OpenVAS · Greenbone Community Edition en Docker

**Escáner de vulnerabilidades listo para desplegar en 4 comandos**

![Greenbone](https://img.shields.io/badge/Greenbone-Community%20Edition-66c430?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Compose%20v2-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Feed](https://img.shields.io/badge/Feed-24.10-blue?style=for-the-badge)

[🚀 Instalación](#-instalación-rápida) ·
[✅ Requisitos](#-requisitos) ·
[🔐 Acceso](#-acceso) ·
[🧰 Uso diario](#-uso-diario) ·
[🩺 Problemas](#-solución-de-problemas)

</div>

---

## 📌 Qué es esto

Despliegue de **[Greenbone Community Edition](https://greenbone.github.io/docs/latest/)** (OpenVAS) basado en el `compose.yaml` **oficial** de Greenbone, con estos cambios ya aplicados:

| Cambio | Por qué |
|---|---|
| 🌐 La web escucha en **todas las interfaces** (`443:443`) | El oficial solo escucha en `127.0.0.1` y no se puede abrir desde otros equipos |
| 🧩 Fichero `compose.redis-alpine.yaml` opcional | Alternativa si tu red bloquea la descarga de la imagen de redis de Greenbone |
| 📖 Guía de errores reales | Todos los fallos encontrados al instalarlo, con su solución |

### 🏗️ Arquitectura

```mermaid
flowchart LR
    U([👤 Navegador]) -->|HTTPS 443| N[nginx]
    N --> GSA[gsa<br/>interfaz web]
    N --> GSAD[gsad<br/>API web]
    GSAD --> GVMD[gvmd<br/>gestor]
    GVMD --> PG[(pg-gvm<br/>PostgreSQL)]
    GVMD --> OSPD[ospd-openvas]
    OSPD --> OV[openvas<br/>escáner]
    OSPD --> R[(redis)]
    OV -->|escanea| T([🖥️ Equipos de la red])
    F[[📦 Feeds<br/>NVT · SCAP · CERT · Notus]] --> GVMD
    F --> OSPD
```

---

## ✅ Requisitos

| Recurso | Mínimo | Recomendado | Comprobar |
|---|---|---|---|
| 🐧 Sistema | Linux con Docker | Ubuntu 22.04 / 24.04 | `cat /etc/os-release` |
| 🐳 Docker | Docker + Compose **v2** | Última versión | `docker compose version` |
| 🧠 RAM | 4 GB | 8 GB | `free -h` |
| 💾 Disco libre | **40 GB** | 60 GB | `df -h /` |
| 🔌 Puertos libres | 443 y 9392 | — | `sudo ss -tlnp \| grep -E ':443\|:9392'` |

> [!WARNING]
> **El disco es la causa nº 1 de fallos.** Las bases de vulnerabilidades ocupan unos 20 GB. Si el disco se llena, los contenedores salen como `unhealthy` o `exited (1)` y parece otro problema.

<details>
<summary>💡 <b>Ubuntu solo usa la mitad de mi disco</b> (clic para ver)</summary>

El instalador de Ubuntu con LVM suele asignar a `/` solo una parte del disco. Para usarlo entero:

```bash
sudo vgs                                              # si "VFree" > 0, hay espacio sin usar
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
```
Se hace en caliente, sin reiniciar ni perder datos.
</details>

<details>
<summary>💡 <b>Mi usuario no puede usar Docker</b> (<code>permission denied</code>)</summary>

```bash
sudo usermod -aG docker $USER
newgrp docker
docker ps
```
</details>

---

## 🚀 Instalación rápida

```bash
# 1️⃣ Clonar
git clone https://github.com/TU_USUARIO/openvas-docker.git
cd openvas-docker

# 2️⃣ Validar el fichero
docker compose config -q && echo "✅ compose OK"

# 3️⃣ Descargar imágenes (~20 min la primera vez) y arrancar
docker compose pull
docker compose up -d

# 4️⃣ Poner tu contraseña al usuario admin
docker compose exec -u gvmd gvmd gvmd --user=admin --new-password='CambiaEstaContraseña'
```

### 🔎 Comprobar que todo está en marcha

```bash
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

✅ Deben estar **`Up`**: `nginx`, `gvmd`, `gsad`, `gsa`, `pg-gvm`, `redis-server`, `ospd-openvas`, `openvas`, `openvasd` y los de datos (`*-data`, `vulnerability-tests`, `report-formats`, `data-objects`).

> [!NOTE]
> Es **normal** que `gpg-data`, `gvm-config`, `configure-openvas` y `pg-gvm-migrator` no aparezcan: hacen su tarea al arrancar y se cierran (`Exited (0)`).

---

## 🔐 Acceso

| | |
|---|---|
| 🌐 **URL** | `https://<IP_DEL_SERVIDOR>` |
| 👤 **Usuario** | `admin` |
| 🔑 **Contraseña** | la que pusiste en el paso 4 |

El certificado es autofirmado: en el navegador pulsa **Avanzado → Acceder**.

> [!IMPORTANT]
> **Espera a que se carguen los feeds antes de escanear (30–60 min).**
> Ve a **Administration → Feed Status**. Cuando ningún feed diga *"Update in progress"*, ya puedes crear un **Target** y una **Task** (escáner *OpenVAS Default*, configuración *Full and fast*).

<details>
<summary>🔒 <b>Prefiero que la web NO sea accesible desde la red</b></summary>

En `compose.yaml`, en el servicio `nginx`, cambia:
```yaml
    ports:
      - 127.0.0.1:443:443
      - 127.0.0.1:9392:9392
```
Aplica con `docker compose up -d nginx` y entra mediante un túnel SSH desde tu PC:
```bash
ssh -L 9443:127.0.0.1:443 usuario@<IP_DEL_SERVIDOR>
```
Abre `https://localhost:9443`.
</details>

---

## 🧰 Uso diario

Siempre desde la carpeta `openvas-docker`:

| Acción | Comando |
|---|---|
| ▶️ Arrancar | `docker compose up -d` |
| ⏹️ Parar (conserva los datos) | `docker compose down` |
| 📋 Estado | `docker compose ps` |
| 📜 Ver la carga de feeds | `docker compose logs -f gvmd` |
| 🔄 Actualizar imágenes y feeds | `docker compose pull && docker compose up -d` |
| 🗑️ **Desinstalar y borrar todo** | `docker compose down -v --rmi all --remove-orphans` |

> [!CAUTION]
> `docker compose down -v` borra **todos los datos** (escaneos, informes, usuarios). No lo uses para parar.

---

## 🩺 Solución de problemas

| ❌ Lo que ves | 🔍 Causa | ✅ Solución |
|---|---|---|
| `lookup registry.community.greenbone.net ... connection refused` | El servidor no tiene DNS (p. ej. systemd-resolved parado) | `sudo systemctl enable --now systemd-resolved` |
| `container ... notus-data is unhealthy` · `scap-data exited (1)` · `vulnerability-tests exited (1)` | **Disco lleno** | `df -h /` → libera o amplía espacio y repite `docker compose up -d` |
| `No space left on device` | Disco lleno | Igual que arriba |
| `failed commit on ref "layer-sha256:..." unexpected commit digest ... failed precondition` (siempre en `redis-server`) | Un firewall/IPS de tu red corta la descarga | Usa la alternativa: `docker compose -f compose.yaml -f compose.redis-alpine.yaml up -d` |
| `permission denied while trying to connect to the docker API` | Tu usuario no está en el grupo `docker` | Ver [Requisitos](#-requisitos) |
| La web no abre desde otro equipo | Firewall del servidor | `sudo ufw allow 443/tcp` · comprueba con `sudo ss -tlnp \| grep :443` que sale `0.0.0.0:443` |
| `port is already allocated` (443) | Otro servicio usa el 443 (Pi-hole, otro nginx…) | Cambia en `compose.yaml` `443:443` por `4443:443` y entra por `https://IP:4443` |
| Los escaneos no encuentran nada | Feeds aún cargando | Espera a que termine *Feed Status* |

<details>
<summary>🧪 <b>Comprobar que el redis alternativo funciona</b></summary>

```bash
docker compose logs redis-server | tail -3
```
Debe aparecer: `Ready to accept connections unix`
</details>

---

## 📁 Contenido del repositorio

```
openvas-docker/
├── compose.yaml               # Compose oficial de Greenbone con la web abierta a la red
├── compose.redis-alpine.yaml  # (Opcional) redis alternativo si falla la descarga
└── README.md
```

---

## 📚 Referencias

- 📖 Documentación oficial: <https://greenbone.github.io/docs/latest/22.4/container/>
- 📦 Repositorio de la documentación: <https://github.com/greenbone/docs>
- 📄 `compose.yaml` original: <https://greenbone.github.io/docs/latest/_static/compose.yaml>

<div align="center">

---

*Proyecto no oficial, no afiliado a Greenbone AG. Greenbone y OpenVAS son marcas de sus respectivos propietarios.*

</div>
