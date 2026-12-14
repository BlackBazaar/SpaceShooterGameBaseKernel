# Space Shooter Game - Base Kernel (C)

A Space Shooter game written in C that runs directly as a **bare-metal kernel**, without an operating system underneath. It is built on top of a base kernel project and shows how input, drawing and game logic can be handled with no OS services.

## Repository contents

| Path | Description |
| --- | --- |
| `BaseProject/` | Kernel project with its Makefile and sources |
| `main.c (main file in BaseProject-kernel).txt` | Copy of the main source file, kept here for quick reading |
| `Space Shooter Game.pdf` | Project documentation |
| `Readme.txt` | Original run notes |

## Getting started

```bash
git clone https://github.com/BlackBazaar/SpaceShooterGameBaseKernel.git
cd SpaceShooterGameBaseKernel/BaseProject
make run
```

`make run` is the entry point defined by the project's Makefile.

## Tech stack

- C
- Makefile based kernel build

## Other versions of this game

The same Space Shooter idea was implemented on several platforms:

| Version | Platform |
| --- | --- |
| [SpaceShooterGameBaseKernel](https://github.com/BlackBazaar/SpaceShooterGameBaseKernel) | Bare-metal kernel (C), base kernel project |
| [SpaceShooterGameMkeyKernel](https://github.com/BlackBazaar/SpaceShooterGameMkeyKernel) | Bare-metal 32-bit kernel (C + NASM), run in QEMU |
| [SpaceShooterGameOpenGL](https://github.com/BlackBazaar/SpaceShooterGameOpenGL) | C++ with OpenGL (freeglut) |
| [SpaceShooterGameWindows-graphics-mode-WinBGI](https://github.com/BlackBazaar/SpaceShooterGameWindows-graphics-mode-WinBGI) | C++ with WinBGI graphics |
| [SpaceShooterGameWindows-console-mode](https://github.com/BlackBazaar/SpaceShooterGameWindows-console-mode) | C++ Windows console |

---

**Author:** Umut Kuruluk · [Portfolio](https://www.umutkuruluk.com/en/projects) · [LinkedIn](https://www.linkedin.com/in/umut-kuruluk/)
