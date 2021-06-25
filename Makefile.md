## Process multiple files in the current folder

- Process all the input *.py* files in the folder and execute `command ` to produce *.zip* output files: `make run_target`

```bash
SRCS := $(wildcard *.py)
OBJS = $(SRCS:.py=.zip)

./%.zip : ./%.py
	command --input $< --output $@

.PHONY: run_target
run_target:: $(OBJS)
```