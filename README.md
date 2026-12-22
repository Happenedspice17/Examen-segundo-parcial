<div align="center">

<img src="docs/assets/banner.svg" alt="Examen segundo parcial" width="100%">

### Código del examen del segundo parcial (1.er semestre, octubre 2023)

![Estado](https://img.shields.io/badge/estado-terminado_oct_2023-6e7781?style=for-the-badge)
![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Licencia](https://img.shields.io/badge/licencia-MIT-yellow?style=for-the-badge)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Cómo funciona](#-cómo-funciona)
- [Cómo correrlo](#-cómo-correrlo)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
`Programa_3.cs` resuelve el ejercicio "Descubre el mensaje secreto": recorre los archivos de texto de una carpeta asignada, encuentra el carácter oculto en cada uno e indica su fila, columna y número de carácter.

## ⚙️ Cómo funciona
```mermaid
flowchart LR
  A[Carpeta Mensaje_secreto] --> B[Lee cada archivo]
  B --> C[Busca el carácter oculto<br/>fila · columna · n.º]
  C --> D[Arma el mensaje completo]
```

## 🚀 Cómo correrlo
Es un script C# de nivel superior (sin `Main`). Cambia la variable `path` a la carpeta con los archivos y córrelo, por ejemplo con `dotnet script Programa_3.cs` o dentro de un proyecto de consola.

## 🗂️ Estructura
| Archivo | Qué es |
|---|---|
| `Programa_3.cs` | Solución del examen (70 líneas) |
| `LICENSE` | MIT |
| `tools/mapa.py` | Genera `MAPA.md` |

## 🤖 Para Claude y otras IAs
Lee `MAPA.md` y `CLAUDE.md`. Trabajo terminado: no lo cambies.

## 📄 Licencia
[MIT](LICENSE) © 2023 Happenedspice17 (Carlos Emiliano Escamilla Garibay).
