# FIXME: parallel build doesn't work due to doc.inl

CC=gcc
DEP=zmac.o mio.o doc.o zi80dis.o

HOSTCC ?= $(CC)

# Some systems like CentOS may require this
YACC=bison -y
# Is there a YACCFLAGS?

INSTALL_PREFIX = /usr/local

.PHONY: all clean install

all: zmac zmac.1.gz

install: zmac zmac.1
	install -m 755 zmac $(INSTALL_PREFIX)/bin/zmac
	install -m 644 zmac.1 $(INSTALL_PREFIX)/man/man1/zmac.1

zmac: doc.inl $(DEP)
	$(CC) -Wall $(CFLAGS) -o zmac $(DEP)

doc: doc.c
	$(HOSTCC) -Wall -DMK_DOC -o doc doc.c
	
doc.inl: doc doc.txt
	./doc >/dev/null

zmac.1: doc
	./doc -man >zmac.1

zmac.1.gz: zmac.1
	gzip -v < zmac.1 > zmac.1.gz

zmac.1.pdf: zmac.1
	groff -t -mandoc -Tpdf zmac.1 > zmac.1.pdf

clean:
	rm -f doc zmac zmac.c doc.inl zmac.1 zmac.1.gz zmac.1.pdf $(DEP)
