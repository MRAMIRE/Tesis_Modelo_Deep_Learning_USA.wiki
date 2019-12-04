## Modelo de deep learning para la clasificación de patrones de formación en las nubes a partir de imágenes satelitales

**¿Cual es el problema?**
Las nubes poco profundas presentan un papel importante en el balance de radiación de la Tierra, ya que aportan a la determinación del clima; sin embargo, son difíciles de entender, y de representar en modelos climáticos. Para este proyecto, los científicos de Max Planck definieron cuatro patrones subjetivos de organización (para las nubes de baja densidad): azúcar, flor, pescado, y grava ( Max-Planck-Institut für Meteorologie. 2019. Understanding cloud organization from satellite images. Recuperado de: https://www.mpimet.mpg.de/en/communication/news/single-news/news/kuenstliche-intelligenz-fuer-das-erdsystem/?tx_news_pi1%5Bcontroller%5D=News&tx_news_pi1%5Baction%5D=detail&cHash=bb13726de50f4130dad9a27104e747fe).

El objetivo es eliminar la intervención humana para la clasificación de estas nubes, utilizando como punto de partida una base de más de 10,000 imágenes satelitales capturadas por la NASA, con más de 50,000 grupos de nubes clasificadas. Se requiere identificar los patrones presentes en dichas imágenes, y clasificarlas dentro de las cuatro organizaciones establecidas: azúcar, flor, pescado, y grava.

![](https://www.google.com/imgres?imgurl=http://static.t13.cl/images/sizes/1200x675/1440617149-mar.jpg&imgrefurl=https://www.t13.cl/noticia/tendencias/tecnologia/medio-ambiente/nasa-advierte-aumento-del-nivel-del-mar-es-inevitable&docid=NTyLLnzcHSve5M&tbnid=HEQZomDym6n_vM:&vet=1&w=1200&h=675&source=sh/x/im#h=675&imgdii=WelIKSzU-KPEtM:&vet=1&w=1200)

**¿Que beneficios tiene?**
La clasificación adecuada de los patrones encontrados en las imágenes, permite una mejora, en términos de Input, para los algoritmos de predicción para el clima, entendiéndose este trabajo como un proceso intermedio dentro del desarrollo de estos modelos meteorológicos.

**¿Se ha abordado antes?**
La clasificación de nubes es un modelo que se ha desarrollado en un principio con intervención y criterio humano condicionado a la subjetividad que esto implica. Por otro lado, se ha desarrollado algoritmos de deep learning para la clasificación de imágenes. 
Sin embargo, para este modelo, se tiene una clasificación distinta, en lo que se refiere a los patrones que presentan las nubes difiriendo de las clasificaciones de la meteorología tradicional; dicha clasificación fue propuesta por los científicos del Max Planck Institute, basándose en criterios propios con beneficios específicos para su investigación.

El procesamiento de imágenes por medio de Machine Learning es un tema que se ha abordado en los últimos años optando por los algoritmos de Neural Networks.

**¿Cual es la fuente de información?**
Se toma como fuente una base de más de 10,000 imágenes satelitales capturadas por la NASA y clasificadas por 67 científicos de Max Planck. El instituto Max Planck seleccionó la plataforma Kaggle para brindar la información.

**¿Cual es la salida?**
Se espera como variable de salida una clasificación, dentro de las cuatro organizaciones pre-establecidas, para cada una de las imágenes dentro del grupo Test.