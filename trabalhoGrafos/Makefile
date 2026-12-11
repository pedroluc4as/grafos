.RECIPEPREFIX = >
CC = gcc
CFLAGS = -ggdb -Werror -pg -Wextra -std=gnu11 -Wno-unused-result -mglibc -Wuninitialized -march=x86-64 -Wpedantic -Wall
target = pedro_sperandio_circuito_caminho

all: $(target)

$(target): $(target).c
> $(CC) $(CFLAGS) -o $(target) $(target).c

clean:
> rm -f $(target) gmon.out
> rm -f pedro_sperandio_t1_b1_circuito_caminho.saida

.PHONY: all clean
