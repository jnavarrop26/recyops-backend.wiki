# Anexo I · Introducción

## 1. Introducción

### 1.1. Propósito

El presente documento constituye la Especificación de Requerimientos de Software (ERS) de RecyOps, la plataforma de gestión operativa para empresas de reciclaje que evolucionó a partir del proyecto SICOFAR-K. Establece los requisitos funcionales, no funcionales y las reglas de negocio que guían el desarrollo, las pruebas y el mantenimiento del sistema, e indica para cada requisito si ya está implementado.

La estructura del documento se fundamenta en el estándar ANSI/IEEE 830-1998 [(IEEE, 1998)](Anexo-I-Apendices.md#bibliografía) y en su sucesor ISO/IEC/IEEE 29148 [(ISO/IEC/IEEE, 2011)](Anexo-I-Apendices.md#bibliografía), que establecen las prácticas recomendadas para especificar requisitos de forma clara, completa, verificable y trazable. El diseño que satisface estos requisitos se describe en el Anexo II.

### 1.2. Alcance

RecyOps (anteriormente SICOFAR-K; *Sistema de control y facturación para empresas dedicadas a la recolección, compra y tratamiento de residuos sólidos plásticos en la localidad de Kennedy*) es una aplicación web multiempresa que digitaliza la operación de bodegas de reciclaje: el pesaje y registro de material recibido, su pago y recibo, el inventario por bodega y material, las entregas de material bajo convenios comerciales, los catálogos de bodegas, materiales y proveedores, las tareas del personal y los reportes operativos. Cada empresa cliente opera con sus datos aislados dentro de la misma plataforma.

Quedan fuera del alcance de esta versión: la facturación electrónica ante la DIAN, la integración directa con básculas, los portales de autoservicio para proveedores y compradores, las notificaciones por correo o SMS y la operación sin conexión. La [Sección 3.2](Anexo-I-Apendices.md#32-requerimientos-fuera-de-alcance) los detalla.

### 1.3. Descripción del Producto

#### 1.3.1. Perspectiva del Producto

RecyOps es un producto independiente compuesto por una aplicación web de una sola página (React y TypeScript) y una API REST (Spring Boot, Java 21). La identidad de los usuarios la gestiona Supabase Auth y los datos se almacenan en PostgreSQL, con un esquema de base de datos por empresa. El sistema se usa desde un navegador y no requiere instalar software en los equipos de los usuarios.

#### 1.3.2. Funciones del Producto

![Diagrama general de casos de uso](images/anexos/anexo-i-casos-de-uso-general.png)

*Figura 1: Diagrama general de casos de uso*

El diagrama corresponde a la visión inicial del producto. Las funciones que ofrece la versión actual son:

**Cuadro 3:** Funciones del producto

| **Función** | **Descripción** |
|---|---|
| Ingresos de material | Pesaje (bruto, tara, neto), precio por kilo, total, recibo imprimible, pago y seguimiento de estado |
| Inventario | Stock por bodega y material alimentado por los ingresos y las entregas; ajustes, mermas e historial de movimientos |
| Entregas y convenios | Recepción de material bajo convenio con varias líneas de material, flujo de estados, despacho y recibo PDF |
| Catálogos | Bodegas, materiales (categoría, resina, color), proveedores y convenios |
| Equipo y tareas | Registro de trabajadores, asignación de tareas y registro de avances |
| Reportes y tablero | Resumen y actividad diaria; reportes exportables a PDF y Excel |
| Seguridad y plataforma | Inicio de sesión, recuperación de contraseña, roles, consulta de logs y alta de nuevas empresas |

#### 1.3.3. Características de los usuarios

El sistema distingue tres roles, que viajan en el token de sesión emitido por Supabase Auth.

**Cuadro 4:** Perfil de Usuario: Operario de Bodega

| **Característica** | **Descripción** |
|---|---|
| Rol en el sistema | `OPERARIO` |
| Educación | Bachillerato completo o en curso |
| Experiencia | Conocimiento práctico del proceso de reciclaje y del pesaje en báscula; familiaridad limitada con tecnología |
| Competencias técnicas | Uso básico de computador, tableta o celular |
| Actividades principales | Registrar ingresos de material, consultar sus tareas, avanzarlas y registrar avances |
| Necesidades | Formularios simples con validación inmediata, cálculos automáticos de peso y valor |

**Cuadro 5:** Perfil de Usuario: Administrador de la Empresa

| **Característica** | **Descripción** |
|---|---|
| Rol en el sistema | `ADMIN` |
| Educación | Técnico, tecnólogo o profesional en áreas administrativas, ambientales o afines |
| Experiencia | Gestión operativa de bodegas y del negocio de reciclaje |
| Competencias técnicas | Manejo intermedio de sistemas de información |
| Actividades principales | Gestionar catálogos, convenios, entregas, inventario, pagos, trabajadores y tareas; generar reportes; revisar logs |
| Necesidades | Tablero operativo, alertas de stock bajo, reportes exportables, control del equipo de trabajo |

**Cuadro 6:** Perfil de Usuario: Superadministrador de la Plataforma

| **Característica** | **Descripción** |
|---|---|
| Rol en el sistema | `SUPERADMIN` |
| Educación | Profesional en ingeniería de sistemas o afines |
| Experiencia | Operación de la plataforma RecyOps |
| Competencias técnicas | Manejo avanzado de sistemas de información |
| Actividades principales | Dar de alta nuevas empresas cliente con su administrador inicial |
| Necesidades | Alta de empresas sin intervención manual en la base de datos |

Los proveedores, los compradores y los transportadores son partes interesadas del negocio, pero no son usuarios del sistema en esta versión: su información la registra el administrador.

#### 1.3.4. Limitaciones

**Cuadro 7:** Restricciones Técnicas

| **Restricciones Técnicas** |
|---|
| El sistema debe ser compatible con navegadores web modernos (versiones actuales de Chrome, Firefox, Safari y Edge) |
| El backend debe ejecutarse sobre Java 21 con Spring Boot 4.1 |
| La base de datos debe ser PostgreSQL, alojada en Supabase |
| La autenticación debe delegarse en Supabase Auth |
| El sistema no debe requerir instalación de software adicional en dispositivos cliente más allá del navegador web |
| Los pesos se registran manualmente; no hay integración con básculas digitales |

**Cuadro 8:** Restricciones Normativas

| **Restricciones Normativas** |
|---|
| El tratamiento de datos personales (cédulas, teléfonos y correos de clientes, trabajadores y proveedores) debe ajustarse a la Ley 1581 de 2012 (Habeas Data) |
| Los recibos que genera el sistema son soportes operativos y no reemplazan la factura electrónica exigida por la DIAN, que queda fuera de alcance |

**Cuadro 9:** Restricciones Operacionales

| **Restricciones Operacionales** |
|---|
| El sistema debe ser utilizable por personas con alfabetización digital básica |
| El sistema requiere conexión a internet; no opera sin conexión |
| La interfaz debe ser responsive y utilizable en computadores y tabletas |

**Cuadro 10:** Restricciones Presupuestarias

| **Restricciones Presupuestarias** |
|---|
| El desarrollo debe completarse con el equipo disponible (5 integrantes) |
| Se deben usar tecnologías de código abierto y servicios con plan gratuito o de bajo costo |
| Todas las empresas cliente deben compartir un único proyecto de Supabase para no multiplicar costos |

### Definiciones

- **Bodega**: Instalación física destinada al almacenamiento y clasificación de materiales reciclables. Puede ser propia, aliada o tercerizada.
- **Convenio**: Acuerdo comercial de compra, venta, intercambio o servicio con un proveedor, con vigencia y valor.
- **Empresa**: Cliente de la plataforma. Sus datos viven aislados en su propio esquema de base de datos.
- **Entrega**: Recepción de material bajo un convenio, compuesta por una o varias líneas de material, que se procesa y se despacha.
- **Ingreso**: Registro de material que un cliente o reciclador trae a la báscula, con su pesaje, valor y pago.
- **Línea de inventario**: Existencias de un material en una bodega, con stock mínimo y máximo.
- **Merma**: Pérdida de peso de material almacenado o procesado, que se descuenta del inventario con un motivo.
- **Movimiento**: Registro inmutable de un cambio de stock: entrada, salida, ajuste o merma.
- **Peso bruto**: Peso total del material, incluyendo impurezas y el contenedor o embalaje.
- **Peso neto**: Peso real del material útil: $\text{Peso Neto} = \max(0,\ \text{Peso Bruto} - \text{Tara})$.
- **Proveedor**: Persona natural o jurídica con la que la empresa mantiene convenios.
- **Stock**: Cantidad de material disponible en una línea de inventario.
- **Tara**: Peso del contenedor, embalaje o impurezas que se resta del peso bruto.
- **Tarea**: Trabajo asignado a un trabajador, con prioridad, fecha límite, estado y avances.
- **Umbral de merma**: Porcentaje máximo aceptable de pérdida, definido por material.

### 1.4. Referencias

**Cuadro 11:** Referencias

| **Título del Documento** | **Referencia** |
|---|---|
| IEEE Std 830-1998 | IEEE [(IEEE, 1998)](Anexo-I-Apendices.md#bibliografía) |
| ISO/IEC/IEEE 29148 - 2011 | ISO/IEC/IEEE [(ISO/IEC/IEEE, 2011)](Anexo-I-Apendices.md#bibliografía) |
| Anexo II - Diseño del Sistema | Equipo de Desarrollo |
| ADR-001: Flyway para las migraciones multi-tenant | Repositorio del proyecto [(Equipo RecyOps, 2026a)](Anexo-I-Apendices.md#bibliografía) |
| ADR-002: Endurecimiento de seguridad y confiabilidad | Repositorio del proyecto [(Equipo RecyOps, 2026b)](Anexo-I-Apendices.md#bibliografía) |
| Ley 1581 de 2012 | Congreso de la República de Colombia |

### 1.5. Personal Involucrado

En este punto se especifica al personal que estará en el seguimiento y elaboración del documento.

| **Nombre** | Jose Navarro |
|---|---|
| **Rol** | Analista, diseñador y programador |
| **Categoría Profesional** | Estudiante Ingeniería de Sistemas |
| **Responsabilidad** | Análisis de información, diseño y programación de RecyOps |
| **Información de contacto** | jnavarrop@ucentral.edu.co |

| **Nombre** | Julian Castellanos |
|---|---|
| **Rol** | Analista, diseñador y programador |
| **Categoría Profesional** | Estudiante Ingeniería de Sistemas |
| **Responsabilidad** | Análisis de información, diseño y programación de RecyOps |
| **Información de contacto** |  |

| **Nombre** | Kevin Lopez |
|---|---|
| **Rol** | Analista, diseñador y programador |
| **Categoría Profesional** | Estudiante Ingeniería de Sistemas |
| **Responsabilidad** | Análisis de información, diseño y programación de RecyOps |
| **Información de contacto** |  |

| **Nombre** | Nicolas Cruz |
|---|---|
| **Rol** | Analista, diseñador y programador |
| **Categoría Profesional** | Estudiante Ingeniería de Sistemas |
| **Responsabilidad** | Análisis de información, diseño y programación de RecyOps |
| **Información de contacto** |  |

| **Nombre** | Baldwin J. Palencia Serrano |
|---|---|
| **Rol** | Analista, diseñador y programador |
| **Categoría Profesional** | Estudiante Ingeniería de Sistemas |
| **Responsabilidad** | Análisis de información, diseño y programación de RecyOps |
| **Información de contacto** |  |

---

[← Anterior](Anexo-I-Requerimientos.md) · [Índice del anexo](Anexo-I-Requerimientos.md) · [Siguiente →](Anexo-I-Requisitos-Funcionales.md)
