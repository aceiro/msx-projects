
COMPILER = msxbas2rom
SOURCE = src/colors.bas
ROM = roms/colors.rom

.PHONY: all clean

all: $(ROM)

$(ROM): $(SOURCE)
	mkdir -p roms
	$(COMPILER) $(SOURCE)
	mv src/colors.rom $(ROM)

clean:
	rm -f $(ROM)
