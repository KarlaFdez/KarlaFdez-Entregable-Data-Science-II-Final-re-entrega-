# KarlaFdez-Entregable-Data-Science-II-Final-(Re-entrega)-

**Qué incluye el notebook:**

•	Introducción y descripción del proyecto.

•	Carga del dataset Electric_Vehicle_Population_Data.csv.

•	Exploración inicial:
o	shape, info(), columnas, valores faltantes.
o	describe() para variables numéricas clave.

•	Limpieza e ingeniería de atributos:
o	Conversión robusta a numérico (Model Year, Electric Range, Base MSRP, Legislative District).
o	vehicle_age a partir de Model Year.
o	is_tesla a partir de Make.
o	caf_eligible construida correctamente desde la columna CAFV real.

•	EDA con matplotlib:
o	Histograma de Model Year.
o	Histograma de Electric Range.
o	Top 10 marcas.
o	Distribución de la variable objetivo caf_eligible.
o	Todos los gráficos se guardan en la carpeta plots/:
  	hist_model_year.png
    hist_electric_range.png
    top10_makes.png
    target_caf_eligible.png

•	Preparación para modelado:
o	Selección de numeric_features y categorical_features.
o	train_test_split estratificado.
o	ColumnTransformer con:
    StandardScaler para numéricas.
    OneHotEncoder(handle_unknown="ignore") para categóricas.

•	Modelado:
o	RandomForestClassifier (bagging) como modelo base.
o	GradientBoostingClassifier con HalvingGridSearchCV (boosting + optimización de hiperparámetros).

•Evaluación:
o	Tabla comparativa de métricas (Accuracy, F1_score) para ambos modelos.
o	Matriz de confusión del mejor modelo (Gradient Boosting) + gráfica guardada como plots/confusion_matrix_gb.png.
o	classification_report detallado.
o	Exportación de métricas a metrics_modelos_cafv.csv.

Saludos, 
Karla Fernández
