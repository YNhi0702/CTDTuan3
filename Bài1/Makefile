CFLAGS = -c -Wall
CC = gcc
LIBS =  -lm 
BUILD_DIR = build
OBJ_FILES = $(BUILD_DIR)/main.o $(BUILD_DIR)/parser.o $(BUILD_DIR)/scanner.o $(BUILD_DIR)/reader.o $(BUILD_DIR)/charcode.o $(BUILD_DIR)/token.o $(BUILD_DIR)/error.o
TARGET = $(BUILD_DIR)/parser

all: $(BUILD_DIR) $(TARGET)

$(BUILD_DIR):
	mkdir -p $(BUILD_DIR)

$(TARGET): $(OBJ_FILES)
	${CC} $(OBJ_FILES) -o $(TARGET)

$(BUILD_DIR)/main.o: main.c
	${CC} ${CFLAGS} main.c -o $(BUILD_DIR)/main.o

$(BUILD_DIR)/scanner.o: scanner.c
	${CC} ${CFLAGS} scanner.c -o $(BUILD_DIR)/scanner.o

$(BUILD_DIR)/parser.o: parser.c
	${CC} ${CFLAGS} parser.c -o $(BUILD_DIR)/parser.o

$(BUILD_DIR)/reader.o: reader.c
	${CC} ${CFLAGS} reader.c -o $(BUILD_DIR)/reader.o

$(BUILD_DIR)/charcode.o: charcode.c
	${CC} ${CFLAGS} charcode.c -o $(BUILD_DIR)/charcode.o

$(BUILD_DIR)/token.o: token.c
	${CC} ${CFLAGS} token.c -o $(BUILD_DIR)/token.o

$(BUILD_DIR)/error.o: error.c
	${CC} ${CFLAGS} error.c -o $(BUILD_DIR)/error.o

clean:
	rm -rf $(BUILD_DIR)

