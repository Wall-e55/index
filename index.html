<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Infografía: Responsabilidad en Modelos Cloud (HTML/CSS/JS)</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* Variables y Reset Básico */
        :root {
            --color-bg: #f7f9fb;
            --color-text-dark: #1a202c;
            --color-primary: #2563eb;
            --color-customer: #10b981; /* Verde esmeralda */
            --color-provider: #3b82f6; /* Azul brillante */
            --color-shared: #f59e0b;   /* Naranja cálido */
            --color-boundary: #ef4444; /* Rojo vibrante para el límite */
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--color-bg);
            padding: 1rem;
            line-height: 1.5;
        }

        /* Contenedor Principal */
        .infographic-wrapper {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
            background-color: #ffffff;
            border-radius: 12px;
            box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1);
        }
        
        /* Títulos */
        .title {
            font-size: 2rem;
            font-weight: 800;
            color: var(--color-primary);
            text-align: center;
            margin-bottom: 0.5rem;
        }
        .subtitle {
            text-align: center;
            color: #4b5563;
            margin-bottom: 2rem;
            font-size: 1rem;
        }

        /* Estructura de Columnas (Desktop) */
        .model-comparison {
            display: flex;
            gap: 1.5rem;
            flex-direction: column; /* Por defecto para móvil */
        }
        @media (min-width: 1024px) {
            .model-comparison {
                flex-direction: row;
            }
        }

        /* Columna de Referencia (Oculta en móvil) */
        .reference-column {
            display: none;
            width: 20%;
        }
        @media (min-width: 1024px) {
            .reference-column {
                display: flex;
                flex-direction: column;
                gap: 8px; /* Espacio entre capas */
                padding-top: 40px; /* Alineación con los títulos de modelo */
            }
        }
        .reference-layer {
            height: 72px; /* 4.5rem * 16px (similar a la capa principal) */
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #e5e7eb;
            color: #4b5563;
            font-weight: 600;
            border-radius: 6px;
        }

        /* Columna de Modelo (IaaS, PaaS, SaaS) */
        .model-column {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 8px; /* Espacio entre capas */
            padding: 1rem;
            border: 1px solid #e5e7eb;
            border-radius: 10px;
            background-color: #ffffff;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            transition: box-shadow 0.3s ease;
        }
        .model-column-title {
            font-size: 1.3rem;
            font-weight: 700;
            text-align: center;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--color-text-dark);
        }

        /* Estilos de Capas */
        .layer-item {
            height: 72px; /* Altura fija */
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.95rem;
            font-weight: 600;
            color: white;
            border-radius: 6px;
            position: relative;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            cursor: pointer;
            overflow: hidden; /* Para contener la flecha y el divisor */
        }
        .layer-item:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
        }

        /* Colores Específicos */
        .customer { background-color: var(--color-customer); }
        .provider { background-color: var(--color-provider); }
        .shared { background-color: var(--color-shared); }

        /* Estilo del Límite de Gestión (Celdas Interactivas) */
        .boundary-cell {
            cursor: pointer;
            border: 3px solid transparent; /* Placeholder */
            z-index: 10;
        }
        .boundary-cell.highlighted {
            border-color: var(--color-boundary);
            box-shadow: 0 0 0 5px rgba(239, 68, 68, 0.3);
        }

        /* Indicador de Límite Visual */
        .divider {
            height: 4px;
            background-color: var(--color-boundary);
            width: 100%;
            position: absolute;
            bottom: -2px; 
            z-index: 10;
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        .arrow-up, .arrow-down {
            position: absolute;
            width: 10px;
            height: 10px;
            background: var(--color-boundary);
            transform: rotate(45deg);
            z-index: 11;
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        .arrow-up { top: -5px; left: calc(50% - 5px); }
        .arrow-down { bottom: -5px; left: calc(50% - 5px); }

        /* Animación al hacer clic */
        .highlighted .divider, .highlighted .arrow-up, .highlighted .arrow-down {
            opacity: 1;
        }

        /* Bloque de Ejemplos */
        .example-block {
            margin-top: 1rem;
            padding: 1rem;
            background-color: #f1f5f9;
            border-radius: 8px;
            border: 1px solid #cbd5e1;
            text-align: center;
        }
        .example-block p {
            margin: 0;
        }
        .example-title {
            font-size: 0.875rem;
            font-weight: 600;
            color: #475569;
        }
        .example-name {
            font-size: 1.25rem;
            font-weight: 700;
            color: #1d4ed8;
        }

        /* Leyenda */
        .legend-section {
            margin-top: 2rem;
            padding: 1.5rem;
            background-color: #ffffff;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            border: 1px solid #e5e7eb;
        }
        .legend-title {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--color-text-dark);
            margin-bottom: 1rem;
        }
        .legend-items {
            display: flex;
            flex-wrap: wrap;
            gap: 1.5rem;
        }
        .legend-item {
            display: flex;
            align-items: center;
        }
        .legend-color {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            margin-right: 0.5rem;
        }
        .legend-text {
            font-weight: 500;
            color: #4b5563;
        }
        .legend-description {
            margin-top: 1rem;
            font-size: 0.875rem;
            color: #6b7280;
        }
    </style>
</head>
<body>
    <div class="infographic-wrapper">
        <h1 class="title">Abstracción y Responsabilidad en Modelos Cloud</h1>
        <p class="subtitle">Haz clic en las celdas de las capas para resaltar el "Límite de Gestión" en cada modelo.</p>

        <div class="model-comparison">

            <!-- Columna de Capas (Referencia, solo Desktop) -->
            <div class="reference-column">
                <div class="model-column-title" style="visibility: hidden;">Referencia</div>
                <div class="reference-layer">Datos</div>
                <div class="reference-layer">Aplicación</div>
                <div class="reference-layer">Middleware</div>
                <div class="reference-layer">Sistema Operativo</div>
                <div class="reference-layer">Virtualización</div>
                <div class="reference-layer">Hardware</div>
            </div>

            <!-- IaaS Column -->
            <div id="iaas-column" class="model-column">
                <h2 class="model-column-title">IaaS (Infraestructura)</h2>

                <div class="layer-item customer data-layer" data-model="iaas">Datos</div>
                <div class="layer-item customer application-layer" data-model="iaas">Aplicación</div>
                <div class="layer-item customer middleware-layer" data-model="iaas">Middleware</div>

                <!-- Límite de Gestión IaaS -->
                <div id="iaas-boundary" class="layer-item customer os-layer boundary-cell" data-model="iaas">
                    Sistema Operativo
                    <div class="divider"></div>
                    <div class="arrow-up"></div>
                    <div class="arrow-down"></div>
                </div>

                <div class="layer-item provider virtualization-layer" data-model="iaas">Virtualización</div>
                <div class="layer-item provider hardware-layer" data-model="iaas">Hardware</div>

                <div class="example-block">
                    <p class="example-title">Ejemplo Real:</p>
                    <p class="example-name">AWS EC2</p>
                </div>
            </div>

            <!-- PaaS Column -->
            <div id="paas-column" class="model-column">
                <h2 class="model-column-title">PaaS (Plataforma)</h2>

                <div class="layer-item customer data-layer" data-model="paas">Datos</div>

                <!-- Límite de Gestión PaaS -->
                <div id="paas-boundary" class="layer-item customer application-layer boundary-cell" data-model="paas">
                    Aplicación
                    <div class="divider"></div>
                    <div class="arrow-up"></div>
                    <div class="arrow-down"></div>
                </div>

                <div class="layer-item provider middleware-layer" data-model="paas">Middleware</div>
                <div class="layer-item provider os-layer" data-model="paas">Sistema Operativo</div>
                <div class="layer-item provider virtualization-layer" data-model="paas">Virtualización</div>
                <div class="layer-item provider hardware-layer" data-model="paas">Hardware</div>

                <div class="example-block">
                    <p class="example-title">Ejemplo Real:</p>
                    <p class="example-name">Google App Engine</p>
                </div>
            </div>

            <!-- SaaS Column -->
            <div id="saas-column" class="model-column">
                <h2 class="model-column-title">SaaS (Software)</h2>

                <!-- Límite de Gestión SaaS - Compartido (Datos/Acceso) -->
                <div id="saas-boundary" class="layer-item shared data-layer boundary-cell" data-model="saas">
                    Datos
                    <div class="divider"></div>
                    <div class="arrow-up"></div>
                    <div class="arrow-down"></div>
                </div>

                <div class="layer-item provider application-layer" data-model="saas">Aplicación</div>
                <div class="layer-item provider middleware-layer" data-model="saas">Middleware</div>
                <div class="layer-item provider os-layer" data-model="saas">Sistema Operativo</div>
                <div class="layer-item provider virtualization-layer" data-model="saas">Virtualización</div>
                <div class="layer-item provider hardware-layer" data-model="saas">Hardware</div>

                <div class="example-block">
                    <p class="example-title">Ejemplo Real:</p>
                    <p class="example-name">Microsoft 365</p>
                </div>
            </div>

        </div>

        <!-- Leyenda -->
        <div class="legend-section">
            <h3 class="legend-title">Leyenda de Responsabilidad</h3>
            <div class="legend-items">
                <div class="legend-item">
                    <div class="legend-color customer"></div>
                    <span class="legend-text">Responsabilidad del Cliente</span>
                </div>
                <div class="legend-item">
                    <div class="legend-color provider"></div>
                    <span class="legend-text">Responsabilidad del Proveedor Cloud</span>
                </div>
                <div class="legend-item">
                    <div class="legend-color shared"></div>
                    <span class="legend-text">Responsabilidad Compartida</span>
                </div>
            </div>
            <p class="legend-description">
                El "Límite de Gestión" (marcado con una línea roja al hacer clic) es el punto de abstracción donde la responsabilidad de operación y mantenimiento pasa del cliente al proveedor.
            </p>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const boundaryCells = document.querySelectorAll('.boundary-cell');
            
            function highlightBoundary(model) {
                // Limpiar cualquier resaltado existente
                document.querySelectorAll('.boundary-cell').forEach(cell => cell.classList.remove('highlighted'));

                // Resaltar la celda específica
                const targetCell = document.querySelector(`#${model}-boundary`);
                if (targetCell) {
                    targetCell.classList.add('highlighted');
                }
            }

            // Manejador de clics
            boundaryCells.forEach(cell => {
                const model = cell.getAttribute('data-model');
                
                cell.addEventListener('click', () => {
                    // Alternar el estado si ya está resaltado
                    if (cell.classList.contains('highlighted')) {
                        cell.classList.remove('highlighted');
                    } else {
                        highlightBoundary(model);
                    }
                });
            });

            // Resaltar IaaS por defecto al cargar
            highlightBoundary('iaas');
        });
    </script>
</body>
</html>