# Start-up Sequence
*By Hilaire Fernandes*

Right after launching a Cuis-Smalltalk system, once the image is load
in memory, it executes a sequence of actions, part of its start-up
procedure.

To know what are these actions and in which order they are executed is
of first importance, particularly when developing an application with
its own start-up sequence of actions.


For the other of action, Checkout
SmalltalkDictionary>>snapshot: save andQuit: quit embedded: embeddedFlag clearAllClassState: clearAllStateFlag


Some command line options are executed earlier than other, check out processCommandLineArguments:
