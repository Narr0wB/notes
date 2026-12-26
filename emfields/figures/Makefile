# Ricompila solo le figure modificate: eseguire `make` in questa cartella
FIGS := $(filter-out preamble.pdf, $(patsubst %.tex, %.pdf, $(wildcard *.tex)))

all: $(FIGS)

%.pdf: %.tex preamble.tex
	pdflatex -interaction=nonstopmode -halt-on-error $< > /dev/null
	@rm -f $*.aux $*.log

.PHONY: all
