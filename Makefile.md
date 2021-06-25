## Process multiple files in the current folder

- Process all the input *.py* files in the folder and `compile` as *.zip* output: `make compile_target`

```bash
SRCS := $(wildcard *.py)
OBJS = $(SRCS:.py=.zip)

./%.zip : ./%.py
	compile --py $< --output $@

.PHONY: compile_target
compile_target:: $(OBJS)
```