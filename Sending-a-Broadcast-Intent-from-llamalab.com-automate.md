Sending a broadcast intent from [Automate](https://llamalab.com/automate)'s [Broadcast send](https://llamalab.com/automate/doc/block/broadcast_send.html) block.

* Package: `io.github.sds100.keymapper`
* Receiver class: `io.github.sds100.keymapper.api.TriggerKeyMapsBroadcastReceiver`
* Action: `"io.github.sds100.keymapper.ACTION_TRIGGER_KEYMAP_BY_UID"`
* Extras: `{"io.github.sds100.keymapper.EXTRA_KEYMAP_UID": "abcd1234-xxxx-xxxx-xxxx-xxxxxxxxxxxx"}`

n.b. the `KEYMAP_UID` is a uuid which is unique to each triggerable action. Use your own unique UID as per [the Key Mapper docs](https://keymapper.app/user-guide/keymaps/#allow-other-apps-to-trigger-this-key-map-230).

<br><br>
<img width="486" height="471" alt="image" src="https://github.com/user-attachments/assets/70fe8b6a-7afa-4d83-b0bc-f124be41381c" />
