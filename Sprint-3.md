# [Sprint 3](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/wiki/Sprint-3)

# Reuniones
[acta-7-aplicaciones-moviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15340393/acta-7-aplicaciones-moviles.pdf)

[acta-8-aplicaciones-moviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15441544/acta-8-aplicaciones-moviles.pdf)

# Estrategia de pruebas
[Estrategia_de_pruebas_sprint_3.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445243/Estrategia_de_pruebas_sprint_3.pdf)

[Inventario de pruebas exploratorias.xlsx](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445279/Inventario.de.pruebas.exploratorias.xlsx)

# Prueba de perfilamiento
[Prueba_de_desempeño.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15445244/Prueba_de_desempeno.pdf)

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



