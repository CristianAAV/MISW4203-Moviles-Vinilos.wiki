# [Sprint 3](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/wiki/Sprint-3)

# Reunión semana 7
[acta-7-aplicaciones-moviles.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15340393/acta-7-aplicaciones-moviles.pdf)

# Estrategia de pruebas
[Estrategia de prueba.pdf](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15372855/Estrategia.de.prueba.pdf)


# Resultados de la ejecucion de pruebas de reconocimiento - Monkeys
Para todas las pruebas generamos 1000 eventos, eso esta reflejado en el parametro "-v 1000", en ninguna de las 4 pruebas se evidenciaron errores o ANRs, los comandos udtilizados y los resultados se detallan a continuacion:

1. Generamos los eventos de manera aleatoria:
- adb shell monkey -p com.example.mis4203movilvinilosjpc -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424611/prueba01.txt)

2. Generamos los eventos ignorando eventos que causen algun error en el sistema
- adb shell monkey -p com.example.mis4203movilvinilosjpc --ignore-crashes -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424637/prueba02.txt)

3. Solo generamos eventos de tipo toque
- adb shell monkey -p com.example.mis4203movilvinilosjpc --pct-touch 100 -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424648/prueba03.txt)

4. Se generarán eventos de los cuales el 40% de los eventos serán toques, el 30% de los eventos serán movimientos y el 30% eventos de tipo trackball.
- adb shell monkey -p com.example.mis4203movilvinilosjpc --pct-touch 40 --pct-motion 30 --pct-trackball 30 -v 1000
- [resultados](https://github.com/CristianAAV/MISW4203-Moviles-Vinilos/files/15424650/prueba04.txt)

