# VARIABLES
DEBUG = 1                   # This variable is the switch of the codebase
EXECUTABLE_NAME = mainDebug # The name of the executable 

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
EXECUTABLE_NAME = mainDebug
else
CC_OPTIMIZATION = -O3 # Highest optimization for build
EXECUTABLE_NAME = mainRelease
endif # ($(DEBUG), 1)

C_SOURCES = $(wildcard *.c) # An automatically generated list of files ending with .c
C_OBJECTS = $(patsubst %.c, %.o, $(C_SOURCES)) # An automatically generated list of files ending with .o by pattern substituting .c with .o in the C_SOURCES list

# TARGETS
build: $(C_OBJECTS)
    # Compile individual object files, then link object files into a single executable 
	$(COMPILER_CALL) $(C_OBJECTS) -o $(EXECUTABLE_NAME)

execute: 
	./$(EXECUTABLE_NAME)

clean:
	rm -f *.o
	rm -f $(EXECUTABLE_NAME)

# PATTERNS
# $@: the file name of the target
# $<: the name of the first ependency
# $^: the names of all prerequisites

# This creates a target with the following pattern: 
# %.o is the name of the target
# %.c is the name of the first ependency

# This is applied to every source file in the directory

%.o: %.c
	$(COMPILER_CALL) -c $< -o $@