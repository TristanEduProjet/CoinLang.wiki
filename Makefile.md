# MakeFile

Le makefile repose en grande partie sur les règles implicites et/ou par défaut de `make`.  
La version utilisé sur ce projet est le portage de GNU32.  
La commande utilisée pour afficher la base de données interne de make est : `make -p`.  
Les variables internes peuvent changer d'une implémentation à l'autre. Si `make` retourne une erreur dû à un nom de variable inexistant, il suffit de recopier les variables ci-dessous dans le makefile.

_Note: les fichiers avec l'extension `.C`, `.cc`, `.cpp`, `.CPP`, `.c++`, `.cp`, ou `.cxx` sont considérés comme des fichiers C++._

C/C++ :
```makefile
# Variables #
# défaut
CC = cc
CPP = $(CC) -E
CXX = g++
COMPILE.c = $(CC) $(CFLAGS) $(CPPFLAGS) $(TARGET_ARCH) -c
COMPILE.cc = $(CXX) $(CXXFLAGS) $(CPPFLAGS) $(TARGET_ARCH) -c
COMPILE.C = $(COMPILE.cc)
COMPILE.cpp = $(COMPILE.cc)
LINK.c = $(CC) $(CFLAGS) $(CPPFLAGS) $(LDFLAGS) $(TARGET_ARCH)
LINK.cc = $(CXX) $(CXXFLAGS) $(CPPFLAGS) $(LDFLAGS) $(TARGET_ARCH)
LINK.C = $(LINK.cc)
LINK.cpp = $(LINK.cc)
LINK.o = $(CC) $(LDFLAGS) $(TARGET_ARCH)
# non définie
#CFLAGS
#CPPFLAGS
#CXXFLAGS

# Régles Implicites #
#  commandes à exécuter (commande interne):
%.o:
%: %.o
	$(LINK.o) $^ $(LOADLIBES) $(LDLIBS) -o $@
%.c:
%: %.c
	$(LINK.c) $^ $(LOADLIBES) $(LDLIBS) -o $@
%.ln: %.c
	$(LINT.c) -C$* $<
%.o: %.c
	$(COMPILE.c) $(OUTPUT_OPTION) $<
%.cc:
%: %.cc
	$(LINK.cc) $^ $(LOADLIBES) $(LDLIBS) -o $@
%.o: %.cc
	$(COMPILE.cc) $(OUTPUT_OPTION) $<
%.cpp:
%: %.cpp
	$(LINK.cpp) $^ $(LOADLIBES) $(LDLIBS) -o $@
%.o: %.cpp
	$(COMPILE.cpp) $(OUTPUT_OPTION) $<
```

Lex :
```makefile
# Variables #
# défaut
LEX = lex
LEX.l = $(LEX) $(LFLAGS) -t
# non définie
#LFLAGS

# Régles Implicites #
#  commandes à exécuter (commande interne):
%.l:
%.ln: %.l
	@$(RM) $*.c
	$(LEX.l) $< > $*.c
	$(LINT.c) -i $*.c -o $@
	$(RM) $*.c
%.c: %.l
	@$(RM) $@ 
	$(LEX.l) $< > $@
```

Yacc :
```makefile
# Variables #
# défaut
YACC = yacc
YACC.y = $(YACC) $(YFLAGS)
# non définie
#YFLAGS

# Régles Implicites #
#  commandes à exécuter (commande interne):
%.y:
%.ln: %.y
	$(YACC.y) $< 
	$(LINT.c) -C$* y.tab.c 
	$(RM) y.tab.c
%.c: %.y
	$(YACC.y) $< 
	mv -f y.tab.c $@
```

