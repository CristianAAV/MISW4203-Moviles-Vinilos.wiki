# [2. Iteracion 1 de desarrollo ](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/wiki/Sprint-1)

# Reunión semana 3
[Acta 3 Reunión Aplicaciones Móviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15050112/Acta.3.Reunion.Aplicaciones.Moviles.pdf)

# Reunión semana 4
[Acta 4 Reunión Aplicaciones Móviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15124912/Acta.4.Reunion.Aplicaciones.Moviles.pdf)

## Estrategia de pruebas
[Estrategia de pruebas.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15143035/Estrategia.de.pruebas.pdf)

 ### Recursos Económicos para la contratación de servicios/personal y distribución de esfuerzo
[Presupuesto y distribucion de esfuerzo.xlsx](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15143006/Presupuesto.y.distribucion.de.esfuerzo.xlsx)
 ### Inventario de pruebas exploratorias
[Inventario de pruebas exploratorias.xlsx](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15143008/Inventario.de.pruebas.exploratorias.xlsx)

## Resultados de las pruebas
### Pruebas exploratorias
| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester     | Funcionalidad                            | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario                                             | Enlace a video de la prueba                                     | Errores encontrados (Id de las incidencias) |
|----------------------------|---------------------|------------------|------------------------------------------|----------------------------------|----------------------------------------------|------------------------------------------------------------------|------------------------------------------------------------------|--------------------------------------------|
| PRUEBA 1                   | 20/4/2023          | Cristian Arias   | Despliegue de lista de álbumes          | Funcional                        | Positivo                                     | Exploración de álbumes disponibles.                            | [Ver video](https://youtu.be/fd6rKerhapQ)                     | Ninguno                                      |
| PRUEBA 2                   | 20/4/2023          | Emerson Chaparro | Gestión de casos vacíos                | Funcional                        | Positivo                                     | Catálogo vacío.                                                | [Ver video](https://www.youtube.com/shorts/axC3LAicwmU)      | Ninguno                                      |
| PRUEBA 3                   | 20/4/2023          | Oscar Manco      | Visualización de detalles de álbum     | Funcional                        | Positivo                                     | Detalles del álbum seleccionado.                              | [Ver video](https://youtu.be/SCSrcf_TJ-8)                     | Ninguno                                      |
| PRUEBA 4                   | 20/4/2023          | Juan Vallejos    | Instalación y Apertura de la APK en diferentes dispositivos móviles Android | Funcional                        | Positivo                                     | Instalar la aplicación en diferentes móviles Android y verificar no que presente, errores de instalación. | [Ver video](https://uniandes-my.sharepoint.com/:v:/g/personal/j_vallejosg_uniandes_edu_co/EWnesK6lHxdDvADaKG0OrDABZNex6h3vpQB5oayi02Kk9g?e=frb877) | Ninguno                                      |

### Pruebas unitarias
Las pruebas unitarias fueron desarrolladas con JUnit y mockito
| Nombre de Archivo        | Identificación de la Prueba | Estado    |
|--------------------------|------------------------------|-----------|
| DataItemAlbumsTests.kt  | `testDataItemAlbums`           | Exitoso   |
| DataItemAlbumsTests.kt  | `testTrack`                    | Exitoso   |
| DataItemAlbumsTests.kt  | `testPerformer`                | Exitoso   |
| DataItemAlbumsTests.kt  | `testComment`                  | Exitoso   |
| AlbumsRepositoryTest.kt | `getAlbumsFlow`              | Exitoso   |
| AlbumsRepositoryTest.kt | `getAlbumFlow`               | Exitoso   |
| AlbumsRepositoryTest.kt | `getAlbumsFlow`              | Exitoso   |
| AlbumsRepositoryTest.kt | `all albums should have specified properties` | Exitoso   |

### Pruebas E2E
| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester     | Funcionalidad                            | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario                                             | Enlace a video de la prueba                                     | Errores encontrados (Id de las incidencias) |
|----------------------------|---------------------|------------------|------------------------------------------|----------------------------------|----------------------------------------------|------------------------------------------------------------------|------------------------------------------------------------------|--------------------------------------------|
| PRUEBA 1                   | 28/04/2023          | Cristian Arias   | Validacion del titulo de la app         | Funcional                        | Positivo                                     | validar que en la navegacion de la pagina se vea el titulo                            | [Video de pruebas](https://youtu.be/QRcpWYVfITg)                   | Ninguno                                      |
| PRUEBA 2                   | 28/04/2023          | Emerson Chaparro | Validacion del titulo del album     | Funcional                        | Positivo                                     | Validar que se cargue el nombre del primer album de la base de datos                                                |    [Video de pruebas](https://youtu.be/QRcpWYVfITg)  | Ninguno                                      |
| PRUEBA 3                   | 28/04/2023          | Juan Vallejos     | Validacion performance del album    | Funcional                        | Positivo                                     | Validacion  que el aplicativo cargue el nombre de el performance de un album de la BD                            |        [Video de pruebas](https://youtu.be/QRcpWYVfITg)             | Ninguno                                      |
| PRUEBA 4                   | 28/04/2023          | Oscar Manco    |  Navegacion a otra actividad (detalle album)| Funcional                        | Positivo                                     | Se valida que el aplicativo navega correctamente cuando precionamos el btn detalle de un album, e identificamos que existe un componenete de la segunda actividad |[Video de pruebas](https://youtu.be/QRcpWYVfITg)  | Ninguno                                      |

## Diagramas de arquitectura 

* Diagrama de clases

![Diagrama_datos-ClasesSemi Completo drawio](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/64a08677-51b7-4580-8c96-81677cee0542)

* Diagrama de Contexto

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/afec64f5-827e-4246-bf67-ba8c9f8701bd)

* Diagrama de Datos

![datos-DatosSemi Completo drawio](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/c6b5456c-05ff-4302-a17c-0a9c5685f239)

* Diagrama de Componentes

![componentes](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142269475/322510a0-ca3f-4385-bbb7-100c61e30ab5)

* Diagrama de Paquetes

![paquetes](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142269475/2ba9394f-eb3d-4572-b968-c74198125079)


## Grafico de velocidad
![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/25471150-4c8b-4b8d-8e92-7299b5290fee)

## [Retrospectiva Star Fish](https://miro.com/app/board/uXjVKNuxoWI=/?share_link_id=540800696182)

* Retrospectiva

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/98fb820e-f39d-4856-bfda-d52247ab4459)


* Decisiones

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/4d6f62e8-5f89-4e9a-8655-fde6096ae1c6)




