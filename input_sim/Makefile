TARGET = uinput
SRC = ./emit.c
CC = arm-linux-gnueabihf-gcc
CFLAGS = -Wall
INCLUDES = -I../include/linux -I../include/uapi/linux
CFLAGS += $(INCLUDES)

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) -o $(TARGET) $(SRC)

clean:
	rm -f $(TARGET)
