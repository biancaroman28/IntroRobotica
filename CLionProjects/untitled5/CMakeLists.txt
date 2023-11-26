cmake_minimum_required(VERSION 3.26)
project(untitled5)

set(CMAKE_CXX_STANDARD 17)

add_executable(untitled5 Personaj.cpp
        Personaj.h
        Obiect.cpp
        Obiect.h
        Locatie.h
        Locatie.cpp
        Joc.h
        Joc.cpp
        main.cpp
        Entitate.cpp
        Entitate.h
        MyExceptions.h
        poo_project/main.cpp)
