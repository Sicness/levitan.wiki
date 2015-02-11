After the latest update of Skype till 4.3 version, some problems with group chats appeared. Now you can create the chat for Levitan Bot using the following instructions:

1. Type the command `/createmoderatedchat` into any Skype chat. It creates new empty P2P group chat.
2. Invite people and the bot.
2. Configure Levitan.
3. Run it:
   * For OS X, you need to execute `sh run-osx-i386.sh` (this will force switch Python to 32 bit mode)
   * For Linux, `python main.py`

If configuration is correct, you are going to see Levitan's message starting with 'Levitan up and running…'

The issue is connected to the library that Levitan was based on. We are looking forward for solving this problem. You can see progress here: https://github.com/awahlig/skype4py/issues/34