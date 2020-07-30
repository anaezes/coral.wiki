Estas camadas aplicadas ao Globo são obtidas através de Web Map Services (WMS [documentação](https://www.ogc.org/standards/wms) e breve explicação [aqui](http://www.e-cartouche.ch/content_reg/cartouche/webservice/en/html/wms_learningObject1.html) ) versão 1.3.0, um protocolo que fornece imagens de mapas georreferenciados através de pedidos HTTP. 

![pedidoWMS](https://user-images.githubusercontent.com/17862764/88908835-4e3d1a80-d252-11ea-89ba-0a13a586acfe.png)

A estrutura base do pedido é esta, contudo em cada um dos datasets existem algumas diferenças a ler na documentação do mesmo.

#### Meteorológicas
Os dados meteorológicos incluídos no sistema são a ondulação, as correntes, a salinidade e atemperatura da água.  O serviço WMS é fornecido pela Copernicus e foram utilizados dois produtos distintos. O produto [global-analysis-forecast-wav-001-027](https://resources.marine.copernicus.eu/?option=com_csw&view=details&product_id=GLOBAL_ANALYSIS_FORECAST_WAV_001_027) fornece valores instantâneos de 3 em 3 horas e o produto [global-analysis-forecast-phy-001-024](https://resources.marine.copernicus.eu/?option=com_csw&view=details&product_id=GLOBAL_ANALYSIS_FORECAST_PHY_001_024) que fornece dados de superfície médios horários, sendo que a actualização varia de acordo com o dataset escolhido.

* **Ondulação**: obtida a partir do produto global-analysis-forecast-wav-001-027.  Os pedidos do dataset da ondulação são realizados de acordo com o tempo atual e atualizados de trêsem três horas.
* **Correntes**: obtida a partir do produto global-analysis-forecast-phy-001-024.  O dataset é referente a 0.49 metros de profundidade e é atualizada de hora a hora.
* **Salinidade**: obtida a partir do produto global-analysis-forecast-phy-001-024.  O dataset é referente a 0.49 metros de profundidade e apenas é fornecido valores instantâneos a cada 6 horas. Assim, na aplicação é pedido apenas o valor diário.
* **Temperatura da água**: obtida a partir do produto global-analysis-forecast-phy-001-024. O dataset é referente a 0.49 metros de profundidade e é atualizada de hora a hora.

A aplicação destas camadas no globo é realizado pelo [WebMapServiceImageryProvider](https://cesium.com/docs/cesiumjs-ref-doc/WebMapServiceImageryProvider.html). Este recurso do CesiumJS fornece as imagens lado a lado hospedadas pelo servidor WMS. O url e o dataset dependem de qual camada a aplicar, assim como o time, que tem de corresponder a uma data e hora com uma atualização válida. Por último, no campo *colorscalerange* é indicado o intervalo de cores desejado para os dados.  Nas camadas adicionados à aplicação foram utilizados intervalos de cores padrão da Copernicus, o fornecedor do serviço. Que fornece ainda as legendas correspondentes.

#### Outras
As camadas de batimetria, de localizações de naufrágios e de densidade de tráfego tem um processo muito semelhante às referidas no ponto anterior. A maior diferença é o fornecedor do serviço de WMS e a ausênciado parâmetro de tempo por se tratar de dados menos dinâmicos.
* A **camada de batimetria** é disponibilizada pelo serviço EMODnet e contém apenas dados de profundidade dos oceanos na Europa. A profundidade é de marcada através de um mapa de cores e uma escala correspondente.
* A **camada de localizações de naufrágios** que, apesar de ser disponibilizada pela EMODnet, é fornecida pelo parceiro OceanWise. Os dados desta camada são referentes a todos os mares europeus e o nível de detalhe depende da escala de visualização.
* A **camada de densidade média de tráfego** mostra a distribuição de tráfego marítimo, com base na quantidade de posições recebidas ao longo de um ano numa certa unidade de área, no caso por quilómetro quadrado e é gerada a partir de dados AIS. É disponibilizado pela EMODnet através do serviço Web Map Service.