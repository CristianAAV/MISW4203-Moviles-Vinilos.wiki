# [Sprint 2](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/wiki/Sprint-2)

# Reunión semana 5
[Acta 5 reunion Aplicaciones Moviles .pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15214960/Acta.5.reunion.Aplicaciones.Moviles.pdf)

# Resultado de pruebas
## Pruebas unitarias
Las pruebas unitarias fueron desarrolladas con JUnit y mockito
| Nombre de Archivo           | Identificación de la Prueba                                         | Estado  |
|-----------------------------|----------------------------------------------------------------------|---------|
| CollectorsRepositoryTest.kt | testGetCollectorsFlow_success                                        | Exitoso |
| CollectorsRepositoryTest.kt | testGetCollectorFlow_success                                         | Exitoso |
| CollectorsRepositoryTest.kt | testGetCollectorsFlow_empty                                          | Exitoso |
| CollectorsRepositoryTest.kt | testGetCollectorFlow_error                                           | Exitoso |
| ArtistRepositoryTest.kt     | test getArtistFlow returns empty list                                | Exitoso |
| ArtistRepositoryTest.kt     | test getArtistDetalleFlow with invalid artistId returns null         | Exitoso |
| ArtistRepositoryTest.kt     | test getPrizeFlow with invalid prizeId returns null                   | Exitoso |
| DataItemArtistaTest.kt     | testDataItemArtistaToString                                           | Exitoso |
| DataItemArtistaTest.kt     | testDataItemArtistaEquality                                           | Exitoso |
| DataItemArtistaTest.kt     | testDataItemArtistaHashCode                                           | Exitoso |
| DataItemArtistaTest.kt     | testDataItemArtistaAlbumEquality                                      | Exitoso |
| DataItemArtistaTest.kt     | testDataItemArtistaPerformerPrizeEquality                             | Exitoso |
| DataItemCollectorsTest.kt  | testDataItemCollectorsEquality_DifferentIds                           | Exitoso |
| DataItemCollectorsTest.kt  | testDataItemCollectorsEquality_DifferentNames                         | Exitoso |
| DataItemCollectorsTest.kt  | testDataItemCollectorsEquality_Null                                   | Exitoso |
| DataItemCollectorsTest.kt  | testDataItemCollectorsEquality_DifferentType                          | Exitoso |

# Microoptimización de Código
Tras realizar un análisis exhaustivo en SonarQube y Android Studio, se han implementado las siguientes microoptimizaciones:
[Micro-optimizaciones.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15281281/Micro-optimizaciones.pdf)


