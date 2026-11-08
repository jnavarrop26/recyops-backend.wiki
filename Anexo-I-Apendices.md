# Anexo I · Apéndices y bibliografía

## 3. Apéndices

### 3.1. Suposiciones y dependencias

- Se asume que cada empresa tiene conexión a internet estable en sus bodegas.
- El sistema depende de la disponibilidad de Supabase (base de datos e identidad).
- Los pesos se toman de la báscula y los digita el operario; la exactitud de la báscula es responsabilidad de la empresa.
- Los respaldos de la base de datos dependen del plan contratado con el proveedor.

### 3.2. Requerimientos fuera de alcance

Los siguientes requerimientos de la versión 1.0 no forman parte de la versión actual. Se conservan como trabajo futuro:

**Cuadro 37:** Requerimientos fuera de alcance

| **Requerimiento** | **Situación** |
|---|---|
| Facturación electrónica DIAN | No implementada; el sistema emite recibos operativos |
| Lotes y etapas de procesamiento con merma por etapa | Reemplazado por entregas con estados y mermas registradas en inventario |
| Alertas de merma y notificaciones por correo o SMS | No implementadas |
| Integración con básculas (serial o USB) | No implementada |
| Portales de proveedores y compradores | No implementados |
| Operación sin conexión | No implementada |
| Documentación de la API con OpenAPI | No implementada |
| Clasificación de material con un servicio de IA en Python | En análisis |
| Indicadores de negocio (KPI) avanzados | En análisis |

### 3.3. Acrónimos y Abreviaturas

- **ADR**: Architecture Decision Record (Registro de Decisión de Arquitectura).
- **API**: Application Programming Interface (Interfaz de Programación de Aplicaciones).
- **DTO**: Data Transfer Object (Objeto de Transferencia de Datos).
- **JPA**: Jakarta Persistence API.
- **JSON**: JavaScript Object Notation.
- **JWT**: JSON Web Token.
- **NIT**: Número de Identificación Tributaria.
- **ORM**: Object-Relational Mapping (Mapeo Objeto-Relacional).
- **RBAC**: Role-Based Access Control (Control de Acceso Basado en Roles).
- **REST**: Representational State Transfer.
- **RecyOps**: Plataforma de gestión operativa para empresas de reciclaje (anteriormente SICOFAR-K).
- **SUS**: System Usability Scale.
- **UI/UX**: User Interface / User Experience (Interfaz de Usuario / Experiencia de Usuario).

### 3.4. Unidades de Medida

- **kg**: Kilogramo.
- **t**: Tonelada.
- **un**: Unidad.

## Bibliografía

- Equipo RecyOps. (2026a). *ADR-001: Flyway para las migraciones multi-tenant*.
- Equipo RecyOps. (2026b). *ADR-002: Endurecimiento de seguridad y confiabilidad*.
- IEEE. (1998). *IEEE Recommended Practice for Software Requirements Specifications (IEEE Std 830-1998)* (inf. téc.). Institute of Electrical and Electronics Engineers. https://doi.org/10.1109/IEEESTD.1998.88286
- ISO/IEC/IEEE. (2011). *Systems and software engineering – Life cycle processes – Requirements engineering (ISO/IEC/IEEE 29148:2011)* (inf. téc.). International Organization for Standardization. https://doi.org/10.1109/IEEESTD.2011.6146379

---

[← Anterior](Anexo-I-Requisitos-No-Funcionales.md) · [Índice del anexo](Anexo-I-Requerimientos.md)
