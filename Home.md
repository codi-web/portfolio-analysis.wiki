Welcome to the portfolio-analysis wiki!
# Wiki: Optimizador y Analizador de Portafolios

Bienvenido a la Wiki del Optimizador y Analizador de Portafolios. Esta aplicación Streamlit está diseñada para proporcionar herramientas interactivas para el análisis y la optimización de carteras de inversión.

**Repositorio Principal:** [https://github.com/codi-web/portfolio-analysis.git]

---

## Home: Introducción

Esta aplicación permite a los usuarios analizar el rendimiento histórico de activos financieros, construir y optimizar portafolios basados en diferentes métricas de riesgo y rendimiento, y visualizar los resultados de manera intuitiva. Utiliza datos obtenidos de Yahoo Finance y aplica teorías modernas de portafolio.

![Banner](https://github.com/codi-web/portfolio-analysis/blob/main/assets/Banner_Portfolio.png) 

---

## Características Detalladas

La aplicación ofrece un conjunto completo de funcionalidades:

*   **Gestión Dinámica de Activos:**
    *   Añadir símbolos de activos (tickers) individualmente.
    *   Validación automática de símbolos contra Yahoo Finance (`verify_symbol` function).
    *   Eliminar activos de la lista de análisis.
*   **Configuración Flexible del Análisis:**
    *   **Período Temporal:** Selección de fechas de inicio y fin para el análisis histórico.
    *   **Simulaciones Monte Carlo:** Ajuste del número de portafolios aleatorios a generar (controla la precisión vs. tiempo de cálculo). Default: 20,000.
    *   **Monto de Inversión:** Definición del capital total a distribuir en el portafolio óptimo (para visualización en €). Default: €10,000.
    *   **Benchmark:** Especificación de un índice de referencia (ej: `^GSPC` para S&P 500) para comparaciones y cálculo de Beta. Default: `^GSPC`.
    *   **Tasa Libre de Riesgo:** Tasa anualizada utilizada en cálculos de Sharpe y Sortino (ej: rendimiento de bonos del tesoro). Default: 2.32%.
*   **Procesamiento de Datos:**
    *   Descarga robusta de datos de cierre ajustado desde `yfinance` (`download_data_with_retry`) con manejo de errores, reintentos y procesamiento en chunks.
    *   Alineación de datos a un índice de fechas de días hábiles.
    *   Relleno inteligente de valores faltantes (`ffill`, `bfill`).
    *   Cálculo de retornos logarítmicos diarios.
*   **Métricas de Riesgo y Rendimiento:**
    *   **Retorno Anualizado:** Media de los retornos logarítmicos diarios, anualizada (x252).
    *   **Volatilidad Anualizada:** Desviación estándar de los retornos logarítmicos diarios, anualizada (x sqrt(252)).
    *   **Ratio de Sharpe:** (`sharpe_ratio`) Mide el rendimiento ajustado al riesgo total (volatilidad).
    *   **Ratio de Sortino:** (`sortino_ratio`) Mide el rendimiento ajustado al riesgo a la baja (volatilidad de retornos negativos).
    *   **Conditional Value at Risk (CVaR):** (`calculate_cvar`) Valor esperado de las pérdidas dado que se supera el umbral del VaR (Percentil 5% por defecto). Calculado sobre retornos diarios.
    *   **Beta:** Mide la volatilidad de un activo o portafolio en relación con el mercado (benchmark). Calculado mediante la covarianza entre los retornos del activo/portafolio y los del benchmark, dividida por la varianza del benchmark.
*   **Optimización de Portafolio:**
    *   **Simulación Monte Carlo:** (`monte_carlo_simulation`) Genera miles de portafolios con pesos aleatorios para mapear el espacio de riesgo-retorno.
    *   **Frontera Eficiente:** Visualización de los resultados de Monte Carlo, mostrando el conjunto de portafolios óptimos.
    *   **Portafolio Óptimo (Máx. Sharpe):** Identifica el portafolio con el mayor Ratio de Sharpe de la simulación.
    *   **Portafolio de Mínima Volatilidad:** Identifica el portafolio con la menor volatilidad de la simulación.
    *   **Portafolio de Máximo Retorno:** Identifica el portafolio con el mayor retorno anualizado de la simulación.
    *   *(Nota: La optimización para mínima volatilidad también utiliza `scipy.optimize.minimize` con el método SLSQP como referencia, aunque los portafolios principales se extraen de la simulación MC).*
*   **Visualizaciones Interactivas:** Selección de múltiples gráficos para analizar diferentes aspectos:
    *   Evolución de precios normalizados.
    *   Rentabilidad acumulada.
    *   Distribución de retornos.
    *   Volatilidad anualizada por activo.
    *   Volatilidad móvil.
    *   Correlaciones.
    *   Frontera eficiente y portafolios clave.
    *   Distribución de pesos (torta/donut) y valor (€) (barras) del portafolio óptimo.
    *   Comparación con benchmark.
    *   Análisis de Beta.
    *   Simulación de escenarios de crecimiento.

---

## Guía de Instalación

Sigue estos pasos para configurar y ejecutar la aplicación localmente:

1.  **Prerrequisitos:** Asegúrate de tener instalado Python (versión 3.8 o superior recomendada).
2.  **Obtener el Código:** Clona o descarga el repositorio principal.
    ```bash
    git clone [https://github.com/codi-web/portfolio-analysis.git]
    cd [PortfolioOptimizerApp] # Ej: cd PortfolioOptimizerApp
    ```
3.  **Crear Entorno Virtual (Recomendado):**
    *   **Linux/macOS:**
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```
    *   **Windows:**
        ```bash
        python -m venv venv
        .\venv\Scripts\activate
        ```
4.  **Instalar Dependencias:**
    ```bash
    pip install -r requirements.txt
    ```
5.  **Verificar Estructura:** Asegúrate de que la estructura del directorio coincida con la esperada (script principal, `requirements.txt`, carpeta `assets` con `icons.png`).

---

## Guía de Uso

1.  **Iniciar la Aplicación:**
    *   Abre tu terminal.
    *   Navega a la carpeta del proyecto (ej: `PortfolioOptimizerApp`).
    *   Activa el entorno virtual (si lo creaste).
    *   Ejecuta el comando:
        ```bash
        streamlit run streamlit_portfolio_v9.1.2.py
        ```
2.  **Interfaz Principal:** La aplicación se abrirá en tu navegador. Verás un título, una descripción breve y un área principal donde se mostrarán los resultados.
3.  **Barra Lateral de Configuración (`⚙️ Configuración del Análisis`):**
    *   **Gestión de Activos:**
        *   **Añadir:** Escribe un símbolo (ticker) válido de Yahoo Finance (ej: `AAPL`, `MSFT`, `BTC-USD`) y presiona "➕ Añadir". El símbolo se validará antes de agregarse.
        *   **Eliminar:** Selecciona un activo de la lista desplegable y presiona "➖ Eliminar".
        *   **Lista Actual:** Revisa los activos que se incluirán en el análisis.
    *   **Parámetros del Análisis:**
        *   **Número de Simulaciones:** Define cuántos portafolios aleatorios generar en Monte Carlo. Valores más altos mejoran la cobertura de la frontera eficiente pero aumentan el tiempo de cálculo.
        *   **Monto Total de Inversión (€):** Ingresa el capital total para calcular la distribución del valor en el portafolio óptimo.
        *   **Símbolo del Benchmark:** Introduce el ticker del índice de referencia (ej: `^GSPC`, `^STOXX50E`, `^IXIC`). Debe ser un símbolo válido en Yahoo Finance.
        *   **Tasa Libre de Riesgo Anual (%):** Establece la tasa usada para Sharpe y Sortino.
        *   **Fecha de Inicio / Fecha de Fin:** Define el período histórico para descargar los datos. La fecha de fin debe ser posterior a la de inicio.
    *   **Visualizaciones:** Selecciona el gráfico que deseas ver en el área principal de resultados.
4.  **Ejecutar Análisis:** Haz clic en el botón `🚀 Ejecutar Análisis del Portafolio`. La aplicación comenzará a:
    *   Descargar datos (puede tardar unos segundos/minutos dependiendo del número de activos y el período).
    *   Realizar cálculos (retornos, matrices, Monte Carlo, etc.).
    *   Generar los resultados.
5.  **Explorar Resultados:**
    *   **Métricas Clave:** Revisa las tarjetas que muestran el Retorno, Volatilidad, Sharpe, Sortino y CVaR para el Portafolio Óptimo (Máx. Sharpe), así como métricas para los portafolios de Máximo Retorno y Mínima Volatilidad encontrados en la simulación.
    *   **Gráfico Seleccionado:** Analiza la visualización elegida en la barra lateral.
    *   **Pesos Detallados:** Expande la sección "Ver Pesos Detallados del Portafolio Óptimo" para ver una tabla con la asignación porcentual y en euros para cada activo en el portafolio de máximo Sharpe.

---

## Detalles Técnicos

*   **Fuente de Datos:** Yahoo Finance (`yfinance` library).
*   **Cálculo de Retornos:** Se utilizan retornos logarítmicos para la mayoría de los cálculos (media, covarianza, Monte Carlo) debido a sus propiedades aditivas en el tiempo. Los retornos simples se usan para calcular el rendimiento acumulado y en la simulación de escenarios.
*   **Matriz de Covarianza:** Calculada a partir de los retornos logarítmicos diarios y anualizada multiplicando por 252 (días hábiles aproximados en un año).
*   **Simulación Monte Carlo:** Genera pesos aleatorios para los activos (asegurando que sumen 1) y calcula el retorno y la volatilidad anualizados para cada combinación.
*   **Manejo de Datos Faltantes:** Se aplica `ffill()` (forward fill) y luego `bfill()` (backward fill) para manejar huecos (ej: festivos diferentes entre mercados). Las filas iniciales/finales que aún contengan NaNs después de la descarga se eliminan. Activos con datos insuficientes o constantes pueden ser eliminados durante el cálculo de retornos o covarianza.
*   **Dependencias Clave:**
    *   `streamlit`: Framework para la aplicación web.
    *   `pandas`: Manipulación de datos.
    *   `numpy`: Cálculos numéricos.
    *   `yfinance`: Descarga de datos de mercado.
    *   `matplotlib`, `seaborn`: Creación de gráficos.
    *   `scipy`: Optimización (utilizada como referencia y en `optimize_portfolio`).
    *   `requests`: Utilizado internamente por `yfinance`.

*(Consulta `requirements.txt` para las versiones exactas).*

---

## Troubleshooting y Notas Importantes

*   **Errores de Descarga:** Si la descarga de datos falla repetidamente para un activo, verifica que el símbolo sea correcto en Yahoo Finance y que haya datos disponibles para el período seleccionado. La función `download_data_with_retry` intenta manejar errores transitorios.
*   **Error de Memoria:** Si encuentras un `MemoryError`, puede ser debido a un número muy alto de simulaciones Monte Carlo, un gran número de activos o un período de tiempo muy largo. Intenta reducir estos parámetros.
*   **Resultados NaN/Inf:** En raras ocasiones, pueden aparecer valores NaN o Infinito (especialmente en Sharpe si la volatilidad es cero). La aplicación intenta manejarlos (ej: reemplazando Inf en Sharpe, devolviendo 0 para ratios si no se pueden calcular), pero datos de entrada muy anómalos podrían causar problemas.
*   **Advertencias:** Presta atención a las advertencias (`st.warning`) que pueden indicar problemas no críticos (ej: símbolo no encontrado, datos del benchmark no disponibles, optimización no convergente).
*   **No es Asesoramiento Financiero:** Los resultados generados por esta herramienta se basan en datos históricos y modelos matemáticos. No constituyen una recomendación de inversión. El rendimiento pasado no garantiza resultados futuros.

---

## Contribuciones

Si deseas contribuir al desarrollo:

1.  Abre un "Issue" en el repositorio de GitHub para discutir el cambio o la nueva característica propuesta.
2.  Haz un "Fork" del repositorio.
3.  Crea una nueva rama para tu característica (`git checkout -b feature/nueva-caracteristica`).
4.  Realiza tus cambios y haz "commit" (`git commit -am 'Añadir nueva característica'`).
5.  Empuja tu rama al repositorio (`git push origin feature/nueva-caracteristica`).
6.  Abre un "Pull Request".

---

## Licencia

Este proyecto está distribuido bajo la Licencia Apache-2.0. Consulta el archivo `LICENSE` en el repositorio principal para más detalles. 