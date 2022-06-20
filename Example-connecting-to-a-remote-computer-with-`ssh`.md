---
> **"[ssh](https://en.wikipedia.org/wiki/Secure_Shell)" stands for "secure shell", and it is the most common way we connect to remote computers through a command-line interface.** For some work of this internship, we will be using this process to connect from our local computers to remote computers when we are doing some computationally heavy things.
---

We aren't going to put any of our real system information on this page, but this serves as an outline/reminder if needed about the structure of the command to connect through `ssh`.

The command generally looks like this, with one positional argument:

```bash
ssh username@computer.address
```

Where "username" is replaced with our username on the system, and "computer.address" is how we point to the remote computer on the internet that we want to connect to. This address can be just an IP address, or it more commonly will be a text address like we're more used to seeing and can more easily remember.


A more realistic example, but not one that will work for anyone, would be like this:

```bash
ssh mike@microbialomics.org
```

If it is the first time connecting to this remote computer, it might tell us something like "the authenticity of the host can't be established", and ask if we want to continue connecting. It is okay to type `yes` and press `return` to this.

It will then ask us for our password. Keep in mind that while typing here, we won't be able to see what we're typing and it won't move the cursor. If you have a complicated password, it can sometimes be easier to type it somewhere you can see it, and then copy and paste it into the terminal. 

After entering our password, we should be connected to the remote computer, and now our local terminal window will be showing a prompt that is active in our remote computer 👍 
