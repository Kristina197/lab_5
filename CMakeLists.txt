cmake_minimum_required(VERSION 3.10)
project(PredatorPreySimulation)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Include directories
include_directories(include)

# Source files
set(SOURCES
    src/animal.cpp
    src/predator.cpp
    src/prey.cpp
    src/simulation.cpp
    src/main.cpp
)

# Create executable
add_executable(predator_prey ${SOURCES})

# Set properties
set_target_properties(predator_prey PROPERTIES
    OUTPUT_NAME "predator_prey_simulation"
    CXX_STANDARD 17
)