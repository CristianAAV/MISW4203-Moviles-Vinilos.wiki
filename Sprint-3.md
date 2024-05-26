# [Sprint 3](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/wiki/Sprint-3)

# Reuniones
[acta-7-aplicaciones-moviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15340393/acta-7-aplicaciones-moviles.pdf)

[acta-8-aplicaciones-moviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15441544/acta-8-aplicaciones-moviles.pdf)

# Estrategia de pruebas
[Estrategia de pruebas sprint 3.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445604/Estrategia.de.pruebas.sprint.3.pdf)

[Inventario de pruebas exploratorias.xlsx](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445279/Inventario.de.pruebas.exploratorias.xlsx)

# Prueba de perfilamiento
[Prueba de perfilamiento.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445244/Prueba_de_desempeno.pdf)

* Samsung M31
https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/87702dee-3bb4-49af-8db4-aed7f9aec215

* Redmi Note 12
https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/ba69f04a-fcd7-4a6f-9d73-5255666f1be3

*Samsung A22
https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/e8f94463-99a1-444d-9e88-06af2193221b



# Analisis de desempeño
[Análisis de desempeño I3.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445037/Analisis.de.desempeno.I3.pdf)

# Resultado de pruebas
## Pruebas unitarias
Las pruebas unitarias fueron desarrolladas con JUnit y Mockito

| Nombre de Archivo          | Identificación de la Prueba                              | Estado   |
|----------------------------|----------------------------------------------------------|----------|
| AlbumsRepositoryTest.kt    | testPostCommentsAlbums_shouldCallAlbumsService           | Exitoso  |
| AlbumsRepositoryTest.kt    | testPostCreacionAlbums_shouldCallAlbumsService           | Exitoso  |
| AlbumsRepositoryTest.kt    | testPostCommentsAlbums_shouldPassCorrectDataToService    | Exitoso  |
| AlbumsRepositoryTest.kt    | testPostCreacionAlbums_shouldPassCorrectDataToService    | Exitoso  |

# Pruebas E2E
 * [Video Pruebas E2E](https://youtu.be/eZmErbH_jFg)

## spec" Reporter:
------------------------------------------------------------------

* » \test_e2e\specs\albums.comentar.e2e.js

* Test Comment Album

   ✓ should navigate to details activity when "Enviar" exits

   ✓ should display the detail album text label commets on the screen

   ✓ should display the detail album text comments on the screen

   ✓ should display the detail album write comment on the screen

   ✓ should display the detail album comment album on the screen
 
5 passing (21.6s)

------------------------------------------------------------------

* » \test_e2e\specs\albums.create.e2e.js

* test albums create

   ✓ should display the album create field nombre on the screen

   ✓ should display the album create field Artista on the screen

   ✓ should display the album create field Genero on the screen

   ✓ should display the album create field Record on the screen

   ✓ should display the album create field Record on the screen

   ✓ should display the album create field descripcion on the screen

   ✓ should display the album Button create y create Album on the screen

 7 passing (47.6s)

------------------------------------------------------------------

* » \test_e2e\specs\albums.detalles.e2e.js

* Test Albums Detail

   ✓ should navigate to details activity when "Detalles" button is clicked

   ✓ should display the detail album title on the screen

   ✓ should display the detail album performer on the screen

   ✓ should display the detail album genre on the screen

   ✓ should display the detail album date on the screen

5 passing (7.3s)

------------------------------------------------------------------

* » \test_e2e\specs\albums.list.e2e.js

* test albums list

   ✓ should display the album title on the screen

   ✓ should display the album performer on the screen

   ✓ should display the button detalles on the screen

   ✓ should display the thir album performer on the screen
 
4 passing (12.2s)

------------------------------------------------------------------

* » \test_e2e\specs\app.e2e.js

* title app

   ✓ should display the app title on the screen

   ✓ should display the app tab Albums on the screen

   ✓ should display the app tab Artistas on the screen

   ✓ should display the app tab Coleccionistas on the screen
 
4 passing (28s)

------------------------------------------------------------------

* » \test_e2e\specs\artist.detalles.e2e.js

* test detail Artist

   ✓ should navigate to details activity when "Detalles" button is clicked

   ✓ should display the detail Artist name on the screen

   ✓ should display the cover of artist detail on the screen

   ✓ should display the detail description artist on the screen

   ✓ should display the detail artist albums on the screen
 
5 passing (5.4s)

------------------------------------------------------------------

* » \test_e2e\specs\artista.list.e2e.js

* tests Artist list

   ✓ should display the Artista Name on the list screen

   ✓ should display the artist name on the screen

   ✓ should display the second artist name  on the screen

   ✓ should display the button detalles of artista on the screen

   ✓ should display the cover of artist on the screen

 5 passing (13s)

------------------------------------------------------------------

* » \test_e2e\specs\collector.detalles.e2e.js

* test detail Collector

   ✓ should navigate to details activity when "Detalles" button is clicked

   ✓ should display the detail Collector name on the screen

   ✓ should display the number of collector detail on the screen

   ✓ should display the email of collector detail on the screen

   ✓ should display the album of collector detail on the screen

   ✓ should display the artis of collector detail on the screen

 6 passing (4.5s)

------------------------------------------------------------------

* » \test_e2e\specs\collector.list.e2e.js

* tests Collector list

   ✓ should display the Collector Name on the list screen

   ✓ should display the second Collector Name on the list screen

   ✓ should display the secund Collector Name on the list screen

   ✓ should display the button detalles of collector on the screen

 4 passing (7.6s)

Spec Files:      9 passed, 9 total (100% completed) in 00:04:05

## Pruebas Test Lab Rippers
[Pruebas Ripper con Test Lab.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15441568/Pruebas.Ripper.con.Test.Lab.pdf)

# Resultados de la ejecucion de pruebas de reconocimiento - Monkeys
Para todas las pruebas generamos 1000 eventos, eso esta reflejado en el parametro "-v 1000", en ninguna de las 4 pruebas se evidenciaron errores o ANRs, los comandos udtilizados y los resultados se detallan a continuacion:

1. Generamos los eventos de manera aleatoria:
- adb shell monkey -p com.example.mis4203movilvinilosjpc -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424611/prueba01.txt)

