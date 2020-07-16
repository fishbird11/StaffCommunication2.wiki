# StaffCommunication API

## Events

### StaffCommunicationChatEvent

This event is called when someone uses one of StaffCommunication's chats. The chats are: Staff, Admin, Broadcast, StaffBroadcast, and AdminBroadcast.<br>
<br>
Variables:<br>
ChatType chatType<br>
Player sender<br>
String message<br>

### StaffCommunicationStaffMessageEvent (extends StaffCommunicationChatEvent)

This event is called when someone uses the /smsg command<br>
<br>
Variables:<br>
All from StaffCommunicationChatEvent<br>
Player receiver<br>

## Simulating Your Own Messages

The method StaffCommunication.simulateChat() is used to simulate your own staff chat messages<br>
<br>
If you are creating a chat message for any chat except staffmessage, you have 3 parameters:<br>
ChatType chatType<br>
Player player<br>
String message<br>
<br>
If you are creating a chat message for staffmessage, there are 4:<br>
ChatType chatType (ChatType.STAFF_MESSAGE)<br>
Player player<br>
Player receiver<br>
String message<br>
<br>
Please note that if you only specify 1 player for the ChatType STAFF_MESSAGE, it will assume that that player is the receiver too.