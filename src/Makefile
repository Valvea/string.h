CC := gcc
AR := ar
ARFLAGS := rcs
RM := rm -f

CFLAGS := -Wall -Wextra -Werror -std=c11 -I.
GCOV_FLAGS := --coverage
DEBUG_FLAGS := -g -O0

SRC := $(wildcard s21_*.c)
OBJ := $(SRC:.c=.o)
LIB := s21_string.a

TEST_DIR ?= tests
TEST_SRC := $(wildcard $(TEST_DIR)/*.c)
TEST_BIN := s21_tests

UNAME_S := $(shell uname)
CHECK_LIBS := -lcheck
ifeq ($(UNAME_S),Linux)
  CHECK_LIBS := -lcheck -lm -lpthread -lsubunit
endif

.PHONY: all clean test test_debug gcov_report

all: $(LIB)

s21_string.a: $(OBJ)
	$(AR) $(ARFLAGS) $@ $^

%.o: %.c s21_string.h
	$(CC) $(CFLAGS) -c $< -o $@

test: $(LIB)
	@if [ -z "$(TEST_SRC)" ]; then \
		echo "No tests found in $(TEST_DIR)."; \
		exit 0; \
	fi
	$(CC) $(CFLAGS) $(TEST_SRC) $(LIB) $(CHECK_LIBS) -o $(TEST_BIN)
	./$(TEST_BIN)

test_debug:
	@if [ -z "$(TEST_SRC)" ]; then \
		echo "No tests found in $(TEST_DIR)."; \
		exit 0; \
	fi
	$(CC) -I. $(DEBUG_FLAGS) $(TEST_SRC) $(SRC) $(CHECK_LIBS) -o $(TEST_BIN)
	@echo "Run with debugger: gdb ./$(TEST_BIN)"

gcov_report: clean
	@if [ -z "$(TEST_SRC)" ]; then \
		echo "No tests found in $(TEST_DIR)."; exit 0; \
	fi
	$(CC) $(CFLAGS) $(GCOV_FLAGS) $(TEST_SRC) $(SRC) $(CHECK_LIBS) -o $(TEST_BIN)
	./$(TEST_BIN)
	@mkdir -p gcov_report
	@if command -v gcovr >/dev/null 2>&1; then \
		gcovr -r . --html --html-details -o gcov_report/index.html; \
	elif command -v lcov >/dev/null 2>&1 && command -v genhtml >/dev/null 2>&1; then \
		lcov -c -d . -o gcov_report/coverage.info; \
		genhtml gcov_report/coverage.info -o gcov_report; \
	else \
		echo "Neither gcovr nor lcov/genhtml found. Install one of them."; \
		exit 1; \
	fi
	
clean:
	$(RM) $(OBJ) $(LIB) $(TEST_BIN)
	$(RM) *.gcno *.gcda *.gcov
	$(RM) -r gcov_report

format:
	clang-format -style=Google -i *.h $(SRC) $(TEST_SRC) 
