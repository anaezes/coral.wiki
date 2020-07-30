Este componente que também é iniciado assim que o utilizador escolhe o AUV. Estes dados exigem um maior tratamento e processamento de dados e por essa razão foi circunscrito a àreas deinteresse em específico. No caso, o Parque Natural do Litoral Norte (PNLN) em Esposende e mais tarde a costa junto à Administração dos Portos do Douro, Leixões e Viana do Castelo (APDL).

##### Processamento de Dados
Os dados de batimetria do PNLN foram obtidos através do serviço de download da EMODnet em formato geoTiff. Este formato é o standard TIFF contudo os dados são georeferenciados econtêm informação, e.g.sobre qual o sistema de coordenadas utilizado. O [Cesium ion](https://cesium.com/cesium-ion/) suporta o carregamento de GeoTIFFs contudo, devido à altimetria negativa dos dados de batimetria houve limitações neste sentido. A solução encontrada foi a conversão dos dados(.geotiff) em modelos 3D.obj. Para isso foi necessário converter de um sistema de coordenadas não projetado, ESPG:4326, para um projetado, ESPG:3857, usando a ferramenta gdalwarpl. Visto que a área do PNLN é extensa (252m²), esta foi dividida com o software QGIS em áreas menores iguais para não sobrecarregar o sistema. Após este processo foi utilizado o software Blender e o plugin BlenderGIS para transformar os Geotiffs em modelos 3D, no caso ficheiros .obj. Foi também necessário fazer um processo semelhante para incluir um mapa decores de acordo com as variações da altura do terreno.  Por fim, os modelos e texturas resultantes do processo foram carregadas no Cesium ion.

![diagram-color(1)](https://user-images.githubusercontent.com/17862764/88907564-ad019480-d250-11ea-8718-9b55969701da.png)


#### Aplicação
Em cada ciclo de renderização são verificados os ladrilhos a serem colocados e aqueles a ser retirados tendo como referência o ladrilho onde se encontra o AUV. Depois de calculado o vetor de translação com o processo anteriormente referido e o vetor de escalamento tendo em conta o exagero do terreno é então calculada a matriz final a aplicar ao 3DTile.

![bat2](https://user-images.githubusercontent.com/17862764/88907647-c6a2dc00-d250-11ea-822f-e67d57f94637.png)

![bat1](https://user-images.githubusercontent.com/17862764/88907649-c73b7280-d250-11ea-827f-6b424b62d913.png)