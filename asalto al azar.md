# Asalto al Azar - Blackjack & Agentic Intelligence

Este proyecto es una plataforma experimental de **Ciencia de Datos** y **Aprendizaje por Refuerzo** aplicada al Blackjack. Combina simulaciones de alto rendimiento con modelos estadísticos avanzados y un agente de inteligencia artificial capaz de aprender estrategias óptimas.

## 🚀 Tecnologías Usadas
- **Python 3**
- **NumPy & SciPy:** Computación numérica y ajuste de distribuciones.
- **Pandas:** Gestión de datasets de experiencias de juego.
- **Matplotlib & Seaborn:** Visualización avanzada de datos y políticas.
- **Q-Learning:** Algoritmo de Aprendizaje por Refuerzo (Reinforcement Learning).

## 🧠 Núcleo del Proyecto

El proyecto se divide en tres pilares fundamentales integrados en el cuaderno `Blackjack_true_count.ipynb`:

### 1. Simulación de Montecarlo y Estadística
Se generan miles de iteraciones para modelar el comportamiento del capital bajo reglas estándar de casino.
- **Distribución Log-Normal:** Los resultados financieros se ajustan a una curva Log-Normal para entender la volatilidad y los valores esperados.
- **Probabilidad de Ruina:** Cálculo dinámico del riesgo de pérdida total del capital.

### 2. Entrenamiento de IA (Q-Learning)
El proyecto utiliza un enfoque de **Aprendizaje por Refuerzo** para resolver la estrategia del juego:
- **Preprocesamiento Inferencial:** Utiliza un dataset histórico (`blkjckhands.csv`) para deducir acciones y recompensas.
- **Tabla Q:** Una matriz de estados (Total Jugador vs Carta Crupier) que almacena los valores de recompensa esperados.
- **Política Epsilon-Greedy:** Balanceo entre la exploración de nuevas jugadas y la explotación de las mejores conocidas, con una tasa de decaimiento progresiva.

### 3. El Concepto del "True Count" (Cuenta Real)
Una de las innovaciones del proyecto es la implementación de la **Cuenta Real** como factor de decisión de apuesta y juego.
- **Definición:** El `True Count` es el `Running Count` dividido por el número de mazos restantes por repartir. 
- **Propósito:** Ajusta la ventaja percibida (conteo total) a la densidad real de cartas altas en los mazos que aún no han salido. Un `True Count` alto indica una mayor probabilidad de Blackjacks y cartas de valor 10.

## 📈 Conclusiones: Simulación Base vs. True Count

Al comparar una estrategia de juego básica (sin conteo) frente a una potenciada por `True Count`, se observan disparidades críticas:

1. **Ventaja Estadística:** Mientras que en la simulación base la ventaja de la casa se mantiene constante (reduciendo el capital a largo plazo), la aplicación del `True Count` permite al agente identificar momentos "calientes" para aumentar las apuestas, volcando la esperanza matemática a favor del jugador.
2. **Volatilidad y Riesgo de Ruina:** La estrategia con `True Count` tiende a mostrar una mayor volatilidad inicial debido a las apuestas agresivas en momentos favorables, pero reduce el riesgo de ruina a largo plazo al maximizar las ganancias en las rachas positivas del mazo.
3. **Eficiencia en la IA:** El agente de Q-Learning, al ser entrenado considerando el estado del mazo (información implícita en las experiencias), logra una tasa de victorias superior (~2-3% extra) comparado con modelos que ignoran la composición del zapato.

### 4. Benchmarking de Rendimiento
Pruebas de estrés que miden el tiempo de ejecución frente al tamaño de la muestra ($N$), asegurando la escalabilidad del algoritmo de simulación.

## 📊 Resultados Esperados
- **Tasa de Victorias:** El agente entrenado alcanza una eficiencia de entre el **51% y 53%**, dependiendo del volumen de entrenamiento.
- **Mapa de Calor de Política:** Generación automática de una tabla de estrategia (Hit vs Stand) basada puramente en la experiencia del agente.

## 🛠️ Instalación y Uso

1. Instala las dependencias necesarias:
   ```bash
   pip install pandas matplotlib numpy scipy seaborn
   ```
2. Ejecuta el cuaderno `Blackjack_true_count.ipynb` preferiblemente en **Google Colab** o un entorno local con soporte para Jupyter.
3. Asegúrate de contar con el archivo de experiencias `blkjckhands.csv` si deseas re-entrenar el modelo de Q-Learning.

---
*Este proyecto tiene fines puramente educativos y de investigación sobre teoría de juegos e inteligencia artificial.*