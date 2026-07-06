# 🐳 Prunemate - Docker Cleanup Automation

![Prunemate Logo](https://via.placeholder.com/150x50/0066CC/FFFFFF?text=Prunemate) <!-- Placeholder for actual logo if available -->

> **Prunemate** es una herramienta de automatización para limpiar recursos Docker no utilizados (imágenes huérfanas, volúmenes, redes y caches) mediante una interfaz web intuitiva. Este repositorio proporciona un `docker-compose.yml` y un `README.md` en español para desplegar Prunemate fácilmente usando Docker.

## 📖 Descripción

Prunemate (anteriormente conocido como "Docker Prune Scheduler") es una aplicación ligera que automatiza la limpieza periódica de tu entorno Docker. En lugar de ejecutar manualmente comandos como `docker system prune`, obtienes una interfaz web para programar y personalizar la limpieza según tus necesidades.

Este proyecto simplifica el despliegue de Prunemate mediante Docker Compose, incluyendo la configuración necesaria para acceso seguro al socket de Docker y persistencia de configuración.

## 🚀 Características

- ✅ **Programación Automática**: Configura limpiezas diarias, semanales o mensuales
- ✅ **Limpieza Selectiva**: Elige qué tipos de recursos limpiar (imágenes huérfanas, volúmenes no usados, redes obsoletas, cachés de construcción)
- ✅ **Interfaz Web Intuitiva**: Configura y monitorea desde cualquier navegador
- ✅ **Persistencia de Configuración**: Los horarios y ajustes se guardan entre reinicios
- ✅ **Notificaciones**: Opcionalmente recibe alertas cuando se ejecuta una limpieza
- ✅ **Despliegue Sencillo**: Un solo comando `docker compose up -d` para ponerlo en marcha

## 📋 Requisitos del Sistema

- [Docker Engine](https://www.docker.com/get-started) (versión 20.10 o superior)
- [Docker Compose](https://docs.docker.com/compose/) (versión 2.0 o superior)
- Acceso al socket de Docker (`/var/run/docker.sock`)
- Al menos 100 MB de RAM recomendados
- Espacio en disco: 100 MB mínimo

> ⚠️ **Advertencia de Seguridad**: Este contenedor requiere acceso al socket de Docker (`/var/run/docker.sock`), lo que le otorga control total sobre tu daemon de Docker. Solo úsalo si confías completamente en la imagen de Prunemate y en su origen.

## 🛠️ Instalación

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/docker-prunemate.git
cd docker-prunemate
```

### Paso 2: Crear directorio de configuración

```bash
mkdir -p config
```

### Paso 3: Iniciar los contenedores

```bash
docker compose up -d
```

Docker Compose descargará la imagen de Prunemate y iniciará el contenedor con la configuración necesaria.

### Paso 4: Verificar el despliegue

```bash
docker compose ps
```

Deberías ver el contenedor `prunemate` en estado `Up`.

### Paso 5: Acceder a la interfaz web

Abre tu navegador web y visita:

```
http://localhost:8081
```

Desde allí podrás configurar los horarios de limpieza y seleccionar qué tipos de recursos deseas limpiar automáticamente.

## 🔧 Configuración

### Volúmenes de persistencia

El siguiente volumen Docker se utiliza para persistir la configuración:

- `./config:/app/config` - Almacena los trabajos programados y la configuración de Prunemate

### Puertos expuestos

- `8081:8081` - Interfaz web de Prunemate

### Variables de entorno

Prunemate no requiere variables de entorno adicionales para su funcionamiento básico. Toda la configuración se realiza a través de la interfaz web y se almacena en el volumen `config`.

## 📖 Uso básico

Una vez que Prunemate está en funcionamiento:

1. Accede a `http://localhost:8081` en tu navegador
2. Configura tu primer trabajo de limpieza:
   - Selecciona la frecuencia (diario, semanal, mensual)
   - Elige la hora del día para la ejecución
   - Marca los tipos de recursos que deseas limpiar:
     - Imágenes colgantes (dangling images)
     - Volúmenes no usados
     - Redes obsoletas
     - Caché de construcción de Docker
3. Guarda la configuración y deja que Prunemate se encargue del resto

## 📋 Mantenimiento

### Ver los logs

```bash
docker compose logs -f prunemate
```

### Reiniciar el servicio

```bash
docker compose restart
```

### Actualizar Prunemate

```bash
docker compose pull
docker compose up -d
```

### Copia de seguridad de la configuración

Simplemente copia el directorio `config`:

```bash
cp -r config ./backup/config-$(date +%Y%m%d)
```

### Restaurar la configuración

```bash
cp -r ./backup/config-YYYYMMDD/* config/
```

## 🛡️ Seguridad

Como se mencionó anteriormente, Prunemate requiere acceso al socket de Docker para funcionar. Esto es necesario para que pueda ejecutar comandos de limpieza en tu daemon de Docker.

**Prácticas recomendadas:**
- Solo despliega Prunemate en entornos de confianza
- Mantén actualizada la imagen de Prunemate
- Monitorea los registros periódicamente para asegurar que está funcionando correctamente
- Considera limitar los permisos si tu entorno lo requiere (aunque esto puede afectar la funcionalidad)

## 📚 Recursos adicionales

- [Repositorio oficial de Prunemate](https://github.com/prunemate/prunemate) (si existe)
- [Documentación de Docker sobre el uso seguro del socket](https://docs.docker.com/engine/security/#/docker-daemon-attack-surface)
- [Guía de mejores prácticas para mantenimiento de Docker](https://docs.docker.com/config/daemon/#/keep-containers-up-to-date)

## 🙏 Créditos

- Este `docker-compose.yml` y `README.md` fueron generados a partir del tutorial del blog de Genbyte: [Prunemate: Automatiza la limpieza de Docker con esta herramienta web](https://genbyte.blogspot.com/2025/12/prunemate-automatiza-la-limpieza-de-docker-con-esta-herramienta-web.html)
- Desarrollado por la comunidad de Prunemate
- Inspiraado en la necesidad de mantener limpios los entornos de Docker en hogares y laboratorios

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENCIA) para más detalles.

---

🚀 ¡Disfruta de un entorno Docker más limpio y organizado con Prunemate!