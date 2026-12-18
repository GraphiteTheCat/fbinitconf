# fbinitconf

---

fbinitconf is a simple CLI utility for the Fluxbox window manager (so far only available as a Debian package), made to be easily usable for common users who want to dip their toes into configurations- or to be used as an embedded script to alter the file itself without the usage of sed and such.



It was a product of a particularly stupid idea that began at 3AM, and haunted me until 9AM. Does it work? I hope!

---

## Usage

This utility can be used in two different modes:

**A: One-time** - Type a command, enter it, and it automatically performs the alterations.

**B: Built-in environment** - Entered commands save themselves into a query, which needs to be applied using the "write" command. Entered by launching without any options.

---

## Commands

| command           | action                                                      |
| ----------------- | ----------------------------------------------------------- |
| print             | Prints all of the options currently in the init file        |
| search <keywords> | Prints all the options that match the keywords              |
| add <key value>   | Adds **key** with the **value** option to the init          |
| remove <items>    | Removes every option within the init matching the **items** |
| set <key value>   | Changes the **key** option in the file to **value**.        |
| show (ENV)        | Shows all of the unwritten changes.                         |
| write (ENV)       | Writes all of the unwritten changes                         |

---

## TODO

- Make the ENV easier to use

- Add a "help" command

- Create Fedora, Arch, etc. versions (probably)


