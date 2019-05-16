# Buffers
A _**buffer**_ is an _**area in memory**_ (RAM). Its size is fixed and usually automatically allocated by V8, however, it is possible to create your own buffer by using the built-in Buffer class.

A simple way to visualize what a buffer is, is to represent it as **_an array of binary data_**
`[00,00,00,00,00] // a empty buffer with an allocated size of 5`

## Create a buffer
### Create an empty buffer
`const aSimpleBuffer = Buffer.alloc(5);`
### Create a buffer form a String
`const bufferFromString = Buffer.from('hello world');`


# Streams
