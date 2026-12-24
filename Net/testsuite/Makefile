#
# Makefile
#
# Makefile for Poco Net testsuite
#

include $(POCO_BASE)/build/rules/global

objects = \
	DNSTest HTTPServerTestSuite SocketStreamTest \
	DatagramSocketTest SocketTest \
	Driver HTTPTestServer SocketsTestSuite \
	EchoServer HTTPTestSuite NameValueCollectionTest TCPServerTest \
	HTTPClientSessionTest IPAddressTest NetCoreTestSuite TCPServerTestSuite \
	HTTPRequestTest MessageHeaderTest NetTestSuite UDPEchoServer \
	HTTPResponseTest MessagesTestSuite NetworkInterfaceTest \
	HTTPServerTest SocketAddressTest \
	HTTPCookieTest HTTPCredentialsTest MediaTypeTest \
	HTTPClientTestSuite \
	SocketReactorTest ReactorTestSuite \
	WebSocketTest WebSocketTestSuite \
	PollSetTest

target         = testrunner
target_version = 1
target_libs    = PocoNet PocoFoundation PocoCppUnit

include $(POCO_BASE)/build/rules/exec

ifdef POCO_UNBUNDLED
        SYSLIBS += -lz
endif
