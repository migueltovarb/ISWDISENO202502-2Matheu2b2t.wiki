# 🔐 Bienvenido a la Wiki del Backend del **Sistema Inteligente de Control de Acceso a Edificios (SICAE)** 🏢

---

## 📌 Contexto del Proyecto

Esta wiki es el espacio oficial para la documentación del **backend del Sistema Inteligente de Control de Acceso a Edificios (SICAE)**.  
El proyecto forma parte del curso de **Diseño de Software** de la carrera de **Ingeniería de Software**, y tiene como propósito el desarrollo de una aplicación **backend moderna, segura y escalable** para la **gestión automatizada del acceso de personas** a instalaciones controladas.

SICAE busca ofrecer una solución tecnológica que **mejore la seguridad y la trazabilidad de los accesos**, mediante un sistema de **autenticación basado en credenciales digitales temporales**, en especial **códigos QR de un solo uso**, generados desde una plataforma web y validados en tiempo real al momento del ingreso.

La aplicación permitirá supervisar y registrar los movimientos dentro de un edificio, asegurando que cada intento de acceso sea validado conforme a los **roles y permisos definidos por el administrador del sistema**.  
El sistema está diseñado para adaptarse a distintos escenarios, como **instituciones educativas, empresas o entidades públicas**, garantizando confiabilidad y control.

---

## 🎯 Objetivo General

Desarrollar un **API Backend RESTful** que funcione como núcleo del **Sistema Inteligente de Control de Acceso a Edificios (SICAE)**, permitiendo:

- El **registro y administración segura de personas** (empleados, visitantes y contratistas).  
- La **gestión de credenciales temporales de acceso**, principalmente mediante **códigos QR dinámicos de un solo uso** generados por los usuarios autenticados.  
- La **validación en tiempo real** de accesos en puntos físicos del edificio mediante lectores conectados al sistema.  
- El **registro automatizado de eventos de acceso**, incluyendo hora, ubicación, resultado y motivo de autorización o denegación.  
- La **generación de reportes y métricas** que permitan monitorear la actividad de ingreso y salida.  

El backend se fundamenta en principios de **bajo acoplamiento**, **alta cohesión** y **arquitectura limpia**, asegurando un diseño orientado a la **seguridad, mantenibilidad y escalabilidad**.  
Su diseño modular permitirá futuras integraciones con sistemas biométricos, controladores de acceso físicos o aplicaciones móviles complementarias.