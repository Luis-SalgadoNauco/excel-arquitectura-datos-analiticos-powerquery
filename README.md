# Maestro de Laboratorio – Arquitectura de Datos en Excel con Power Query (2026)

## 📌 Descripción general
Este proyecto corresponde al rediseño del archivo maestro de resultados de un laboratorio,
el cual consolida información proveniente de múltiples procesos analíticos.

El objetivo principal fue **mejorar el rendimiento, la estabilidad y el control operativo**
de un sistema Excel que originalmente dependía de fórmulas entre múltiples archivos
alojados en SharePoint (Teams), lo que generaba lentitud, bloqueos y errores humanos.

---

## 🚨 Problema original

- Archivo maestro conectado a más de 10 libros secundarios
- Uso intensivo de fórmulas (`BUSCARX`, referencias externas)
- Archivos alojados en SharePoint (latencia alta)
- Más de 15.000 filas (crecimiento anual constante)
- Errores por:
  - muestras canceladas
  - edición simultánea
  - Falta de actualización entre libros
- Apertura lenta y bloqueos frecuentes

---

## 🎯 Objetivos del rediseño

- Eliminar dependencias entre múltiples archivos Excel
- Centralizar el control de muestras en un solo archivo
- Separar ingreso manual de procesamiento automático
- Reducir errores operativos
- Diseñar un flujo entendible para usuarios no técnicos
- Mantener compatibilidad con Microsoft Teams / SharePoint

---

## 🧱 Arquitectura propuesta

El sistema se rediseñó usando **Power Query como motor de transformación**, manteniendo
Excel como interfaz de operación.

### Principios clave
- Power Query solo transforma datos (no se editan resultados)
- El usuario solo copia/pega información
- No se requiere conocimiento de Power Query para operar
- Actualización manual controlada (1–2 veces por semana)

---

## 📄 Estructura del archivo

### Archivo principal
**Maestro_Laboratorio_2026.xlsx**

### Hojas del libro

| Hoja | Rol |
|----|----|
| Entrada_Sistema | Ingreso manual de datos desde el sistema |
| Control_Estado | Control manual de muestras inactivas |
| Muestras | Resultado consolidado generado por Power Query |
| README (opcional) | Instrucciones internas |

---

## 🔄 Flujo de operación

1. Copiar y pegar datos en `Entrada_Sistema`
2. Registrar excepciones (muestras canceladas) en `Control_Estado`
3. Desproteger hoja `Muestras`
4. Ejecutar **Actualizar todo**
5. Revisar resultados
6. Proteger nuevamente la hoja

---

## 🧠 Lógica implementada

- Relleno automático de folios
- Normalización de columnas
- Generación de columnas técnicas:
  - Año
  - Tipo de muestra
  - Estado
- Merge con tabla de control manual
- Prioridad del estado manual sobre el estado automático

---

## 🔐 Control de errores

- Separación clara entre:
  - ingreso de datos
  - procesamiento
  - resultados
- Protección selectiva de hojas
- Eliminación de fórmulas volátiles
- Flujo de actualización controlado por el usuario responsable

---

## ⚙️ Herramientas utilizadas

- Microsoft Excel
- Power Query
- SharePoint / Microsoft Teams

---

## 📈 Resultados obtenidos

- Apertura del archivo significativamente más rápida
- Eliminación de vínculos externos entre libros
- Reducción de errores por edición manual
- Mayor claridad operativa
- Escalabilidad anual sin rediseño

---

## 🧩 Aprendizajes clave

- Power Query requiere control sobre hojas destino
- Proteger la estructura del libro bloquea actualizaciones
- La simplicidad operativa es más valiosa que la automatización excesiva
- Diseñar para el usuario final es tan importante como la solución técnica

---

## 📦 Alcance del repositorio

Este repositorio documenta:
- El diseño de la arquitectura
- La lógica de transformación de datos
- Las decisiones técnicas y operativas
- Buenas prácticas aplicadas en Excel + Power Query

⚠️ Los archivos de trabajo reales no se incluyen por contener información sensible.

---

## 📎 Notas finales

Este proyecto fue diseñado con foco en un entorno real de laboratorio,
donde la estabilidad, trazabilidad y facilidad de uso son prioritarias.

El diseño es extensible a futuros años sin modificar la arquitectura base.

---

## 👤 Autor

**Luis Salgado Nauco**  
Arquitectura de datos · Excel · Power Query  
Proyecto desarrollado como iniciativa de mejora operativa y portafolio profesional.
