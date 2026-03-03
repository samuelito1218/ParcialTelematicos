# Primer Parcial - Servicios Telemáticos
**Universidad Autónoma de Occidente - Facultad de Ingeniería**

| Campo | Detalle |
|---|---|
| Asignatura | Servicios Telemáticos |
| Evaluación | Primer Parcial |
| Fecha | Marzo 3 de 2026 |
| Estudiantes | Samuel Arredondo Delgado / Angélica María Marcillo Alba |

---

## Descripción General

Este repositorio contiene la configuración completa de tres servicios implementados como parte del Primer Parcial de Servicios Telemáticos:

1. **Servidores DNS Maestro/Esclavo** con transferencia de zona y resolución inversa usando BIND9
2. **Compresión en Apache** mediante el módulo mod_deflate (gzip)
3. **Túnel con Ngrok** para exponer el servidor web local a internet

---

## Estructura del Repositorio

```
parcial-telematicos/
├── Vagrantfile                        # Configuración de las máquinas virtuales
├── README.md                          # Este archivo
├── dns/
│   ├── maestro/
│   │   ├── named.conf.options         # Opciones de seguridad global
│   │   ├── named.conf.local           # Definición de zonas
│   │   ├── db.empresa.local           # Zona directa empresa.local
│   │   ├── db.192.168.56              # Zona inversa
│   │   └── db.angelica.com            # Zona para Apache
│   └── esclavo/
│       ├── named.conf.options         # Opciones del esclavo
│       └── named.conf.local           # Zonas en modo slave
├── apache/
│   ├── deflate.conf                   # Configuración de compresión gzip
│   └── parcial.conf                   # VirtualHost del sitio web
└── web/
    └── index.html                     # Página personalizada del sitio
```

---

## Infraestructura

| Máquina | Hostname | IP | Servicios |
|---|---|---|---|
| VM1 | maestro.empresa.local | 192.168.56.10 | BIND9 (Maestro) + Apache |
| VM2 | esclavo.empresa.local | 192.168.56.20 | BIND9 (Esclavo) |

---

## Parte 1: DNS Maestro/Esclavo

### Descripción
Infraestructura DNS tolerante a fallos implementada con BIND9 en dos máquinas virtuales Ubuntu 20.04.

### Características implementadas
- Zona directa `empresa.local` con registros A, AAAA y CNAME
- Zona inversa `56.168.192.in-addr.arpa` con registros PTR
- Transferencia de zona AXFR automática del maestro al esclavo
- Mecanismo NOTIFY para sincronización automática
- Recursión desactivada (protección contra open resolver)
- AXFR restringido solo al servidor esclavo

### Registros DNS configurados

**Registros A (IPv4):**
```
maestro.empresa.local  →  192.168.56.10
esclavo.empresa.local  →  192.168.56.20
www.empresa.local      →  192.168.56.10
servidor2.empresa.local →  192.168.56.30
```

**Registros AAAA (IPv6):**
```
maestro.empresa.local  →  fd00::1
esclavo.empresa.local  →  fd00::2
```

**Registros CNAME (alias):**
```
web.empresa.local  →  www.empresa.local
ftp.empresa.local  →  maestro.empresa.local
```

**Registros PTR (inversos):**
```
192.168.56.10  →  maestro.empresa.local
192.168.56.20  →  esclavo.empresa.local
```

### Comandos de verificación
```bash
# Verificar registro A
dig @192.168.56.10 maestro.empresa.local

# Verificar registro AAAA
dig @192.168.56.10 maestro.empresa.local AAAA

# Verificar registro CNAME
dig @192.168.56.10 web.empresa.local CNAME

# Verificar resolución inversa
dig -x 192.168.56.10 @192.168.56.10

# Verificar bloqueo AXFR (debe decir Transfer failed)
dig @192.168.56.10 empresa.local AXFR

# Verificar que no hay recursión (debe decir REFUSED)
dig @192.168.56.10 google.com

# Verificar sincronización en el esclavo
dig @192.168.56.20 maestro.empresa.local
```

---

## Parte 2: Compresión en Apache con mod_deflate

### Descripción
Servidor Apache con compresión gzip habilitada mediante el módulo mod_deflate para optimizar el rendimiento y reducir el uso de ancho de banda.

### Características implementadas
- Módulo mod_deflate activado
- Compresión de HTML, CSS, JavaScript, JSON y texto plano
- Exclusión de imágenes y videos (ya comprimidos)
- DNS local para `parcial.angelica.com`
- VirtualHost configurado con logs dedicados

### Resultados de compresión

| Métrica | Sin compresión | Con compresión | Ahorro |
|---|---|---|---|
| Tamaño | 979 bytes | 489 bytes | 50% |
| Content-Encoding | ninguno | gzip |

### Comandos de verificación
```bash
# Verificar compresión con curl
curl -H "Accept-Encoding: gzip" -I http://parcial.angelica.com

# Comparar tamaños
curl -w "Tamaño: %{size_download} bytes\n" -o /dev/null -s http://parcial.angelica.com
curl -w "Tamaño: %{size_download} bytes\n" -o /dev/null -s -H "Accept-Encoding: gzip" http://parcial.angelica.com

# Verificar módulos activos
sudo apache2ctl -M | grep -E "deflate|headers"
```

---

## Parte 3: Túnel con Ngrok

### Descripción
Exposición del servidor web local a internet mediante un túnel seguro con Ngrok, permitiendo acceso desde cualquier red externa.

### Pasos de configuración
```powershell
# Crear túnel hacia Apache
ngrok http 8080
```

### Verificación
- Acceder a la URL generada por ngrok desde un dispositivo con **datos móviles**
- La prueba debe hacerse con datos móviles (no WiFi) para demostrar acceso desde una red externa

---

## Requisitos previos

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Vagrant](https://developer.hashicorp.com/vagrant/downloads)
- [Ngrok](https://ngrok.com/download) (cuenta gratuita requerida)

## Levantar el entorno

```powershell
# Clonar el repositorio
git clone <url-del-repositorio>
cd parcial-telematicos

# Levantar las VMs
vagrant up

# Entrar al maestro
vagrant ssh maestro

# Entrar al esclavo
vagrant ssh esclavo

# Apagar las VMs
vagrant halt

# Ver estado
vagrant status
```

---

## Autores

- **Samuel Arredondo Delgado** - Rama: `samuel`
- **Angélica María Marcillo Alba** - Rama: `angelica`
