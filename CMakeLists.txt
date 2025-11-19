cmake_minimum_required(VERSION 3.10)

# Назва проекту
project(CalculatorProject)

# Створюємо статичну бібліотеку (Static Library) з calculator.cpp
add_library(calc_lib STATIC calculator.cpp calculator.h)

# Створюємо виконуваний файл
add_executable(calculator_app main.cpp)

# Лінкуємо бібліотеку до виконуваного файлу
target_link_libraries(calculator_app PUBLIC calc_lib)