# VARIABLES
DEBUG = 1              # This variable is the switch of the codebase
EXECUTABLE_NAME = main # The name of the executable 

# CC: Program for compiling C programs; default cc
# CXX: Program for compiling C++ programs; default g++
# CFLAGS: Extra flags to give to the C compiler
# CXXFLAGS: Extra flags to give to the C++ compiler
# CPPFLAGS: Extra flags to give to the C preprocessor
# LDFLAGS: Extra flags to give to the linker 

CC              = clang
CC_OPTIMIZATION = -O0
CC_WARNINGS     = -Wall -Wextra -Wpedantic
CC_STANDARD     = c11

CFLAGS = $(CC_OPTIMIZATION) $(CC_WARNINGS) -std=$(CC_STANDARD)

COMPILER_CALL = $(CC) $(CFLAGS)

ifeq ($(DEBUG), 1)
CC_OPTIMIZATION = -O0 # No optimization for debug
else
CC_OPTIMIZATION = -O3 # Highest optimization for build
endif # ($(DEBUG), 1)

# TARGETS
build: my_lib.o main.o
    # Compile individual object files, then link object files into a single executable 
	$(COMPILER_CALL) main.o my_lib.o -o $(EXECUTABLE_NAME)

main.o:
	$(COMPILER_CALL) -c main.c -o main.o

my_lib.o:
	$(COMPILER_CALL) -c my_lib.c -o my_lib.o

execute: 
	./$(EXECUTABLE_NAME)

clean:
	rm -f *.o
	rm -f $(EXECUTABLE_NAME)