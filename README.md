# Cointrail 🪙

**Cointrail** es una herramienta de gestión financiera personal diseñada para retomar el control total sobre tu dinero. Permite registrar cada movimiento, categorizar gastos y visualizar patrones de consumo mediante resúmenes inteligentes, ayudándote a tomar decisiones financieras más conscientes.

## 🚀 Funcionalidades Principales

* **Registro Detallado:** Captura ingresos y gastos de forma rápida con soporte para múltiples categorías.
* **Control de Gastos:** Monitorea tu flujo de caja en tiempo real para evitar fugas de capital.
* **Resúmenes Inteligentes:** Genera reportes detallados y visualizaciones que resumen tu actividad financiera mensual o semanal.
* **Historial Completo:** Accede a todo tu registro histórico con filtros avanzados para encontrar transacciones específicas.

## 🏗️ Estructura del Proyecto (Workspace)

Cointrail utiliza una arquitectura modular para garantizar la integridad de los datos financieros:

* **`cointrail`**: La aplicación principal y flujos de usuario.
* **`atomic_design`**: Componentes de interfaz optimizados para visualización de datos y finanzas.
* **`common`**: Utilidades de conversión de moneda, formateo de fechas y cálculos matemáticos.
* **`models`**: Entidades robustas para transacciones, categorías, presupuestos y balances.
* **`localizations`**: Adaptación de formatos de moneda y textos según la región.
* **`dependencies`**: Gestión centralizada de paquetes de gráficas y persistencia.

## 🛠️ Stack Tecnológico

* **Framework:** [Flutter](https://flutter.dev)
* **Lenguaje:** [Dart](https://dart.dev)
* **Visualización:** (Ej. Fl Chart para los resúmenes gráficos)
* **Persistencia:** (Ej. Isar o Hive para un manejo rápido de registros locales)

## 📦 Configuración Inicial

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/tu-usuario/cointrail.git](https://github.com/tu-usuario/cointrail.git)
    ```
2.  **Abrir el entorno de trabajo:**
    Usa el archivo `cointrail.code-workspace` para cargar todos los módulos en VS Code.
    
3.  **Instalar dependencias:**
    Ejecuta el siguiente comando para sincronizar todos los paquetes:
    ```bash
    flutter pub get
    ```

---
Toma el rastro de tu dinero con **Cointrail**.