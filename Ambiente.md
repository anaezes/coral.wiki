O [EnvironmentComponent.tsx](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx) é responsável pela atualização de todo o ambiente da aplicação. Sejam as camadas aplicadas ao globo, através de pedidos WMS, sejam os modelos de naufrágios na vista subaquática. Os modelos de naufrágios são [atualizados](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L27) dependendo da localização do AUV e, para isso, são pedidos ao Cesium ion, onde estão alojados.

As camadas aplicadas ao Globo são obtidas através de Web Map Services (WMS [documentação](https://www.ogc.org/standards/wms) e breve explicação [aqui](http://www.e-cartouche.ch/content_reg/cartouche/webservice/en/html/wms_learningObject1.html) ) versão 1.3.0, um protocolo que fornece imagens de mapas georreferenciados através de pedidos HTTP. 

![pedidoWMS](https://user-images.githubusercontent.com/17862764/88908835-4e3d1a80-d252-11ea-89ba-0a13a586acfe.png)

A estrutura base do pedido é esta, contudo em cada um dos datasets existem algumas diferenças a ler na documentação do mesmo.

#### Meteorológicas
Os dados meteorológicos incluídos no sistema são a ondulação, as correntes, a salinidade e atemperatura da água.  O serviço WMS é fornecido pela Copernicus e foram utilizados dois produtos distintos. O produto [global-analysis-forecast-wav-001-027](https://resources.marine.copernicus.eu/?option=com_csw&view=details&product_id=GLOBAL_ANALYSIS_FORECAST_WAV_001_027) fornece valores instantâneos de 3 em 3 horas e o produto [global-analysis-forecast-phy-001-024](https://resources.marine.copernicus.eu/?option=com_csw&view=details&product_id=GLOBAL_ANALYSIS_FORECAST_PHY_001_024) que fornece dados de superfície médios horários, sendo que a actualização varia de acordo com o dataset escolhido.

* **[Ondulação](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L273)**: obtida a partir do produto global-analysis-forecast-wav-001-027.  Os pedidos do dataset da ondulação são realizados de acordo com o tempo atual e atualizados de trêsem três horas.
* **[Correntes](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L216)**: obtida a partir do produto global-analysis-forecast-phy-001-024.  O dataset é referente a 0.49 metros de profundidade e é atualizada de hora a hora.
* **[Salinidade](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L119)**: obtida a partir do produto global-analysis-forecast-phy-001-024.  O dataset é referente a 0.49 metros de profundidade e apenas é fornecido valores instantâneos a cada 6 horas. Assim, na aplicação é pedido apenas o valor diário.
* **[Temperatura da água](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L166)**:obtida a partir do produto global-analysis-forecast-phy-001-024. O dataset é referente a 0.49 metros de profundidade e é atualizada de hora a hora.


![waterTemp](https://user-images.githubusercontent.com/17862764/88921393-5c953180-d266-11ea-892e-182c62aa5bfa.png)


A aplicação destas camadas no globo é realizado pelo [WebMapServiceImageryProvider](https://cesium.com/docs/cesiumjs-ref-doc/WebMapServiceImageryProvider.html). Este recurso do CesiumJS fornece as imagens lado a lado hospedadas pelo servidor WMS. O url e o dataset dependem de qual camada a aplicar, assim como o time, que tem de corresponder a uma data e hora com uma atualização válida. Por último, no campo *colorscalerange* é indicado o intervalo de cores desejado para os dados.  Nas camadas adicionados à aplicação foram utilizados intervalos de cores padrão da Copernicus, o fornecedor do serviço. Que fornece ainda as legendas correspondentes.

#### Outras
As camadas de [batimetria](https://portal.emodnet-bathymetry.eu/services/), de [localizações de naufrágios](https://www.emodnet-humanactivities.eu/search-results.php?dataname=Ship+Wrecks) e de [densidade de tráfego](https://www.emodnet-humanactivities.eu/search-results.php?dataname=Vessel+Density+) tem um processo muito semelhante às referidas no ponto anterior. A maior diferença é o fornecedor do serviço de WMS e a ausênciado parâmetro de tempo por se tratar de dados menos dinâmicos.
* A **[camada de batimetria](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L357)** é disponibilizada pelo serviço EMODnet e contém apenas dados de profundidade dos oceanos na Europa. A profundidade é de marcada através de um mapa de cores e uma escala correspondente.
* A **[camada de localizações de naufrágios](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L316)** que, apesar de ser disponibilizada pela EMODnet, é fornecida pelo parceiro OceanWise. Os dados desta camada são referentes a todos os mares europeus e o nível de detalhe depende da escala de visualização.
* A **[camada de densidade média de tráfego](https://github.com/anaezes/coral/blob/master/src/app/components/EnvironmentComponent.tsx#L390)** mostra a distribuição de tráfego marítimo, com base na quantidade de posições recebidas ao longo de um ano numa certa unidade de área, no caso por quilómetro quadrado e é gerada a partir de dados AIS. É disponibilizado pela EMODnet através do serviço Web Map Service.


#### Modelos de Naufráfios
São mostrados quando o sistema se encontra na vista subaquática e permite visualizar modelos de naufrágios em 3D na sua posição conhecida. No decorrer da dissertação houve dificuldades no acesso aos modelos reais de naufrágios e, por isso, para representar estes dados nosistema foram escolhidos alguns modelos simbólicos em alguns casos, ou apenas a sinalização dolocal. Foi criado um ficheiro para indexar a informação de todos os modelos 3D disponíveis, contendo o assetId do Cesium ion, se existir, a latitude, a longitude e a profundidade.  A localização de cada um foi obtida através do serviço WMS fornecido pela EMODnet. O processo de carregamento segue a mesma metodologia que os ladrilhos da batimetria de forma a não serem [carregados](https://github.com/anaezes/coral/blob/ba340edd3950ad459bad37e0b8f74c419c6d47fd/src/app/components/EnvironmentComponent.tsx#L44) todos em simultâneo e cada modelo só é carregado se estiver próximo do AUV. Caso não exista um modelo 3D associado é indicado apenas o nome e a localização do náufrago.


![wrecks3d](https://user-images.githubusercontent.com/17862764/88921342-438c8080-d266-11ea-9c8f-abd2f91aa8bd.png)
