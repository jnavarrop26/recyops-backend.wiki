# Anexo · Diagramas de software

Diagramas de software de RecyOps: recorrido de una petición, arquitectura de despliegue y casos de uso. Se basan en el [Anexo I](Anexo-I-Requerimientos.md) y en el [Anexo II](Anexo-II-Diseno-del-Sistema.md).

Documento original: [PDF de los diagramas](archivos/diagramas-software.pdf).

> Nota: el documento fuente dibuja estos diagramas en TikZ, que no tiene equivalente en Mermaid sin perder su maquetación. Por eso se incluyen como imagen, renderizada a partir del PDF original.

## Diagrama de recorrido del software

![Diagrama de recorrido de una petición en RecyOps: registro de un ingreso de material](images/anexos/anexo-diagramas-recorrido-peticion.png)

*Figura 1: Diagrama de recorrido de una petición en RecyOps: registro de un ingreso de material (RF01). Nota. Las flechas rojas son la petición y las azules la respuesta. La línea discontinua es la consulta de las llaves públicas, que la API guarda en caché. 14 pasos: 3 operaciones, 4 transportes, 5 inspecciones y 2 almacenamientos. Basado en el diagrama de secuencia `seq-peticion` del Anexo II. Elaboración propia.*

## Arquitectura (despliegue)

![Diagrama de arquitectura de RecyOps en vista de despliegue UML](images/anexos/anexo-diagramas-arquitectura-despliegue.png)

*Figura 2: Diagrama de arquitectura (vista de despliegue UML) de RecyOps operado por una sola persona. Nota. Las cajas 3D son nodos de despliegue y las líneas discontinuas son despliegue y monitoreo. Precios de lista de octubre de 2026, sin IVA. El entorno de pruebas usa los planes gratuitos de Render y Supabase. Basado en el Anexo II (contexto, componentes y ADR). Elaboración propia.*

## Casos de uso

![Diagrama de casos de uso de RecyOps](images/anexos/anexo-diagramas-casos-de-uso.png)

*Figura 3: Diagrama de casos de uso de RecyOps. Nota. Notación UML 2.5. Registrar un ingreso incluye la actualización del inventario, y el pago extiende el ingreso. El alta de empresa y la gestión de trabajadores también llaman a la API de administración de Supabase Auth. Requerimientos RF01 a RF14 del Anexo I. Elaboración propia.*

---

Ver también: [Anexo I](Anexo-I-Requerimientos.md) · [Anexo II](Anexo-II-Diseno-del-Sistema.md)
