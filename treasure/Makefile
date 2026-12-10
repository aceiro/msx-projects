NAME ?=treasure

COMPILER = msxbas2rom
SOURCE = src/$(NAME).bas
ROM = roms/$(NAME).rom

.PHONY: all clean

all: $(ROM)

$(ROM): $(SOURCE)
	mkdir -p roms
	$(COMPILER) $(SOURCE)
	mv src/$(NAME).rom $(ROM)

clean:
	rm -f $(ROM)
