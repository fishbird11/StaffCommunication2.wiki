# StaffCommunication API

## Events

### StaffCommunicationChatEvent

This event is called when someone uses one of StaffCommunication's chats. The chats are: Staff, Admin, Broadcast, StaffBroadcast, and AdminBroadcast.

Variables:
ChatType chatType
Player sender
String message

### StaffCommunicationStaffMessageEvent (extends StaffCommunicationChatEvent)

This event is called when someone uses the /smsg command

Variables:
All from StaffCommunicationChatEvent
Player receiver

## Simulating Your Own Messages

The method StaffCommunication.simulateChat() is used to simulate your own staff chat messages

If you are creating a chat message for any chat except staffmessage, you have 3 parameters:
ChatType chatType
Player player
String message

If you are creating a chat message for staffmessage, there are 4:
ChatType chatType (ChatType.STAFF_MESSAGE)
Player player
Player receiver
String message

Please note that if you only specify 1 player for the ChatType STAFF_MESSAGE, it will assume that that player is the receiver too.