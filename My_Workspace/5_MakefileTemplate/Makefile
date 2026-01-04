# COMPILER FLAGS
DEBUG              ?= 1 # 0 = Debug; 1 = Release
ENABLE_WARNINGS    ?= 1
WARNINGS_AS_ERRORS ?= 0

# ////////////////////////////////////////////////////////////////////////////////////////
# VARIABLES

# Standard Variables
# CC: Program for compiling C programs; default cc
# CXX: Program for compiling C++ programs; default g++
# CFLAGS: Extra flags to give to the C compiler
# CXXFLAGS: Extra flags to give to the C++ compiler
# CPPFLAGS: Extra flags to give to the C preprocessor
# LDFLAGS: Extra flags to give to the linker 

INCLUDE_DIR = include
SOURCE_DIR  = src
BUILD_DIR   = build

CC              = clang
CC_STANDARD     = c11

ifeq ($(ENABLE_WARNING), 1)
	CC_WARNINGS = -Wall -Wextra -Wpedantic
else
	CC_WARNINGS  = 
endif # (($ENABLE_WARNINGS) == 1)

ifeq ($(WARNINGS_AS_ERRORS), 1)
	CC_WARNINGS += -Werror
endif # (($WARNINGS_AS_ERRORS) == 1)

ifeq ($(DEBUG), 1)
CC_OPTIMIZATION = -O0 # No optimization for debug
EXECUTABLE_NAME = mainDebug
else
CC_OPTIMIZATION = -O3 # Highest optimization for build
EXECUTABLE_NAME = mainRelease
endif # ($(DEBUG) == 1)

CFLAGS   = $(CC_OPTIMIZATION) $(CC_WARNINGS) -std=$(CC_STANDARD)
CPPFLAGS = -I $(INCLUDE_DIR) # Fetching the header files is a task of the preprocessor

C_SOURCES = $(wildcard $(SOURCE_DIR)/*.c) # An automatically generated list of files ending with .c
C_OBJECTS = $(patsubst $(SOURCE_DIR)/%.c, $(BUILD_DIR)/%.o, $(C_SOURCES)) # An automatically generated list of files ending with .o by pattern substituting .c with .o in the C_SOURCES list

COMPILER_CALL = $(CC) $(CFLAGS) $(CPPFLAGS)

# ////////////////////////////////////////////////////////////////////////////////////////
# TARGETS
all: create build

create: 
# Chain commands in the same terminal instance using && 
	@mkdir -p $(BUILD_DIR) 
	cd build && mkdir -p test 

build: create $(C_OBJECTS)
    # Compile individual object files, then link object files into a single executable 
	$(COMPILER_CALL) $(C_OBJECTS) -o $(BUILD_DIR)/$(EXECUTABLE_NAME)

execute: 
	@./$(BUILD_DIR)/$(EXECUTABLE_NAME)

clean:
	@ rm -rf build

# ////////////////////////////////////////////////////////////////////////////////////////
# PATTERNS
# $@: the file name of the target
# $<: the name of the first ependency
# $^: the names of all prerequisites

# This creates a target with the following pattern: 
# %.o is the name of the target
# %.c is the name of the first ependency

# This is applied to every source file in the directory

$(BUILD_DIR)/%.o: $(SOURCE_DIR)/%.c
	$(COMPILER_CALL) -c $< -o $@

# ////////////////////////////////////////////////////////////////////////////////////////
# PHONY
.PHONY: all create build execute clean