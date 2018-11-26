package java.org.tarantool;

#### Utility interfaces and classes, enums, exceptions

* Base64
* ByteBufferInputStream
* Code
* CommunicationException
* FutureImpl
* Key
* MsgPackLite
* CountInputStreamImpl
* CountInputStream
* TarantoolException

#### Auxiliary TarantoolClient classes

* TarantoolClientConfig
* TarantoolClientStats

#### SocketChannelProvider

Interface with one method `get`, which returns connected SocketChannel.

#### TarantoolClientOps<Space,Tuple,Operation,Result>

Interface with methods select, insert, delete, update, upsert, call and eval.
Also has ping and close methods.

#### AbstractTarantoolOps<Space,Tuple,Operation,Result>

Abstract class, which implements TarantoolClientOps.

It declares abstract method exec and implements all method of the interface as
exec(Code.<SOME_CODE>, ...). It also adds setCallCode method to choose between
old call and call_1_7 protocol. The old one is default.

#### TarantoolBase<Result>

Extends AbstractTarantoolOps<Space = Integer, Tuple = List<?>, Operation =
Object, Result = Result>.

Read Tarantool's greeting and authentificate in a constructor when username,
password and Socket instance is provided. Provide auxiliary functions:
createPacket, createAuthPacket, closeChannel, validateArgs.

#### TarantoolClient

Interface with three methods syncOps, asyncOps, fireAndForgetOps returns
TarantoolClientOps instances with differently specified Result generic
parameter. Also has close and isAlive / waitAlive.

#### TarantoolClientImpl

Extends TarantoolBase<Result = Future<List<?>>>, implements TarantoolClient.

This class support connecting to Tarantool (read greeting and authentificate),
provides implementations for exec and close methods for syncOps, asyncOps and
fireAndForgetOps, implements TarantoolClientConfig support, implements
TarantoolClientStats updating. An user-provided SocketChannelProvider is
responsible for reconnection strategy.

Connecting code from this class does not use connecting code from TarantoolBase
costructor (because uses SocketChannel, not Socket), but uses
TarantoolBase.createAuthPacket().

#### TarantoolConnection

Extends TarantoolBase with exec and close and provide synchronous operations.
It uses connection code from TarantoolBase constructor.
