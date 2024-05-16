# [Sprint 2](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/wiki/Sprint-2)

# Reunión semana 5
[Acta 5 reunion Aplicaciones Moviles .pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15214960/Acta.5.reunion.Aplicaciones.Moviles.pdf)

[Acta 6 Reunión Aplicaciones Móviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15284413/Acta.6.Reunion.Aplicaciones.Moviles.pdf)

# Utilizacion DaoS.
El Daos esta implementado para las listas quedan guardas en el cache por ende las listas quedan almacenadas y se pueden consultar sin tener internet. 

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/cfb4a6af-2d0c-45fc-b8a1-e6658a6e643d)
![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/81267811-70a2-4fd1-8427-7ec0c50a5945)
![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/46d15d1b-9d0d-4b72-9e98-67ffc7bb565c)

[Video Funcionamiento y errores de la implementacion Daos](https://youtu.be/8Yjop8QChBQ)



## Grafico de velocidad
![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/c7f309e3-b4d2-41fd-8e06-4b50b67edfd7)

## [Retrospectiva Star Fish]()

* Retrospectiva


# Resultado de pruebas

## Pruebas exploratorias

[Sprint 2 - Estrategia de pruebas.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15285114/Sprint.2.-.Estrategia.de.pruebas.pdf)

[Sprint 2 - Inventario de pruebas exploratorias.xlsx](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15288684/Sprint.2_Inventario.de.pruebas.exploratorias.xlsx)


| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester    | Funcionalidad                                     | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario                                            | Enlace a video de la prueba                                       | Errores encontrados (Id de las incidencias)        |
|----------------------------|---------------------|-----------------|---------------------------------------------------|---------------------------------|-------------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------|---------------------------------------------------|
| PRUEBA 5                   | 08/05/2024          | Cristian Arias  | Prueba de los botones detalles y volver de cada categoría | Funcional                       | Positivo                               | Realizar la prueba de la funcionalidad de los botones de detalles y volver de los detalles. | [Video](https://youtube.com/shorts/oCyFnGi58Y4)               | [Issue #131](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/issues/131) |
| PRUEBA 6                   | 11/05/2024          | Juan Vallejos   | Verificar detalles Artistas                       | Funcional                       | Positivo                               | Verificar que al hacer clic en el listado de los artistas se ve el detalle de dicho artista. | [Video](https://www.youtube.com/shorts/is9ROOThYhs)           | Ninguno                                                 |
| PRUEBA 7                   | 08/05/2024          | Oscar Manco      | Desplazamiento por las categorías de la aplicación | Funcional                       | Positivo                               | Realizar desplazamiento por las categorías de la aplicación validando la funcionalidad normal de cada lista. | [Video](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/147566679/c1a67643-f27b-4bf7-b894-e30795fc1173) | [Issue #129](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/issues/129) |
| PRUEBA 8                   | 11/05/2023          | Emerson Chaparro | Verificar detalles coleccionistas                 | Funcional                       | Positivo                               | Verificar que al hacer clic en el listado de los Coleccionistas se ve el detalle de dicho artista. | [Video](https://youtu.be/9g3L38ENbOE)                          | Ninguno                                                 |
| PRUEBA 9                  | 12/05/2023          | Cristian Arias | Validacion funcionamiento Daos Lista de Albums - Artistas - Coleccionistas                 | Funcional                       | Positivo                               | Verificar que al hacer clic en el listado de los Coleccionistas se ve el detalle de dicho artista. | [Video](https://youtu.be/8Yjop8QChBQ)                          | https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/issues/147 <br> https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/issues/146|




## Pruebas unitarias
Las pruebas unitarias fueron desarrolladas con JUnit y mockito
| Nombre de Archivo           | Identificación de la Prueba                                          | Estado  |
|-----------------------------|----------------------------------------------------------------------|---------|
| CollectorsRepositoryTest.kt | testGetCollectorFlow_success                                         | Exitoso |
| CollectorsRepositoryTest.kt | testGetCollectorsFlow_empty                                          | Exitoso |
| CollectorsRepositoryTest.kt | testGetCollectorFlow_error                                           | Exitoso |
| ArtistRepositoryTest.kt     | test getArtistDetalleFlow with invalid artistId returns null         | Exitoso |
| ArtistRepositoryTest.kt     | test getPrizeFlow with invalid prizeId returns null                  | Exitoso |
| ArtistRepositoryTest.kt     | test getPrizeFlow returns prize                                      | Exitoso |
| DataItemArtistaTest.kt      | testDataItemArtistaToString                                          | Exitoso |
| DataItemArtistaTest.kt      | testDataItemArtistaEquality                                          | Exitoso |
| DataItemArtistaTest.kt      | testDataItemArtistaHashCode                                          | Exitoso |
| DataItemArtistaTest.kt      | testDataItemArtistaAlbumEquality                                     | Exitoso |
| DataItemArtistaTest.kt      | testDataItemArtistaPerformerPrizeEquality                            | Exitoso |
| DataItemCollectorsTest.kt   | testDataItemCollectorsEquality_DifferentIds                          | Exitoso |
| DataItemCollectorsTest.kt   | testDataItemCollectorsEquality_DifferentNames                        | Exitoso |
| DataItemCollectorsTest.kt   | testDataItemCollectorsEquality_Null                                  | Exitoso |
| DataItemCollectorsTest.kt   | testDataItemCollectorsEquality_DifferentType                         | Exitoso |


## Pruebas e2e
Las pruebas e2e fueron desarrolladas con Appium, WebDriverio y UIAutomator2

| Nombre de Archivo           | Identificación de la Prueba                                         | Estado  |
|-----------------------------|---------------------------------------------------------------------|---------|
| albums.detalles.e2e.js     | should navigate to details activity when "Detalles" button is clicked| Exitoso |
| albums.detalles.e2e.js     | should display the detail album title on the screen                  | Exitoso |
| albums.detalles.e2e.js     | should display the detail album performer on the screen              | Exitoso |
| albums.detalles.e2e.js     | should display the detail album genre on the screen                  | Exitoso |
| albums.detalles.e2e.js     | should display the detail album date on the screen                   | Exitoso |
| albums.detalles.e2e.js     | should display the detail album date on the screen                   | Exitoso |
| albums.list.e2e.js         | should display the album title on the screen                         | Exitoso |
| albums.list.e2e.js         | should display the album performer on the screen                     | Exitoso |
| albums.list.e2e.js         | should display the button detalles on the screen                     | Exitoso |
| albums.list.e2e.js         | should display the thir album performer on the screen                | Exitoso |
| app.e2e.js                 | should display the app title on the screen                           | Exitoso |
| app.e2e.js                 | should display the app tab Albums on the screen                      | Exitoso |
| app.e2e.js                 | should display the app tab Artistas on the screen                    | Exitoso |
| app.e2e.js                 | should display the app tab Coleccionistas on the screen              | Exitoso |
| artist.detalles.e2e.js     | should navigate to details activity when "Detalles" button is clicked | Exitoso |
| artist.detalles.e2e.js     | should display the detail Artist name on the screen                  | Exitoso |
| artist.detalles.e2e.js     | should display the cover of artist detail on the screen              | Exitoso |
| artist.detalles.e2e.js     | should display the detail description artist on the screen           | Exitoso |
| artist.detalles.e2e.js     | should display the detail artist albums on the screen                | Exitoso |
| artista.list.e2e.js        | should display the Artista Name on the list screen                   | Exitoso |
| artista.list.e2e.js        | should display the artist name on the screen                         | Exitoso |
| artista.list.e2e.js        | should display the second artist name  on the screen                 | Exitoso |
| artista.list.e2e.js        | should display the button detalles of artista on the screen          | Exitoso |
| artista.list.e2e.js        | should display the cover of artist on the screen                     | Exitoso |
| collector.detalles.e2e.js | should navigate to details activity when "Detalles" button is clicked | Exitoso |
| collector.detalles.e2e.js | should display the detail Collector name on the screen                | Exitoso |
| collector.detalles.e2e.js | should display the number of collector detail on the screen           | Exitoso |
| collector.detalles.e2e.js | should display the email of collector detail on the screen            | Exitoso |
| collector.detalles.e2e.js | should display the album of collector detail on the screen            | Exitoso |
| collector.detalles.e2e.js | should display the artis of collector detail on the screen            | Exitoso |
| collector.list.e2e.js      | should display the Collector Name on the list screen                 | Exitoso |
| collector.list.e2e.js      | should display the second Collector Name on the list screen          | Exitoso |
| collector.list.e2e.js      | should display the thir Collector Name on the list screen            | Exitoso |
| collector.list.e2e.js      | should display the button detalles of collector on the screen        | Exitoso |

* Spec Files:      7 passed, 7 total (100% completed) in 00:02:12

# Pruebas de Perfilamiento:
Informe de pruebas: [PROFILE PERFORMER.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15285011/PROFILE.PERFORMER.pdf)

| Dispositivo           | Identificación de la Prueba                               | Evidencias | Estado  |
|-----------------------|-----------------------------------------------------------|------------|---------|
| Tecno Pova 5          | Prueba de perfilamiento Profile App Complete Data sobre Tecno Pova 5 | [Celular](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/d66ba6c8-70a5-4063-b515-0668aa34e45b) <br> [Profile App Complete Data](https://youtu.be/_c1hIng1Bak)| Exitoso |
| Samsung A22 5G | Prueba de perfilamiento Profile App Complete Data sobre Samsung A22 5G  | [Celular](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/3f582062-a089-42ad-ad34-288e3a756826) <br> [Profile App Complete Data](https://youtu.be/v1bKF5y1m28)| Exitoso |
| Samsung M31  |Prueba de perfilamiento Profile App Complete Data sobre Samsung M31 | [Celular](https://youtu.be/BGCl7919gxM) <br> [Profile App Complete Data](https://youtu.be/MMX6emv4CdM)| Exitoso |

# Uso de hilos secundarios
[Trabajos en hilos secundarios.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15285082/Trabajos.en.hilos.secundarios.pdf)


# Microoptimización de Código
Tras realizar un análisis en SonarQube y Android Studio, se han implementado las siguientes microoptimizaciones:
[Micro-optimizaciones.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15281281/Micro-optimizaciones.pdf)

# Análisis de desempeño
[Análisis de desempeño.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15285193/Analisis.de.desempeno.pdf)

* [Retrospectiva](https://miro.com/app/board/uXjVKINzf50=/?share_link_id=738710514451)

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/1f9cea6d-7360-4335-956a-d0e9b1a85d02)

* Decisiones

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/bd97096a-1f1e-4ba8-852e-cb3d5c724f0c)