2. Generamos los eventos ignorando aquellos que causen algun error en el sistema
- adb shell monkey -p com.example.mis4203movilvinilosjpc --ignore-crashes -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424637/prueba02.txt)

3. Solo generamos eventos de tipo toque
- adb shell monkey -p com.example.mis4203movilvinilosjpc --pct-touch 100 -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424648/prueba03.txt)

4. Generamos eventos de tal manera que el 40% de ellos serán toques, el 30% serán movimientos y el 30% eventos de tipo trackball.
- adb shell monkey -p com.example.mis4203movilvinilosjpc --pct-touch 40 --pct-motion 30 --pct-trackball 30 -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424650/prueba04.txt)

# Resultados de la ejecucion de las herramientas de accesibilidad
Luego de instalar la aplicacion sugerida (Test de Accesibilidad), se procedio a ejecutar el analisis de acuerdo a las instrucciones indicadas, a continuacion detallamos el video demostrativo de la ejecucion de la herramienta asi como los resultados obtenidos:
- [demostracion](https://www.youtube.com/shorts/_ra1gD_huGs)
- [resultado de la evaluacion](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15425299/results_Vinylos-E18_2024-05-23-18_50_53.zip)

Adicionalmente, colocamos etiquetas como "ContentDescription" y "semantics" en nuestro codigo:

![accesibilidad_codigo](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142269475/7144fda7-7fac-47ec-b9c6-14fff3c4b7ee)

# Uso de hilos secundarios
[Trabajos en hilos secundarios.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15285082/Trabajos.en.hilos.secundarios.pdf)


# Microoptimización de Código
Tras realizar un análisis en SonarQube y Android Studio, se han implementado las siguientes microoptimizaciones:
[Micro-optimizaciones.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15281281/Micro-optimizaciones.pdf)

# Demostracion de la implementación de Internacionalizacion
Luego de implementar la internacionalización a nuestro proyecto, podemos apreciar que los textos se encuentran en 2 idiomas:
1. Español

![app_spanish](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142269475/b1f54ab5-7d6a-4848-803b-89786bdac29d)

2. Ingles

![app_english](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142269475/cb47247e-ab7c-4a56-8763-8ec525a29f39)

3. Podemos apreciar una muestra del cambio de idioma de la aplicaicon modificando las configuraciones del telefono: [demo](https://youtube.com/shorts/tA4Ylgj-5kQ)
# [Retrospectiva](https://miro.com/app/board/uXjVKEJZPl4=/?share_link_id=762376649489)
* Retrospectiva

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/b27b6a7e-3eb9-45c6-b44a-d7ec9b62981a)

* Compromisos y Acciones de mejora

![image](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/assets/142316997/e8dec682-073f-4392-9045-216a80c7d229)



