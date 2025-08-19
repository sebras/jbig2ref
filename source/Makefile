#
# Makefile for JBIG2 reference software.
# by Junichi HARA


INCLUDES = -I./ -I../include 

C_OPT = -DNDEBUG -Wall -Wno-uninitialized -Wno-deprecated $(KDU_GLIBS)

CFLAGS = $(INCLUDES) $(C_OPT) $(DEFINES)
LIBS = -lm -lpthread # You may comment out "-lpthreads" if coresys were non thread.

.SUFFIXES: .o .c .cpp

.cpp.o:
	$(CXX) -DNDEBUG -O2 $(CFLAGS) -o $@ -c $<
.c.o:
	$(CC) -O2 -DNDEBUG -std=c99 $(CFLAGS) -o $@ -c $<
.cpp.g:
	$(CXX) -g $(CFLAGS) -o $@ -c $<
.c.g:
	$(CC) -g -std=c99 $(CFLAGS) -o $@ -c $<

APP = jbig2
JZ1 = jb2z1
CMP = imgcomp

JB2SRC = codsub.cpp decsub.cpp jbig2common.cpp jb2debug.cpp jb2mqlapper.cpp jb2t4t6lapper.cpp jbig2dec.cpp jbig2enc.cpp mqcodec.cpp t45codec.cpp
#IMGSRC = imageutil.cpp getfilesize.cpp //comment out by Shigetaka Ogawa
IMGSRC = imageutil.cpp
APPSRC = jbig2main.cpp
JZ1SRC = jbig2z1main.cpp
CMPSRC = imgcomp.cpp

O_JB2 = $(JB2SRC:.cpp=.o)
O_IMG = $(IMGSRC:.cpp=.o)
O_APP = $(APPSRC:.cpp=.o)
O_JZ1 = $(JZ1SRC:.cpp=.o)
O_CMP = $(CMPSRC:.cpp=.o)

.PHONY: all clean test $(APP) $(JZ1) $(CMP)
all:	$(APP) $(JZ1) $(CMP)

clean:
	@echo "cleaning in the source directory"
	@rm -f $(APP) $(JZ1) $(CMP) $(APP).exe $(JZ1).exe $(CMP).exe *.tmp *.o

test:
	@(cd ../test; make test)

# The following ".o" object rules are comment-outted, because of the source codes make too many g++ warrnings.
#

#$(APP):	$(O_APP) $(O_JB2) $(O_IMG)
$(APP):	$(APPSRC) $(JB2SRC) $(IMGSRC)
	$(CXX) $(LIBS) -o $@ $^

#$(JZ1):	$(O_JZ1) $(O_JB2) $(O_IMG)
$(JZ1):	$(JZ1SRC) $(JB2SRC) $(IMGSRC)
	$(CXX) $(LIBS) -o $@ $^

#$(CMP):	$(O_CMP) $(O_IMG)
$(CMP):	$(CMPSRC) $(IMGSRC)
	$(CXX) $(LIBS) -o $@ $^
#
# DO NOT DELETE

codsub.o:         asmasm.h t4t6codec.h imageutil.h
decsub.o:         asmasm.h t4t6codec.h imageutil.h
imageutil.o:      imageutil.h asmasm.h getfilesize.h
jbig2common.o:    imageutil.h asmasm.h jb2common.h t4t6codec.h jb2mqlapper.h mqcodec.h jb2t4t6lapper.h jb2debug.h
jbig2main.o:      jb2common.h imageutil.h asmasm.h jb2debug.h getfilesize.h
jb2debug.o:       jb2common.h imageutil.h asmasm.h jb2debug.h
jb2mqlapper.o:    asmasm.h jb2common.h jb2mqlapper.h mqcodec.h jb2debug.h jb2t4t6lapper.h
jb2t4t6lapper.o:  imageutil.h asmasm.h jb2t4t6lapper.h
jbig2dec.o:       imageutil.h asmasm.h jb2common.h t4t6codec.h jb2mqlapper.h mqcodec.h jb2t4t6lapper.h t45codec.h jb2debug.h
jbig2enc.o:       imageutil.h asmasm.h jb2common.h t4t6codec.h jb2mqlapper.h mqcodec.h jb2t4t6lapper.h t45codec.h jb2debug.h
jbig2z1main.o:    imageutil.h asmasm.h jb2common.h jb2t4t6lapper.h jb2mqlapper.h mqcodec.h
mqcodec.o:        imageutil.h asmasm.h mqcodec.h jb2debug.h
t45codec.o:       imageutil.h asmasm.h jb2debug.h t45codec.h
#getfilesize.o:    getfilesize.h //comment out by Shigetaka Ogawa
imgcomp.o:        asmasm.h imgcomp.h imageutil.h
