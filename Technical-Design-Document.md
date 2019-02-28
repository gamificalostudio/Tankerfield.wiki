# Index

* [Introduction](#Introduction)
* [Unified Modeling Language](#Unified-Modeling-Language)
* [Code style](#Code-style)
* [UML](#Unified-Modeling-Language)
* [Target hardware](#Target-hardware)
* [Performance budget](#Performance-budget)
* [Branching policy](#Branching-policy)
* [Version list](#Version-list)
* [External libraries](#External-libraries)
* [Build delivery method](#Build-delivery-method)

## Introduction
Welcome to the Tech Design Document of Tankerfield. The language we use for this project is C++.

## Unified Modeling Language

In this UML you can see the main structure will have the code. 
However, this may evolve during the development process. 

## Code style

## Target hardware
Our main platform will be computers. 
Our goal is that almost all kind of computers could run our game to reach more potential gamers. 
But as the game will be presented in UPC CITM Computers, we will give priority to this hardware.

|Parts          |UPC CITM Computers                   |Minimum requirements|
|---------------|-------------------------------------|--------------------|
|CPU            |Intel Core i7-27200QM @2.2GHZ (8CPUs)||
|GPU            |nVidia 4200M                         ||
|Free RAM       |100MB                                ||
|Free disk space|200MB                                ||
|SO             |Windows 10                           ||

## Performance budget
Our game will run at 60 fps.
## Branching policy

## Version list

## External libraries
We will use the Standard Template Library ([STL](https://es.wikipedia.org/wiki/STL)) and Simple DirectMedia Layer ([SDL](https://www.libsdl.org/)). Also we will use [Brofiler](http://www.brofiler.com/#services) to mesure how much time takes every process.
## Build delivery method

