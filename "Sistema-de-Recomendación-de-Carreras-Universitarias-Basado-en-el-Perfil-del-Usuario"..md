# Wiki del Proyecto: Sistema de Recomendación de Carreras Universitarias Basado en el Perfil del Usuario

Este espacio documenta de manera integral el desarrollo del **Sistema de Recomendación de Carreras Universitarias Basado en el Perfil del Usuario**, proyecto académico desarrollado como parte del curso SI889 en la Universidad Privada de Tacna. Aquí encontrarás la descripción completa del sistema, su planificación, fases de desarrollo, tecnologías utilizadas, pruebas realizadas y lineamientos de arquitectura.

---

## Tabla de Contenido

1. [Descripción del Proyecto](#1-descripción-del-proyecto)  
2. [Objetivos](#2-objetivos)  
3. [Roadmap de Desarrollo](#3-roadmap-de-desarrollo)  
4. [Arquitectura del Sistema](#4-arquitectura-del-sistema)  
5. [Estrategia de Pruebas](#5-estrategia-de-pruebas)  
6. [Tecnologías Utilizadas](#6-tecnologías-utilizadas)  
7. [Documentos del Proyecto](#7-documentos-del-proyecto)  
8. [Equipo de Trabajo](#8-equipo-de-trabajo)  

---

## 1. Descripción del Proyecto

El sistema está orientado a brindar orientación académica y vocacional a estudiantes próximos a elegir una carrera universitaria. Mediante un cuestionario personalizado que evalúa intereses, habilidades y preferencias, el sistema genera recomendaciones de carreras alineadas al perfil del usuario.

Este proyecto se enfoca en la creación de una plataforma accesible y sencilla, utilizando tecnologías web modernas y mecanismos de recomendación basados en reglas y perfiles.

---

## 2. Objetivos

**Objetivo General**  
Desarrollar un sistema web que recomiende carreras universitarias en función de los intereses, habilidades y características personales del usuario.

**Objetivos Específicos**

- Implementar una interfaz clara y amigable para los usuarios.  
- Diseñar un cuestionario vocacional estructurado.  
- Desarrollar un algoritmo de recomendación basado en reglas.  
- Mostrar los resultados personalizados y permitir su descarga en PDF.  
- Ofrecer una experiencia funcional y accesible desde múltiples dispositivos.  

---

## 3. Roadmap de Desarrollo

### Fase 1: Análisis y Planificación
- Identificación del problema  
- Justificación del sistema  
- Recolección de requerimientos  
- Elaboración de documentos: Documento de Visión y SRS

### Fase 2: Diseño
- Diseño de arquitectura basada en el patrón MVC  
- Diagramación de Casos de Uso, Clases y Secuencia  
- Creación de prototipos de interfaz  
- Redacción del Documento de Arquitectura SAD

### Fase 3: Implementación Backend
- Creación de base de datos en SQL Server  
- Implementación de modelos y controladores en C#  
- Programación del motor de recomendación  
- Gestión de usuarios y autenticación

### Fase 4: Desarrollo Frontend
- Formulario para ingreso de datos y cuestionario  
- Resultados gráficos y recomendaciones  
- Diseño responsive con Bootstrap 5  
- Módulo de exportación de resultados en PDF

### Fase 5: Pruebas
- Pruebas unitarias a nivel de lógica y datos  
- Pruebas funcionales de flujo completo  
- Pruebas de integración y validación del motor de recomendaciones  
- Pruebas de aceptación con usuarios de prueba

### Fase 6: Despliegue y Documentación
- Publicación del sistema en hosting gratuito (somee.com)  
- Elaboración de manuales y guía de usuario  
- Evaluación de mejoras para futuras versiones

---

## 4. Arquitectura del Sistema

El sistema está desarrollado bajo el patrón MVC (Modelo-Vista-Controlador), con separación clara entre lógica de negocio, presentación y datos. La base de datos en SQL Server estructura la información de usuarios, preguntas, respuestas y carreras.

**Componentes del Sistema:**

- Controladores para flujo de usuarios y recomendaciones  
- Vistas Razor para interfaces interactivas  
- Modelos de datos con Entity Framework  
- Lógica de recomendación basada en ponderaciones y condiciones  
- Exportador de resultados en formato PDF  

---

## 5. Estrategia de Pruebas

Se aplicó una estrategia de pruebas para garantizar calidad y funcionalidad:

- **Pruebas unitarias:** Validación de métodos individuales del motor de recomendación y servicios auxiliares.  
- **Pruebas funcionales:** Revisión de cada flujo del sistema (registro, cuestionario, recomendaciones).  
- **Pruebas de integración:** Validación de interacción entre módulos frontend y backend.  
- **Pruebas de aceptación:** Realizadas con estudiantes usuarios para validar usabilidad y claridad de resultados.  
- **Revisión de rendimiento:** Evaluación de tiempos de respuesta y consumo de recursos.

---

## 6. Tecnologías Utilizadas

- **Lenguaje Backend:** C# (.NET Framework)  
- **Framework:** ASP.NET MVC  
- **Base de Datos:** SQL Server  
- **ORM:** Entity Framework  
- **Frontend:** Razor Pages + Bootstrap 5  
- **PDF:** iTextSharp para exportación  
- **Hosting:** somee.com  

---

## 7. Documentos del Proyecto

Los documentos desarrollados a lo largo del proyecto incluyen:

- Documento de Visión  
- Especificación de Requisitos de Software (SRS)  
- Documento de Arquitectura del Sistema (SAD)  
- Diagramas de casos de uso, clases y secuencia (en formato Mermaid)  
- Casos de prueba detallados  
- Manual de usuario (en elaboración)  
- Presentaciones y prototipos  

Todos los archivos están organizados en la carpeta `/docs` del repositorio principal.

---

## 8. Equipo de Trabajo

Este proyecto fue desarrollado por los siguientes estudiantes de la Universidad Privada de Tacna:

- Cespedes Medina, Christian Alexander
- CCalli Chata, Joel Robert
