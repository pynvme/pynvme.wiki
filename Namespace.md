发送一个IO命令，需要Buffer，Qpair，Namespace。我们已经看过前面两个类，现在轮到Namespace了。通过Namepsace类，脚本可以向某个Namespace发出IO命令，当然也可以同时向多个Namespace发送IO命令。这里是一个例子。


namespace, io commands
write, read, write_uncorrectable, read