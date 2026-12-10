
COMPILER = msxbas2rom
SOURCE = src/treasure.bas
ROM = roms/treasure.rom

.PHONY: all clean

all: $(ROM)

$(ROM): $(SOURCE)
	mkdir -p roms
	$(COMPILER) $(SOURCE)
	mv src/treasure.rom $(ROM)

clean:
	rm -f $(ROM)
