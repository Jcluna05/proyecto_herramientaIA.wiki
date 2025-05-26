## Dataset CSV

**Fuente:** https://www.kaggle.com/datasets/mathchi/diabetes-data-set
El archivo `diabetes.csv` contiene 768 registros clínicos anonimizados provenientes de un estudio sobre diabetes en mujeres. Las variables incluidas son:

- **Pregnancies**: Número de embarazos.
- **Glucose**: Concentración de glucosa en sangre.
- **BloodPressure**: Presión arterial diastólica.
- **SkinThickness**: Espesor del pliegue cutáneo del tríceps.
- **Insulin**: Nivel de insulina en sangre.
- **BMI**: Índice de Masa Corporal.
- **DiabetesPedigreeFunction**: Historial hereditario de diabetes.
- **Age**: Edad en años.
- **Outcome**: Diagnóstico (1 = tiene diabetes, 0 = no tiene).

## Dataset SQL

El archivo `patients.db` fue generado a partir de los scripts `create_db.sql` e `insert_data.sql`. Contiene una tabla llamada `patients`, estructurada de forma equivalente al dataset CSV, pero limitada a los primeros 100 registros para efectos demostrativos y de control.

Ambos datasets fueron utilizados de forma cruzada para evaluar consistencia, estructura relacional y procesamiento desde diferentes fuentes de datos.
