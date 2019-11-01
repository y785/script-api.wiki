## SpeakingScript::say
##### Say do:
While this will work correctly, see the advanced below for a better example of sending multiple say messages in a single line.
```
protected void work() {
    // Lorem is sent, and when there is a continuation
    // reply from the client Ipsum is sent.
    say("Lorem").andThen(
        () -> say("ipsum"));
}
```
##### Say dont:
```
protected void work() {
    say("Lorem"); // sends the say packet
    say("ipsum"); // sends another say packet, before a response.
}
```
##### Say better:
```
protected void work() {
    // Sends the say message with back/next properly set, where
    // "Lorem" is the first say message and "sit amet" is the last.
    say("Lorem", "ipsum", "dolor", "sit amet").andThen(() -> { 
        // All nested blocks are executed after the last message.
        // Think of them as runnables to be executed only if the
        // script reaches this point of execution.
    });
}
```
##### Using script string builder
```
protected void work() {
        var sb = new ScriptStringBuilder();
        var id = getSpeakerTemplateId();

        sb.append("Hello, my script is missing ^-^.\r\n");
        sb.append("Script: ").red().append(expected).black().append("\r\n");
        sb.append("Field: ").purple().append(getFieldObject().map(FieldObject::getId).orElse(0)).black().append("\r\n");
        sb.append("Npc: ").blue().append(id).black().append("\r\n");
        sb.append("If you know how this NPC works, feel free to contact staff. The goal is to have all NPCs GMS-like. I'm working as fast as I can, but there are hundreds of scripts to write. Sorry for the inconvenience. ^-^");
        say(sb.toString());
}
```
### SpeakingScript::sayf
``SpeakingScript::sayf`` is the same as calling ``SpeakingScript::say(MoeMatter.format(first, objects))``
```
protected void work() {
    // is the same as say("Lorem ipsum dolor sit amet");
    sayf("Lorem {} {} {} {}", "ipsum", "dolor", "sit amet");
}
```
## SpeakingScript::askMenu
Coming soon...
## SpeakingScript::askYesNo / SpeakingScript::askAccept
Coming soon...
## SpeakingScript::askAvatar
Coming soon...