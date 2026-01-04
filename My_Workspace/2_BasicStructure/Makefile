# TARGETS

build: my_lib.o main.o
    # Compile individual object files, then link object files into a single executable 
	clang main.o my_lib.o -o main

main.o:
	clang -c main.c -o main.o

my_lib.o:
	clang -c my_lib.c -o my_lib.o


execute: 
	./main

clean:
	rm -f *.o
	rm -f main