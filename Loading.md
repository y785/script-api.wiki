## Getting Started

The first thing you need to do before initializing any scripts is to set the ScriptAPI Messengers. Messengers is what the API uses to deliver messages to the client. This shouldn't be too complicated, but can be time consuming. By default, **all messengers will dump their parameters into the logger, unless set**. 
```
ScriptAPI.INSTANCE.setMessengerSay((SayMessenger<User>) (userObject, speakerType, speakerTemplateId, replaceTemplateId, param, message, previous, next) -> 
    userObject.get().sendPacket(new ScriptSayBuilder(speakerTemplateId).setMessage(message).setParam((byte)param).setPrev(previous).setNext(next))
);
ScriptAPI.INSTANCE.setMessengerAskAccept((AskAcceptMessenger<User>) (userObject, speakerType, speakerTemplateId, param, message) -> {
    userObject.get().sendPacket(new ScriptAskAcceptBuilder(speakerTemplateId).setParam((byte)param).setMessage(message));
});
...
ScriptAPI.INSTANCE.setMessengerPlayPortalSE((PlayPortalSEMessenger<User>)userObject -> {
    userObject.get().sendPacket(new UserEffectLocalBuilder(UserEffect.PlayPortalSE));
});
```
Additionally, unless you are using version 92 of the client, you need to set the MessageType conversion. This will convert all ScriptMessageType values to their correct value. **This is important** for doing cross version scripts. By default, the API treats your version like version 92.
```
// ScriptMessageType.SAY will now be treated as a 1 by the API
// This is used to check return values, etc.
ScriptAPI.INSTANCE.setScriptMessageType(ScriptMessageType.SAY, 1);
```
## Loading

