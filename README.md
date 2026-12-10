# Piedra, Papel o Tijera – Actividad 7: Persistencia de Datos con struct + fstream (LPR 2026)

Mini juego de consola en C++ contra la IA. Cada partida se guarda en una estructura `Partida` y se escribe en disco (`data/historial_partidas.txt`), por lo que el historial se conserva al cerrar y volver a abrir el programa.

**E.E.S.T. N.° 1 "Eduardo Ader" – Vicente López** · Laboratorio de Programación 5° 3° · Prof. Mansilla Muñoz York E.

## Estudiante

Ian Quiroga – 5.º 3.ª

Cuenta de GitHub: [pachusUwu](https://github.com/pachusUwu) · Nombre visible: **IanQuiroga**

## Compilar y ejecutar

Todos los comandos se escriben en la terminal integrada de Visual Studio Code (**Ctrl + Ñ**), con la carpeta `piedrapapelotijera` abierta en VS Code. No se usa CMD, PowerShell ni MSYS2 por fuera de VS Code.

```powershell
g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe
.\src\piedrapapelotijera.exe
```

## Persistencia

```cpp
ofstream archivo("data/historial_partidas.txt", ios::app);  // escribe al final
ifstream archivo("data/historial_partidas.txt");            // lee el historial
```

## Repositorios

- GitHub: https://github.com/pachusUwu/piedrapapelotijera
- GitLab: https://gitlab.com/pachusUwu/Piedrapapelotijera

## Documentación

- [Informe APA v7](docs/InformeEEST1_LPR2026_ACT07_QuirogaIan_Informe_v1.0.0.pdf)
- [Manual del programador](docs/manuales/manual_programador_v1.0.0.md) · [Manual del usuario](docs/manuales/manual_usuario_v1.0.0.md)
- [CHANGELOG](docs/CHANGELOG.md)
