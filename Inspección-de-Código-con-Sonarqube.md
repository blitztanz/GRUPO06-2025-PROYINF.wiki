La inspección de software se llevó a cabo utilizando _Sonarcube_, identificando _Quality Issues_ en el proyecto. A continuación, se presentarán los resultados de la inspección, severidades y recomendaciones.

## Inspección de Sonarcube

En la inspección se encontraron 0 _issues_ en **Security**, 22 _issues_ en **Reliability** y 55 _issues_ en **Maintainability**. Además, se encontró un 0.0% de **Duplications** y 3 **Security Hotspots**. De estos _issues_ elegimos 2, uno de **Reliability** y otro de **Maintainability**.

### Reliability

<img width="847" height="127" alt="IssueReliability" src="https://github.com/user-attachments/assets/0bfe298b-ad56-463d-8ec9-10c590190c89" />

* **Descripción:** Una etiqueta de formulario debe estar asociada a un control. Los elementos de etiqueta `<label>` deben tener una etiqueta de texto y un control asociado.
* **Etiquetas:** accessibility, react
* **Tipo de Issue:** Code Smell
* **Impacto en Reliability:** Medio
* **Severidad:**  Mayor
* **Esfuerzo Estimado:** 5 Minutos

**Recomendación:** **SonarQube** recomienda que si se tiene un par de elementos de control y `<label>`, se debe asegurar que el `<label>` envuelva al elemento de control. Si falta un elemento de control, se debe agregar uno. Adicionalmente, recomienda encarecidamente evitar el uso de `id` generados automáticamente, ya que estos deben ser deterministas.

**Cómo se abordará:** La solución consistirá en asociar explícitamente cada etiqueta `<label>` con su respectivo control de formulario. Se añadirá un atributo id único y determinista a cada elemento de control, y se vinculará la etiqueta `<label>` correspondiente utilizando el atributo `htmlFor`. Esto corrige el _Issue_ y cumple con la recomendación de SonarQube sobre no usar `id` generado automaticamente y asegurar envolver `<label>` para mejorar la **Reliability**.

### Maintainability

<img width="847" height="127" alt="IssueMaintainability" src="https://github.com/user-attachments/assets/08cd09fb-6454-4e9f-b987-9038ec8c5bdd" />

* **Descripción:** Define una constante en lugar de duplicar este literal 4 veces. Los literales de cadena (`String literals`) no deberían duplicarse.
* **Etiquetas:** design
* **Tipo de Issue:** Code Smell
* **Impacto en Maintainability:** Alto
* **Severidad:** Crítica 
* **Esfuerzo Estimado:** 4 Minutos

**Recomendación:** Sonarqube recomienda usar constantes para reemplazar los literales de cadena duplicados. Las constantes pueden ser referenciadas desde muchos lugares, pero solo necesitan ser actualizadas en un único lugar.

**Cómo se abordará:** Este problema viola un principio de diseño de software, lo que impacta directamente la mantenibilidad. Si ese valor literal necesita cambiar en el futuro, habría que modificarlo manualmente en 4 lugares distintos, aumentando el riesgo de introducir errores. Pero dado que el archivo `seed.sql` no forma parte de la lógica del software, ya que es un archivo para realizar `INSERT` de datos de prueba, el impacto real en la mantenibilidad del proyecto es insignificante. Por lo tanto, se documenta el hallazgo, pero se decide no abordar esta corrección para priorizar los issues que impactan el código funcional.

## Documentación

Los resultados de la inspección se encontrarán en la carpeta [inspections](https://github.com/blitztanz/GRUPO06-2025-PROYINF/tree/main/inspections). Además, se incluirán los cambios en el _code_ correspondiente a la inspección realizada en este hito.