Général, autres :
```makefile
# Variables #
# makefile
.DEFAULT_GOAL := minicoin
MAKEFILE_LIST :=  makefile
CURDIR := C:/Users/myuser/git/CoinLang
MAKEFLAGS = p
# défaut
SUFFIXES := .out .a .ln .o .c .cc .C .cpp .p .f .F .r .y .l .s .S .mod .sym .def .h .info .dvi .tex .texinfo .texi .txinfo .w .ch .web .sh .elc .el
.VARIABLES := 
.FEATURES := target-specific order-only second-expansion else-if archives
.LIBPATTERNS = lib%.so lib%.a
RM = rm -f
OUTPUT_OPTION = -o $@
AR = ar
ARFLAGS = rv
LD = ld
LINT = lint
LINT.c = $(LINT) $(LINTFLAGS) $(CPPFLAGS) $(TARGET_ARCH)
GET = get
CHECKOUT,v = +$(if $(wildcard $@),,$(CO) $(COFLAGS) $< $@)
MAKEFILES := 
MAKE = $(MAKE_COMMAND)
MAKE_COMMAND := make
MAKE_VERSION := 3.81
OS = Windows_NT
SHELL := C:/Program Files/Git/bin/sh.exe

# non définie
#*FLAGS
# LDFLAGS
# LINTFLAGS
#LOADLIBES
#LDLIBS
#TARGET_ARCH

# Régles Implicites #
#  commandes à exécuter (commande interne):
%.out:
%.out: %
	@rm -f $@ 
	cp $< $@
%.ln:
%.a:
%.h:
%.sh:
%: %.sh
	cat $< >$@ 
	chmod a+x $@
(%): %
	$(AR) $(ARFLAGS) $@ $<
%:: %,v
	$(CHECKOUT,v)
%:: RCS/%,v
	$(CHECKOUT,v)
%:: RCS/%
	$(CHECKOUT,v)
%:: s.%
	$(GET) $(GFLAGS) $(SCCS_OUTPUT_OPTION) $<
%:: SCCS/s.%
	$(GET) $(GFLAGS) $(SCCS_OUTPUT_OPTION) $<
```

<https://ftp.gnu.org/old-gnu/Manuals/make-3.79.1/html_chapter/make_10.html>

* * *

*Debug / Release*

2 solutions :
* utilisé 2 cibles ayant en dépendance la cible principale
* utilisé une variable en ligne de commande comme : `make DEBUG=1`, avec le code suivant en début de fichier
```makefile
DEBUG ?= 1
ifeq (DEBUG, 1)
    CFLAGS =-g3 -gdwarf2 -DDEBUG
else
    CFLAGS=-DNDEBUG
endif
```

* * *

```make
# Fichiers
# Pas une cible :
.DEFAULT:
.SUFFIXES: .out .a .ln .o .c .cc .c .cpp .p .f .f .r .y .l .s .s .mod .sym .def .h .info .dvi .tex .texinfo .texi
.out:
.o:
	$(LINK.o) $^ $(LOADLIBES) $(LDLIBS) -o $@
.a:
.sh:
	cat $< >$@ 
	chmod a+x $@
makefile:
.ln:
.l:
.l.c:
	@$(RM) $@ 
	$(LEX.l) $< > $@
.l.ln:
	@$(RM) $*.c
	$(LEX.l) $< > $*.c
	$(LINT.c) -i $*.c -o $@
	$(RM) $*.c
.y.ln:
	$(YACC.y) $< 
	$(LINT.c) -C$* y.tab.c 
	$(RM) y.tab.c
.y:
.y.c:
	$(YACC.y) $< 
	mv -f y.tab.c $@
.c.ln:
	$(LINT.c) -C$* $<
.c:
	$(LINK.c) $^ $(LOADLIBES) $(LDLIBS) -o $@
.c.o:
	$(COMPILE.c) $(OUTPUT_OPTION) $<
.cpp:
	$(LINK.cpp) $^ $(LOADLIBES) $(LDLIBS) -o $@
.cpp.o:
	$(COMPILE.cpp) $(OUTPUT_OPTION) $<
.cc:
	$(LINK.cc) $^ $(LOADLIBES) $(LDLIBS) -o $@
.cc.o:
	$(COMPILE.cc) $(OUTPUT_OPTION) $<
```
