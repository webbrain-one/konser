

# 🎫 Sistema de Reserva de Entradas para Conciertos en Línea

[![Laravel Version](https://img.shields.io/badge/Laravel-v10.x-red.svg?style=flat-for-the-badge&logo=laravel)](https://laravel.com)
[![PHP Version](https://img.shields.io/badge/PHP-v8.1+-blue.svg?style=flat-for-the-badge&logo=php)](https://www.php.net)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-for-the-badge)](LICENSE)

Un **Sistema de Reserva de Entradas para Conciertos en Línea** moderno, adaptable y robusto, construido con **Laravel**. Esta aplicación ofrece una experiencia fluida a los clientes para explorar eventos y comprar entradas, permite a los Organizadores de Eventos (EO) gestionar sus publicaciones y equipa a los administradores con un panel de control integral para verificar pagos y monitorear la distribución de entradas.

---

## ✨ Características Principales

### 👤 Aplicación del Cliente
* **Descubrimiento de Eventos:** Explora publicaciones activas de conciertos con filtros dinámicos, búsqueda y ordenamiento por categorías.
* **Selección Interactiva de Entradas:** Elige categorías de entradas (ej. VIP, Festival, Regular) con actualizaciones en tiempo real de asientos/cuotas.
* **Proceso de Pago Sin Interrupciones:** Formulario de compra simple que solicita datos básicos del visitante.
* **Integración de Pagos:** Soporte para múltiples métodos de pago con una página dedicada para subir comprobantes de transferencias bancarias manuales.
* **Entrega de E-Entradas:** Generación automática de e-entradas en formato PDF y entrega de recibos una vez aprobado el pago.

### 🏢 Panel del Organizador de Eventos (EO)
* **Gestión de Eventos:** Crea, edita y publica eventos de conciertos con detalles, precios y cuotas de entradas.
* **Seguimiento de Cuotas:** Seguimiento visual en tiempo real de la disponibilidad de entradas y métricas de ventas.
* **Lista de Clientes:** Visualiza y exporta la lista de compradores de entradas para eventos específicos.

### 👑 Panel de Administrador
* **Verificaciones de Pago:** Aprueba o rechaza los comprobantes de pago manual subidos por los usuarios.
* **Seguimiento de Pedidos:** Rastrea los estados del ciclo de vida de los pedidos (Esperando Pago, Pagado, Cancelado, Expirado).
* **Configuración del Sistema:** Gestiona métodos de pago, configuraciones del sitio web y privilegios de usuario.

---

## 🛠️ Stack Tecnológico y Arquitectura

* **Framework:** [Laravel 10.x](https://laravel.com) (Framework MVC de PHP)
* **Frontend:** [Blade Templates](https://laravel.com/docs/10.x/blade), [Tailwind CSS](https://tailwindcss.com), [Vite](https://vitejs.dev)
* **Base de Datos:** [MySQL 8.x](https://www.mysql.com/) / [MariaDB](https://mariadb.org/)
* **Utilidades:** Laravel Mail (Envío de Recibos y Entradas), DomPDF (Generación de E-Entradas en PDF)

---

## 🚀 Guía de Instalación y Configuración

Sigue estos pasos para ejecutar este proyecto localmente en tu máquina.

### Prerrequisitos
Asegúrate de tener instalado:
* **PHP >= 8.1** (con las extensiones requeridas: BCMath, Ctype, Fileinfo, JSON, Mbstring, OpenSSL, PDO, Tokenizer, XML)
* **Composer** (Gestor de Paquetes de PHP)
* **Node.js y NPM**
* **MySQL** o **MariaDB**

### Instalación Paso a Paso

1. **Clonar el Repositorio**
   ```bash
   git clone https://github.com/afifok/konser.git
   cd konser
