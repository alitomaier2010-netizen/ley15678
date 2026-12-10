# **Manual del Usuario — Simulador Ley 15.678**

**Proyecto:** Conciencia digital, algoritmos y marco legal — Ley 15.678 (Actividad 10)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Autor:** Maier, Alexis

**Versión:** v1.0.0 | **Fecha:** 29/11/2026

## **Control de versiones**

| Versión | Fecha | Descripción |
| **v1.0.0** | 29/11/2026 | Emisión de la guía inicial del usuario para el simulador en consola. |

## **1. Requisitos mínimos del sistema**

- **Sistema Operativo:** Windows 10 o Windows 11 (64-bit).
- **Consola:** Windows PowerShell o Símbolo del sistema (CMD).
- **Runtime:** Python 3 instalado (comando `py` o `python`).
- **Espacio en disco:** 10 MB disponibles.

## **2. Guía paso a paso de ejecución**

### **Paso 1: Apertura de la terminal**
Abra la carpeta del proyecto `ley15678` y abra PowerShell en esa ubicación.

### **Paso 2: Ejecución**
`py src/ley_celulares.py`

### **Paso 3: Interpretación de resultados**
El programa evalúa tres casos de prueba y muestra el resultado normativo:
- **Caso A:** autorización docente con fin pedagógico → acceso permitido (solo para estudiar).
- **Caso B:** emergencia familiar validada → canalización institucional (preceptoría/dirección).
- **Caso C:** sin autorización ni emergencia → restricción Ley 15.678 (celular guardado).

## **3. Resolución de problemas frecuentes (FAQ)**

### **1. "py/python no se reconoce como un comando".**
- **Causa:** Python no está instalado o no está en el PATH.
- **Solución:** Instale Python 3 desde python.org y marque "Add Python to PATH".

### **2. El programa no muestra tildes correctamente.**
- **Causa:** Codificación de consola.
- **Solución:** Ejecute en PowerShell/Windows Terminal; el script usa UTF-8.

## **4. Referencias**
- Dirección General de Cultura y Educación de la Provincia de Buenos Aires. (2025). Ley 15.678: Uso de dispositivos digitales en escuelas bonaerenses. https://abc.gob.ar/
- Python Software Foundation. (2026). The Python tutorial. https://docs.python.org/3/tutorial/
- Maier, A. (2026). Actividad 10: Ley 15.678 — Simulador normativo (v3.0.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/ley15678
- Maier, A. (2026). Actividad 10: Ley 15.678 — Simulador normativo (v3.0.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/ley15678
