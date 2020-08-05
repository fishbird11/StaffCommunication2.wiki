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

# For all else, please refer to the "com.fishbirddd.staffcommunication.api" package