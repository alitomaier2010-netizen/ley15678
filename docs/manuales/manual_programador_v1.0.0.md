# **Manual Técnico del Programador — Simulador Ley 15.678**

**Proyecto:** Conciencia digital, algoritmos y marco legal — Ley 15.678 (Actividad 10)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Docente:** Mansilla Muñoz York Elías

**Autor / Grupo:** Maier, Alexis

**Fecha:** 29/11/2026 | **Versión:** v1.0.0

## **Control de versiones y changelog**

| Versión | Fecha | Autor | Descripción de cambios |
| **v1.0.0** | 29/11/2026 | Alexis Maier | Versión inicial: filtro de decisiones if/elif/else sobre Ley 15.678. |

## **1. Arquitectura del sistema y entorno de desarrollo**

### **Requisitos del entorno**
- **Runtime:** Python 3 (sin librerías externas).
- **IDE recomendado:** Visual Studio Code.
- **Shell:** Windows PowerShell.

### **Estructura de directorios del repositorio**
- `src/ley_celulares.py` — script principal del simulador.
- `docs/` — informe y manuales.
- `capturas/` — evidencias de ejecución.
- `.github/workflows/mirror-gitlab.yml` — espejo automático a GitLab.

## **2. Lógica del programa (src/ley_celulares.py)**

El script modela el contexto con variables booleanas (`autorizacion_docente`, `emergencia_familiar`) y la función `evaluar_uso()` aplica la estructura condicional:
1. `if autorizacion_docente == True` → acceso permitido únicamente con fin pedagógico.
2. `elif emergencia_familiar == True` → canalización institucional (preceptoría/dirección).
3. `else` → restricción de la Ley 15.678: el celular permanece guardado.

El programa ejecuta tres casos de prueba para verificar cada rama.

## **3. Instrucciones de ejecución y depuración**

`py src/ley_celulares.py`

**Diagnóstico de errores frecuentes:**
- `py/python no se reconoce`: instalar Python 3 y agregar al PATH.
- Error de codificación: guardar el `.py` en UTF-8.

## **4. Referencias**
- Dirección General de Cultura y Educación de la Provincia de Buenos Aires. (2025). Ley 15.678: Uso de dispositivos digitales en escuelas bonaerenses. https://abc.gob.ar/
- Python Software Foundation. (2026). The Python tutorial. https://docs.python.org/3/tutorial/
- Maier, A. (2026). Actividad 10: Ley 15.678 — Simulador normativo (v3.0.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/ley15678
- Maier, A. (2026). Actividad 10: Ley 15.678 — Simulador normativo (v3.0.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/ley15678
