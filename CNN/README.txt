Classificação de Dígitos Manuscritos com Redes Neurais Convolucionais (CNN)

Este projeto implementa uma **Rede Neural Convolucional (CNN) para classificar dígitos manuscritos, utilizando o famoso conjunto de dados MNIST. A CNN é uma arquitetura de rede neural amplamente utilizada em visão computacional, e este projeto demonstra como ela pode ser aplicada para reconhecer e classificar imagens com alta precisão.


Visão Geral do Projeto
O notebook `CNN_MNIST (1).ipynb` contém o código completo para:
-   Carregar e pré-processar o dataset MNIST.
-   Construir a arquitetura da Rede Neural Convolucional.
-   Treinar o modelo para reconhecer os 10 dígitos (0-9).
-   Avaliar a acurácia do modelo no conjunto de teste.
-   Visualizar as previsões do modelo em algumas imagens de teste.


Tecnologias e Bibliotecas Utilizadas
-   Python: Linguagem de programação principal.
-   TensorFlow/Keras: Para construir, compilar e treinar o modelo de rede neural.
-   Numpy: Para manipulação de dados numéricos e arrays.
-   Matplotlib: Para a visualização de imagens e resultados.


Arquitetura do Modelo
O modelo CNN é uma arquitetura sequencial com as seguintes camadas:
-   Duas camadas Conv2D com ativação `relu` para extrair características das imagens.
-   Duas camadas MaxPooling2D para reduzir a dimensionalidade e o número de parâmetros.
-   Uma camada Flatten para transformar o volume de dados em um vetor.
-   Uma camada Dense (128 neurônios) com ativação `relu` para processamento adicional.
-   Uma camada Dropout para prevenir o overfitting.
-   Uma camada final Dense* (10 neurônios) com ativação `softmax` para a classificação final dos 10 dígitos.

O modelo é compilado com o otimizador 'adam' e a função de perda 'sparse_categorical_crossentropy', otimizando a `accuracy`. O treinamento utiliza Early Stopping* e ReduceLROnPlateau como callbacks para otimizar o processo de aprendizado e evitar o overfitting.


Como Usar
Para executar este projeto, você pode abrir o arquivo `CNN_MNIST (1).ipynb` em um ambiente como o **Google Colab** ou **Jupyter Notebook**. Certifique-se de que as bibliotecas necessárias (`tensorflow`, `numpy`, `matplotlib`) estejam instaladas e, em seguida, execute as células de código na sequência.