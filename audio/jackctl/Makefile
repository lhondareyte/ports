# Created by: Luc Hondareyte

PORTNAME=	jackctl
PORTVERSION=	1.2
CATEGORIES=	audio

MAINTAINER=	lhondareyte@isp.net.invalid
COMMENT=	CLI for jackd
WWW= 		http://github.com/lhondareyte/jackctl

LICENSE=	GPLv2

LIB_DEPENDS+=	libjack.so:audio/jack

USE_GITHUB=	yes
GH_ACCOUNT=	lhondareyte
GH_PROJECT=	$(PORTNAME)
GH_TAGNAME=	v$(PORTVERSION)

PLIST_FILES=    bin/jackctl \
		share/man/man1/jackctl.1.gz

.include <bsd.port.mk>
