<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wiki - Sistema de Control de Acceso</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary: #64748b;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --light: #f8fafc;
            --dark: #1e293b;
            --gray: #94a3b8;
            --border-radius: 8px;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f1f5f9;
            color: var(--dark);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            padding: 2rem 0;
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
        }

        header::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" preserveAspectRatio="none"><path d="M0,0 L100,0 L100,100 Z" fill="rgba(255,255,255,0.1)"/></svg>');
            background-size: cover;
        }

        .header-content {
            position: relative;
            z-index: 1;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            font-size: 2.5rem;
        }

        .logo-text {
            font-size: 1.8rem;
            font-weight: 700;
        }

        .tagline {
            font-size: 1rem;
            opacity: 0.9;
            margin-top: 5px;
        }

        /* Navigation */
        nav {
            background-color: white;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            position: relative;
        }

        .nav-links a {
            display: block;
            padding: 1rem 1.5rem;
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: var(--transition);
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a.active {
            color: var(--primary);
            border-bottom: 3px solid var(--primary);
        }

        /* Main Content */
        main {
            padding: 2rem 0;
        }

        .hero {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: var(--shadow);
            border-left: 4px solid var(--primary);
        }

        .hero h1 {
            color: var(--primary);
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .hero p {
            color: var(--secondary);
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .card {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }

        .card-header {
            display: flex;
            align-items: center;
            margin-bottom: 1rem;
            padding-bottom: 0.75rem;
            border-bottom: 1px solid #e2e8f0;
        }

        .card-icon {
            font-size: 1.5rem;
            margin-right: 10px;
            color: var(--primary);
        }

        .card-title {
            font-size: 1.25rem;
            font-weight: 600;
            color: var(--dark);
        }

        /* Table Styles */
        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 1rem 0;
        }

        th, td {
            padding: 0.75rem 1rem;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }

        th {
            background-color: #f8fafc;
            font-weight: 600;
            color: var(--dark);
        }

        tr:hover {
            background-color: #f8fafc;
        }

        .priority-must {
            background-color: #fef2f2;
            color: var(--danger);
            padding: 0.25rem 0.5rem;
            border-radius: 4px;
            font-weight: 600;
            font-size: 0.85rem;
        }

        .priority-should {
            background-color: #fffbeb;
            color: var(--warning);
            padding: 0.25rem 0.5rem;
            border-radius: 4px;
            font-weight: 600;
            font-size: 0.85rem;
        }

        .priority-could {
            background-color: #f0f9ff;
            color: var(--primary);
            padding: 0.25rem 0.5rem;
            border-radius: 4px;
            font-weight: 600;
            font-size: 0.85rem;
        }

        /* Status Badges */
        .status-badge {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .status-active {
            background-color: #d1fae5;
            color: #065f46;
        }

        .status-inactive {
            background-color: #fee2e2;
            color: #991b1b;
        }

        .status-pending {
            background-color: #fef3c7;
            color: #92400e;
        }

        /* Tech Stack */
        .tech-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1rem;
            margin-top: 1rem;
        }

        .tech-item {
            background-color: #f8fafc;
            border-radius: var(--border-radius);
            padding: 1rem;
            text-align: center;
            transition: var(--transition);
        }

        .tech-item:hover {
            background-color: #e2e8f0;
        }

        .tech-icon {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            color: var(--primary);
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 2rem 0;
            margin-top: 2rem;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .footer-info p {
            margin-bottom: 0.5rem;
        }

        .footer-status {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .status-indicator {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background-color: var(--success);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.5; }
            100% { opacity: 1; }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .header-content {
                flex-direction: column;
                text-align: center;
                gap: 1rem;
            }
            
            .footer-content {
                flex-direction: column;
                gap: 1rem;
                text-align: center;
            }
            
            .tech-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">🏢</div>
                    <div>
                        <div class="logo-text">SmartAccessControl</div>
                        <div class="tagline">Sistema de Control de Acceso para Edificios</div>
                    </div>
                </div>
                <div class="status-badge status-active">En Desarrollo</div>
            </div>
        </div>
    </header>

    <nav>
        <div class="container nav-container">
            <ul class="nav-links">
                <li><a href="#" class="active">Inicio</a></li>
                <li><a href="#">Documentación</a></li>
                <li><a href="#">Historias de Usuario</a></li>
                <li><a href="#">Tecnologías</a></li>
                <li><a href="#">API</a></li>
                <li><a href="#">Contacto</a></li>
            </ul>
        </div>
    </nav>

    <main class="container">
        <section class="hero">
            <h1>🔐 Bienvenido a la Wiki del Sistema de Control de Acceso</h1>
            <p>Esta wiki es el espacio oficial para la documentación del <strong>Sistema de Control de Acceso para Edificios (SmartAccessControl)</strong>. El proyecto se desarrolla como parte de un ejercicio académico de <strong>Ingeniería de Software</strong>, con el propósito de construir una aplicación <strong>orientada a objetos, modular, segura y escalable</strong> que gestione el ingreso y salida de personas en un edificio de manera automatizada.</p>
            <p>El sistema busca optimizar los procesos de <strong>seguridad y control</strong>, garantizando la trazabilidad de cada evento de acceso mediante tarjetas, códigos o identificación biométrica.</p>
        </section>

        <section class="card">
            <div class="card-header">
                <div class="card-icon">🎯</div>
                <h2 class="card-title">Objetivo General</h2>
            </div>
            <p>Desarrollar un <strong>Sistema de Control de Acceso</strong> que permita:</p>
            <ul style="margin: 1rem 0; padding-left: 1.5rem;">
                <li>🔐 <strong>Registrar y autenticar usuarios</strong> (residentes, visitantes y personal de seguridad)</li>
                <li>🚪 <strong>Controlar accesos</strong> mediante diferentes métodos de validación</li>
                <li>🕒 <strong>Registrar eventos de entrada y salida</strong> en tiempo real</li>
                <li>🧩 <strong>Administrar dispositivos de acceso</strong> como lectores, cámaras o cerraduras electrónicas</li>
                <li>📊 <strong>Generar reportes y auditorías</strong> sobre la actividad del sistema</li>
            </ul>
            <p>El proyecto se desarrolla bajo principios de <strong>bajo acoplamiento, alta cohesión y buenas prácticas de diseño de software</strong>, asegurando una arquitectura <strong>limpia, mantenible y escalable</strong> para futuras versiones.</p>
        </section>

        <section class="card">
            <div class="card-header">
                <div class="card-icon">🧠</div>
                <h2 class="card-title">Historias de Usuario</h2>
            </div>
            
            <h3 style="margin: 1.5rem 0 1rem 0; color: var(--primary);">Módulo 1: Autenticación y Gestión de Usuarios</h3>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Historia de Usuario</th>
                            <th>Descripción</th>
                            <th>Criterios de Aceptación</th>
                            <th>Prioridad</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>HU001</td>
                            <td><strong>Registro de usuario</strong></td>
                            <td>Como <strong>nuevo usuario</strong>, quiero registrarme con mi nombre, documento, correo y contraseña, para poder acceder al sistema de control de acceso.</td>
                            <td>
                                <ul>
                                    <li>El sistema debe mostrar un formulario con los campos: Nombre completo, Documento, Correo electrónico y Contraseña</li>
                                    <li>El correo y el documento deben ser únicos</li>
                                    <li>Si los datos son válidos, el sistema debe crear la cuenta y mostrar un mensaje de confirmación</li>
                                    <li>Si ocurre un error, se debe mostrar un mensaje descriptivo</li>
                                </ul>
                            </td>
                            <td><span class="priority-must">Must Have</span></td>
                        </tr>
                        <tr>
                            <td>HU002</td>
                            <td><strong>Inicio de sesión</strong></td>
                            <td>Como <strong>usuario registrado</strong>, quiero iniciar sesión con mis credenciales, para acceder a mis permisos y funcionalidades del sistema.</td>
                            <td>
                                <ul>
                                    <li>El sistema debe permitir autenticarse mediante correo y contraseña</li>
                                    <li>Si las credenciales son válidas, se redirige al panel principal</li>
                                    <li>Si son incorrectas, se muestra el mensaje: "Credenciales inválidas. Intenta nuevamente."</li>
                                    <li>La sesión debe permanecer activa hasta cerrar sesión</li>
                                </ul>
                            </td>
                            <td><span class="priority-must">Must Have</span></td>
                        </tr>
                        <!-- Más filas de la tabla... -->
                    </tbody>
                </table>
            </div>

            <h3 style="margin: 1.5rem 0 1rem 0; color: var(--primary);">Módulo 2: Control de Accesos y Registro de Entradas/Salidas</h3>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Historia de Usuario</th>
                            <th>Descripción</th>
                            <th>Criterios de Aceptación</th>
                            <th>Prioridad</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>HU005</td>
                            <td><strong>Registrar ingreso</strong></td>
                            <td>Como <strong>residente o visitante autorizado</strong>, quiero registrar mi entrada al edificio, para que el sistema guarde el evento de acceso.</td>
                            <td>
                                <ul>
                                    <li>El sistema debe validar la identidad del usuario mediante tarjeta, código o huella</li>
                                    <li>Si la validación es exitosa, el sistema registra fecha, hora y puerta de acceso</li>
                                    <li>Si no tiene permiso, debe mostrar "Acceso denegado"</li>
                                </ul>
                            </td>
                            <td><span class="priority-must">Must Have</span></td>
                        </tr>
                        <!-- Más filas de la tabla... -->
                    </tbody>
                </table>
            </div>
        </section>

        <section class="card">
            <div class="card-header">
                <div class="card-icon">🛠</div>
                <h2 class="card-title">Alcance y Funcionalidades Clave</h2>
            </div>
            <p>El sistema ofrecerá soporte para las siguientes operaciones:</p>
            <ul style="margin: 1rem 0; padding-left: 1.5rem;">
                <li><strong>Gestión de Usuarios y Roles:</strong> registro, autenticación segura (residentes, visitantes, guardias, administradores) y administración de permisos</li>
                <li><strong>Control de Accesos:</strong> validación por <strong>tarjeta/código/biometría</strong>, autorización por zona/horario y <strong>registro de entradas/salidas</strong></li>
                <li><strong>Administración de Dispositivos y Zonas:</strong> alta/edición/estado de lectores, cerraduras, cámaras y asignación a zonas</li>
                <li><strong>Monitoreo y Alertas:</strong> panel de eventos en tiempo real e intentos fallidos (acceso denegado)</li>
                <li><strong>Reportes y Auditoría:</strong> exportación CSV/PDF por fecha, usuario, zona e intentos fallidos</li>
                <li><strong>Seguridad y Autenticación:</strong> <strong>JWT</strong> para sesiones seguras y políticas de contraseña</li>
            </ul>
            <blockquote style="border-left: 4px solid var(--primary); padding-left: 1rem; margin: 1.5rem 0; font-style: italic; color: var(--secondary);">
                Todas las funcionalidades se expondrán como <strong>API REST</strong> usando métodos <strong>GET, POST, PUT, DELETE</strong>, probadas con <strong>Postman</strong>.
            </blockquote>
        </section>

        <section class="card">
            <div class="card-header">
                <div class="card-icon">💻</div>
                <h2 class="card-title">Tecnologías y Arquitectura</h2>
            </div>
            
            <h3 style="margin: 1.5rem 0 1rem 0; color: var(--primary);">Stack técnico (backend):</h3>
            <div class="tech-grid">
                <div class="tech-item">
                    <div class="tech-icon">☕</div>
                    <div><strong>Java 17</strong></div>
                </div>
                <div class="tech-item">
                    <div class="tech-icon">🌱</div>
                    <div><strong>Spring Boot</strong></div>
                </div>
                <div class="tech-item">
                    <div class="tech-icon">📦</div>
                    <div><strong>Maven</strong></div>
                </div>
                <div class="tech-item">
                    <div class="tech-icon">🐘</div>
                    <div><strong>PostgreSQL</strong></div>
                </div>
                <div class="tech-item">
                    <div class="tech-icon">🔐</div>
                    <div><strong>JWT</strong></div>
                </div>
                <div class="tech-item">
                    <div class="tech-icon">🧪</div>
                    <div><strong>JUnit 5</strong></div>
                </div>
                <div class="tech-item">
                    <div class="tech-icon">🚢</div>
                    <div><strong>Docker</strong></div>
                </div>
            </div>

            <h3 style="margin: 1.5rem 0 1rem 0; color: var(--primary);">Arquitectura en capas:</h3>
            <ul style="margin: 1rem 0; padding-left: 1.5rem;">
                <li><strong>API (Controller):</strong> endpoints REST</li>
                <li><strong>Servicio (Domain/Use Cases):</strong> reglas de negocio y validaciones (bajo acoplamiento, alta cohesión)</li>
                <li><strong>Persistencia (Repository):</strong> acceso a datos vía JPA</li>
                <li><strong>Infraestructura:</strong> mapeos, seguridad, configuración</li>
            </ul>
        </section>

        <section class="card">
            <div class="card-header">
                <div class="card-icon">🚧</div>
                <h2 class="card-title">Estado Actual</h2>
            </div>
            <ul style="margin: 1rem 0; padding-left: 1.5rem;">
                <li>📌 <strong>Análisis y modelo UML</strong> definidos (actores, casos de uso, clases y componentes)</li>
                <li>🔧 Implementación inicial de <strong>endpoints de autenticación</strong> y <strong>registro de eventos de acceso</strong></li>
                <li>🧪 Colección de <strong>Postman</strong> en progreso para pruebas de API</li>
                <li>📈 Próximo: módulo de <strong>dispositivos y zonas</strong>, y reportes exportables</li>
            </ul>
            <blockquote style="border-left: 4px solid var(--warning); padding-left: 1rem; margin: 1.5rem 0; font-style: italic; color: var(--secondary);">
                Esta wiki se actualizará continuamente conforme avancen el desarrollo e integración del sistema.
            </blockquote>
        </section>
    </main>

    <footer>
        <div class="container footer-content">
            <div class="footer-info">
                <p>✍️ <strong>Autor:</strong> Johnatan Matheu Ruales Galvis</p>
                <p>🎓 <strong>Proyecto académico — Ingeniería de Software (UCC), 2025</strong></p>
            </div>
            <div class="footer-status">
                <div class="status-indicator"></div>
                <span>Estado: En desarrollo</span>
            </div>
        </div>
    </footer>
</body>
</html>