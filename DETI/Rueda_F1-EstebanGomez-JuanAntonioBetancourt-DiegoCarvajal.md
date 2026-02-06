# La Rueda de un Auto de Fórmula 1

Las ruedas de **Fórmula 1** están fabricadas en **aleación de magnesio forjado** (no fundido, ya que la forja proporciona mayor resistencia estructural y menor peso).  
Desde **2022**, el reglamento establece ruedas de **18 pulgadas**, combinadas con **neumáticos Pirelli de bajo perfil**.

Cada rueda pesa aproximadamente **4–5 kg sin neumático**, pero debe soportar **velocidades superiores a 300 km/h**, **fuerzas G extremas** en curvas y frenadas, y **altas temperaturas** generadas por fricción y proximidad a frenos y escapes.

## Técnicas principales de las que proviene  

### 1. Aleación de magnesio forjado y diseño estructural

**Cómo funciona:**  
La rueda es un **monoblock** (pieza única) fabricado con aleaciones **AZ70 o AZ80** (magnesio + aluminio + zinc).  
Su geometría suele ser **radial o cóncava**, lo que permite reducir peso y controlar el flujo de aire alrededor de la rueda (*wheel wake management*).

**Ciencia de origen:**
- Metalurgia (propiedades de aleaciones ligeras)
- Mecánica de sólidos (resistencia a fatiga)
- Análisis de tensiones por elementos finitos (FEA)

**Clasificación:**  
**Ciencia factual**  
> Basada en experimentación directa: pruebas de fatiga, *crash tests* y mediciones reales de deformación y resistencia.

**Procesos de transformación añadidos:**
- **Extrusión o preparación del billet:**  
  Se parte de un *billet* (barra sólida) de aleación de magnesio, previamente extruido o fundido.
- **Forja en caliente multi-etapa (*hot closed-die forging*):**  
  El billet se calienta a aproximadamente **300–450 °C** (estado semi-plástico) y se deforma en prensas de **8,000 a 20,000 toneladas**, usando moldes cerrados.  
  Se realizan varias etapas con recalentamientos intermedios para alinear el **flujo de grano cristalino** en la dirección de las cargas, logrando mayor ductilidad y resistencia (hasta **25 % más ligero** que una rueda fundida).
- **Tratamiento térmico (*heat treatment*):**  
  Aplicación de procesos de **solución + envejecimiento** (T6 o similares) para mejorar las propiedades mecánicas mediante endurecimiento por precipitación.

### 2. Neumático: comportamiento viscoelástico y modelado térmico-mecánico

**Cómo funciona:**  
El neumático de F1 es **slick** o con surcos mínimos, fabricado con polímeros que maximizan el agarre dentro de una **ventana térmica óptima de 90–110 °C**.

**Ciencia de origen:**
- Física de polímeros (viscoelasticidad)
- Termodinámica (transferencia de calor)

**Clasificación:**  
**Mixta, con fuerte componente factual**  
> Las propiedades viscoelásticas se miden experimentalmente (DMA) y se validan con datos reales de pista.

**Procesos de transformación añadidos (neumático):**
- **Mezclado (*compounding*):**  
  Mezcla de caucho natural y sintético con negro de humo, sílice, aceites y agentes vulcanizantes.
- **Extrusión y calandrado:**  
  Formación de tiras de goma para *tread*, *sidewalls* e *inner liner*.
- **Construcción en tambor:**  
  Ensamblaje de capas (carcasa, cinturones de acero o aramida y banda de rodadura).
- **Vulcanización (cura):**  
  Proceso en moldes a **150–180 °C** con presión y vapor, donde ocurre la reticulación química del caucho, otorgando elasticidad y resistencia final.

### 3. Aerodinámica alrededor de la rueda  
*(Wheel wake management)*

**Cómo funciona:**  
Deflectores y geometrías específicas controlan la **turbulencia generada por la rotación de la rueda**, reduciendo el *drag* y mejorando el flujo hacia el piso del auto.

**Ciencia de origen:**
- Dinámica de fluidos
- Dinámica de fluidos computacional (CFD)
- Aerodinámica experimental

**Clasificación:**  
**Ciencia factual**  
> Los modelos CFD se validan con pruebas físicas en túnel de viento y en pista.

**Procesos de transformación añadidos:**
- **Mecanizado CNC de detalles aerodinámicos:**  
  Tras la forja, se mecanizan superficies y deflectores con máquinas CNC multi-eje, logrando precisión micrométrica para guiar el flujo de aire.

### 4. Cálculos de rigidez, masa no suspendida y optimización

**Cómo funciona:**  
Se busca minimizar la **masa no suspendida** (rueda + neumático) para mejorar la respuesta de la suspensión y el comportamiento dinámico del vehículo.

**Ciencia de origen:**
- Mecánica (dinámica vehicular)
- Matemáticas (optimización y álgebra lineal)

**Clasificación:**  
**Ciencia formal (principalmente)**  
> Basada en algoritmos y ecuaciones abstractas, posteriormente validadas con prototipos reales.

**Procesos de transformación añadidos:**
- **Mecanizado CNC final (torneado y fresado):**  
  Eliminación de material sobrante del *blank* forjado para obtener la geometría final, aligeramiento de radios y balanceo preciso.  
  Puede remover hasta **20–30 % del peso inicial**.
- **Acabado y recubrimiento:**  
  Pulido, pintura resistente al calor y tratamientos anticorrosión, necesarios debido a la alta reactividad química del magnesio.

| Tecnología (Llanta F1) | Técnicas de construcción comunes | Ciencias que avalan las técnicas |
|-----------------------|----------------------------------|----------------------------------|
| Llanta monoblock de aleación de magnesio forjado | Forja en caliente multi-etapa (closed-die forging) de aleaciones AZ70/AZ80 para alinear el flujo de grano y aumentar resistencia a fatiga con bajo peso | Metalurgia física, ciencia de materiales, mecánica de sólidos |
| Llanta ligera de alta resistencia estructural | Preparación del billet (extrusión o colada previa) seguida de deformación plástica controlada | Ciencia de materiales, ingeniería de procesos |
| Optimización mecánica post-forja | Tratamientos térmicos tipo solución + envejecimiento (T6) para endurecimiento por precipitación | Metalurgia, termodinámica |
| Geometría optimizada para cargas extremas | Análisis estructural mediante FEA para definir radios, concavidad y espesor mínimo seguro | Mecánica computacional, matemáticas aplicadas |
| Precisión dimensional y aligeramiento | Mecanizado CNC multi-eje (torneado y fresado) para eliminación de material no estructural | Ingeniería mecánica, manufactura avanzada |
| Control de masa no suspendida | Optimización topológica y balanceo dinámico de la llanta | Dinámica vehicular, optimización matemática |
| Integración aerodinámica de la rueda | Mecanizado de superficies que influyen en el wheel wake y disipación térmica | Aerodinámica, dinámica de fluidos (CFD) |
| Protección y durabilidad del magnesio | Recubrimientos anticorrosión, pintura térmica y sellado superficial | Química de materiales, ingeniería de superficies |