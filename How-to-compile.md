# How to compile?
DZMLang is primarily written under GNU/Linux (Ubuntu Xenial 16.04), so other platforms aren't guaranteed to work.

## On Linux and Mac OS X
 * Make sure you have the latest stable version of G++/clang++ compiler and cmake installed.
 * Make sure you have the latest version of **libreadline6** and **libreadline6-dev** installed (if applicable).
 * `mkdir build` and `cd build` into it.
 * `cmake ../` inside of the directory
 * `make` the project.

## On Windows
 * `mkdir build` and `cd build` into it.
 * `cmake -G "Visual Studio 14 2015 Win64" ../` inside of the directory
 * Open your newly generated VS solution and compile it.
 * Don't forget to copy **std** folder into your target runtime directory!

## On Android host (c4droid g++ bionic)
 * Open app.cpp and compile.