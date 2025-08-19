#
# Makefile for JBIG2 reference software.
# by Junichi HARA

APP = jbig2
CMP = imgcomp

OBJDIR = ../source

SYSTEM = $(shell uname -s | cut -c 1-5)

APPCMD = $(shell if [ $(SYSTEM) = MINGW ]; then echo $(OBJDIR)/$(APP).exe; else echo $(OBJDIR)/$(APP); fi)
CMPCMD = $(shell if [ $(SYSTEM) = MINGW ]; then echo $(OBJDIR)/$(CMP).exe; else echo $(OBJDIR)/$(CMP); fi)

.SUFFIXES: .bmp .jb2 .ini

.PHONY: all test
all:	test

clean:
	@echo "cleaning in test directory"
	@rm -f AggImage.bmp
	@rm -f AggImage000.bmp
	@rm -f AggImage001.bmp
	@rm -f AggImage002.bmp
	@rm -f AggImage003.bmp
	@rm -f AggImage004.bmp
	@rm -f f01_200_tt10.jb2
	@rm -f f01_200_tt10_tt00.bmp
	@rm -f f01_200_tt9.jb2
	@rm -f f01_200_tt9_tt00.bmp
	@rm -f ImageResiDec000.bmp
	@rm -f ImageResiDec001.bmp
	@rm -f ImageResiDec002.bmp
	@rm -f ImageResiEnc000.bmp
	@rm -f codestreamtest1_tt1_tt00.bmp
	@rm -f codestreamtest1_tt1_tt01.bmp
	@rm -f codestreamtest1_tt1_tt02.bmp
	@rm -f codestreamtest1_tt2.jb2
	@rm -f codestreamtest1_tt2_tt00.bmp
	@rm -f codestreamtest1_tt3.jb2
	@rm -f codestreamtest1_tt3_tt00.bmp
	@rm -f codestreamtest1_tt4.jb2
	@rm -f codestreamtest1_tt4_tt00.bmp
	@rm -f codestreamtest1_tt5.jb2
	@rm -f codestreamtest1_tt5_tt00.bmp
	@rm -f codestreamtest1_tt7.jb2
	@rm -f codestreamtest1_tt7_tt00.bmp
	@rm -f codestreamtest2_tt6.jb2
	@rm -f codestreamtest2_tt6_tt00.bmp
	@rm -f codestreamtest3_tt8.jb2
	@rm -f codestreamtest3_tt8_tt00.bmp

test: $(APPCMD) $(CMPCMD)
	@echo "T1: no parameter file test"
	$(APPCMD) -i codestreamtest1_tt1 -f jb2 -o codestreamtest1_tt1_tt -F bmp
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt1_tt00 -F bmp -m mse
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt1_tt01 -F bmp -m mse
	$(CMPCMD) -t codestreamtest2 -f bmp -T codestreamtest1_tt1_tt02 -F bmp -m mse

	@echo "T2: parameter-2 file test"
	$(APPCMD) -i codestreamtest1 -f bmp -o codestreamtest1_tt2 -F jb2 -ini jbig2_Param2.ini
	$(APPCMD) -i codestreamtest1_tt2 -f jb2 -o codestreamtest1_tt2_tt -F bmp
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt2_tt00 -F bmp -m mse

	@echo "T3: parameter-3 file test"
	$(APPCMD) -i codestreamtest1 -f bmp -o codestreamtest1_tt3 -F jb2 -ini jbig2_Param3.ini
	$(APPCMD) -i codestreamtest1_tt3 -f jb2 -o codestreamtest1_tt3_tt -F bmp
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt3_tt00 -F bmp -m mse

	@echo "T4: parameter of Generic Region Template=1 test"
	$(APPCMD) -i codestreamtest1 -f bmp -o codestreamtest1_tt4 -F jb2 -ini jbig2_Param4.ini
	$(APPCMD) -i codestreamtest1_tt4 -f jb2 -o codestreamtest1_tt4_tt -F bmp
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt4_tt00 -F bmp -m mse

	@echo "T5: parameter of SymbolDictionary Refinement symbol definite test"
	$(APPCMD) -i codestreamtest1 -f bmp -o codestreamtest1_tt5 -F jb2 -ini jbig2_Param5.ini
	$(APPCMD) -i codestreamtest1_tt5 -f jb2 -o codestreamtest1_tt5_tt -F bmp
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt5_tt00 -F bmp -m mse

	@echo "T6: parameter of TextRegionSegment Symbol Refinement set test "
	$(APPCMD) -i codestreamtest2 -f bmp -o codestreamtest2_tt6 -F jb2 -ini jbig2_Param6.ini
	$(APPCMD) -i codestreamtest2_tt6 -f jb2 -o codestreamtest2_tt6_tt -F bmp
	$(CMPCMD) -t codestreamtest2 -f bmp -T codestreamtest2_tt6_tt00 -F bmp -m mse

	@echo "T7: parameter of AMD2 test"
	$(APPCMD) -i codestreamtest1 -f bmp -o codestreamtest1_tt7 -F jb2 -ini jbig2_Param7.ini
	$(APPCMD) -i codestreamtest1_tt7 -f jb2 -o codestreamtest1_tt7_tt -F bmp
	$(CMPCMD) -t codestreamtest1 -f bmp -T codestreamtest1_tt7_tt00 -F bmp -m mse

	@echo "T8: parameter of AMD3 test"
	$(APPCMD) -i codestreamtest3 -f bmp -o codestreamtest3_tt8 -F jb2 -ini jbig2_Param8.ini
	$(APPCMD) -i codestreamtest3_tt8 -f jb2 -o codestreamtest3_tt8_tt -F bmp
	$(CMPCMD) -t codestreamtest3 -f bmp -T codestreamtest3_tt8_tt00 -F bmp -m mse

	@echo "T9: parameter-9 file test"
	$(APPCMD) -i f01_200 -f bmp -o f01_200_tt9 -F jb2 -ini jbig2_Param9.ini
	$(APPCMD) -i f01_200_tt9 -f jb2 -o f01_200_tt9_tt -F bmp
	$(CMPCMD) -t f01_200 -f bmp -T f01_200_tt9_tt00 -F bmp -m mse

	@echo "T10: test with f01_200 image test"
	$(APPCMD) -i f01_200 -f bmp -o f01_200_tt10 -F jb2
	$(APPCMD) -i f01_200_tt10 -f jb2 -o f01_200_tt10_tt -F bmp
	$(CMPCMD) -t f01_200 -f bmp -T f01_200_tt10_tt00 -F bmp -m mse
#
$(APPCMD):
	(cd $(OBJDIR); make $(APP))

$(CMPCMD):
	(cd $(OBJDIR); make $(CMP))
