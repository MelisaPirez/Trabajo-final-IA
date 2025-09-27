# Trabajo Final - IA Generación de prompts 
## Proyecto: Mantenimiento Predictivo en Hardware  

- Melisa Pirez  

## Introducción  
En este proyecto se aborda la problemática del **mantenimiento predictivo en hardware**.  
Muchas empresas enfrentan costos elevados debido a fallas inesperadas en sus equipos. Estas fallas no solo generan interrupciones en la producción, sino también gastos asociados a reparaciones de urgencia y pérdidas de productividad.  

El objetivo de este trabajo es **anticipar fallas en dispositivos electrónicos/industriales** a partir de variables de sensores simuladas, aplicando técnicas de Inteligencia Artificial.  

## Objetivo  
- Generar un dataset de sensores que represente el funcionamiento de distintos equipos.  
- Entrenar un modelo de Machine Learning capaz de **predecir posibles fallas**.  
- Probar el uso de IA para optimizar el mantenimiento, evitando costos por paradas no planificadas.  

## Dataset  
El dataset fue **simulado** para representar 30 días de funcionamiento de varios dispositivos.  
Cada registro corresponde a una hora de operación de un dispositivo.  

**Columnas principales:**  
- `device_id`: Identificador del dispositivo  
- `timestamp`: Fecha y hora de la medición  
- `temperature`: Temperatura del equipo  
- `vibration`: Nivel de vibración  
- `pressure`: Presión interna  
- `voltage`: Voltaje eléctrico  
- `current`: Corriente eléctrica  
- `rpm`: Revoluciones por minuto  
- `error_code`: Código de error detectado (si aplica)  
- `operating_mode`: Estado de funcionamiento (normal, idle, overload)  
- `failure`: Etiqueta objetivo (0 = sin falla, 1 = falla)  

## Metodología  
1. **Generación del dataset** con funciones en Python.  
2. **Preprocesamiento**: limpieza, selección de variables relevantes y balanceo de clases.  
3. **Entrenamiento**: se probó un modelo de clasificación (Random Forest).  
4. **Evaluación**: métricas de precisión y matriz de confusión.  
5. **Visualizaciones**: distribución de variables y comparaciones entre equipos.  

## Modelo de IA  
Se entrenó un modelo de **Random Forest Classifier**, ya que:  
- Maneja bien datasets con ruido.  
- Puede capturar relaciones no lineales entre sensores.  
- Es robusto frente a datos simulados y desequilibrados.  

## Resultados  
- El modelo logró una **buena precisión en la predicción de fallas**.  
- La matriz de confusión muestra que el modelo identifica correctamente la mayoría de las fallas reales.  
- Esto demuestra que es posible anticipar problemas en hardware mediante IA.  

## Conclusiones  
- El mantenimiento predictivo con IA es una herramienta **tecnológica e innovadora** para empresas.  
- Permite **reducir costos y evitar paradas inesperadas**.  
- El proyecto demostró, de manera simulada, cómo un modelo de Machine Learning puede predecir fallas con base en datos de sensores.  

