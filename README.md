<p align="center"><sub><b>Русский</b> · <a href="#english">English</a></sub></p>

# CurvesTestTask

[![CI](https://github.com/Shikaree68/CurvesTestTask/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/CurvesTestTask/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Тестовое задание: иерархия кривых в динамической библиотеке, случайная
генерация набора кривых и параллельная обработка.

## Возможности

- `Curve` — базовый интерфейс с `GetPoint3D`, `GetVector3D` и `GetType`.
- `Circle`, `Ellipse`, `Helix3D` — конкретные кривые.
- `CurveLibrary` собирается как DLL с экспортом через `CURVELIBRARY_API`.
- Генерация случайных кривых с `std::execution::par`.
- Выборка окружностей, сортировка по радиусу и суммирование радиусов.
- Вывод координат точки и вектора в заданной точке параметра.

## Сборка и запуск

Требуется Windows: в репозитории лежит готовая `CurveLibrary.dll`.

```bat
mkdir build
cd build
cmake ..
cmake --build .
```

Затем запустите `curves.exe` из каталога сборки. CMake копирует DLL рядом с
исполняемым файлом.

Для Linux библиотеку нужно собрать отдельно: в исходниках используется
`__declspec(dllexport/dllimport)`, поэтому проект ориентирован на MSVC.

## Структура

- `curve_dll/include/` — заголовки `Curve`, `Circle`, `Ellipse`, `Helix3D`.
- `curve_dll/dll_files/` — реализации кривых.
- `curve_dll/lib/` — собранная `CurveLibrary.dll` и `.lib`.
- `example/main.cpp` — демонстрация: генерация, фильтрация, сортировка, суммы.
- `CMakeLists.txt` — сборка примера и копирование DLL.

## English

A test assignment: a curve hierarchy exported from a DLL (`Circle`, `Ellipse`,
`Helix3D`), random curve generation with `std::execution::par`, filtering
circles, sorting by radius and summing radii. Windows only: build with
`mkdir build && cd build && cmake .. && cmake --build .` and run `curves.exe`;
CMake copies the bundled `CurveLibrary.dll` next to the executable.

## Лицензия

Apache License 2.0 — см. [LICENSE](LICENSE).
