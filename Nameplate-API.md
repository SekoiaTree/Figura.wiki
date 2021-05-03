The nameplate API lets you edit the overhead nameplate, as well as the chat name. Since it can be used for cheaty things, it's a permission that is, by default, a trusted+ feature.
### `Nameplate nameplate`
A static variable that accesses the nameplate of the player
 
### `void setPos({x, y, z})`/`{x, y, z} getPos()`
Set/get methods for the position of the overhead nameplate. The nameplate rotates with the body, however.

### `void setEnabled(boolean)`/`boolean getEnabled()`
Set/get methods for the enabling of the nameplate.

### `void setText(string)`/`string getText()`
Set/get methods for the overhead nameplate text. You can format it with string.format() in lua.
**Extra formatting:**
 * %n: what the text is normally (including team prefixes, and score that some servers have)
 * %u: the player's username. This should generally be used to share code more easily
 * %h: convenience formatting that uses the player's health

### `void setColor({r, g, b})`/`{r, g, b} getColor()`
Set/get methods for the color. r, g, and b get clamped between 0 and 255.

### `void setProperties(number)`/`number getProperties()`
Set/get methods for the text properties. The properties are stored in a byte, and each bit represents a specific property (right to left):
 * bit 0: bold
 * bit 1: italic
 * bit 2: underline
 * bit 3: strikethrough
 * bit 4: obfuscated (enchanting text)
 * bit 5: unassigned
 * bit 6: unassigned
 * bit 7: enable/disable text formatting
These properties have to be applied to the whole text due to how Minecraft text works (maybe someday, if there's a lot of demand for fancier formatting)
(If anybody has any ideas of what to do with the remaining two bits for chat properties, please suggest it in the discord)

### `void setChatText(string)`/`string getChatText()`
Same as `setText` and `getText`, but for the chat. %h is unavailable, and %u = %n (couldn't figure it out, sadly, it's relatively difficult to get the name of a player from the UUID)

### `void setChatColor({r, g, b})`/`{r, g, b} getChatColor()`
Same as `setColor` and `getColor`, but for the chat

### `void setChatProperties(number)`/`number getChatProperties()`
Same as `setProperties` and `getProperties`, but for the chat.