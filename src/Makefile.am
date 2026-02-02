bin_PROGRAMS = rftg
noinst_PROGRAMS = learner dumpnet
if BUILD_SERVER
bin_PROGRAMS += rftgserver ai_client
endif
dist_bin_SCRIPTS = do_train

rftg_SOURCES = engine.cpp init.cpp ai.cpp loadsave.cpp gui.cpp net.cpp net.h rftg.h \
               client.cpp client.h comm.cpp comm.h
learner_SOURCES = engine.cpp init.cpp ai.cpp learner.cpp net.cpp net.h rftg.h
dumpnet_SOURCES = net.cpp dumpnet.cpp net.h
rftgserver_SOURCES = server.cpp engine.cpp init.cpp ai.cpp loadsave.cpp net.cpp net.h rftg.h \
                     comm.cpp comm.h
ai_client_SOURCES = ai_client.cpp engine.cpp init.cpp ai.cpp net.cpp net.h rftg.h comm.cpp \
                    comm.h

dist_pkgdata_DATA = cards.txt campaign.txt images.data

AM_CXXFLAGS = -Wall

rftg_CXXFLAGS = -Wall @GTK_CFLAGS@ @GTK_MAC_CFLAGS@ -DRFTGDIR=\"$(pkgdatadir)\"
rftg_LDADD = @GTK_LIBS@ @GTK_MAC_LIBS@

rftgserver_CXXFLAGS = -Wall -DRFTGDIR=\"$(pkgdatadir)\" -DBINDIR=\"$(bindir)\"
rftgserver_LDADD = -lmysqlclient -lpthread

ai_client_CXXFLAGS = -Wall -DRFTGDIR=\"$(pkgdatadir)\"

learner_CXXFLAGS = -Wall -DRFTGDIR=\"$(pkgdatadir)\"

SUBDIRS = network

ACLOCAL_AMFLAGS = -I m4

EXTRA_DIST = config.rpath m4/ChangeLog osx
