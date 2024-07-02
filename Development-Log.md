LOG OF IDEAS AND DEVELOPMENT
===

Realizing we're making lots of design decisions without writing them down!

2024-07-01 Reactivated!
---
It's been a few months since we touched Zscript. @More-Wrong is no longer participating full time, and there have been house moves and other priorities. A big reason why things stopped was because the module system was overwhelming, and wasn't really working - we have a couple of branches with a huge amount of work that can't easilybe merged, and we need to get it back to life. I want to break it down into smaller bites.

2023-11-29 Modules and includes
---
Much debate has occurred over the way we'll organize the huge range of ARM's (and ESP32's etc.) which we're planning to support.
The issue is that large numbers of them share a lot of peripherals, and we don't want to have to make thousands of different versions of the same I2C implementation.
To resolve this, we've decided on having the ZLL low-level system, which is our own HAL, alongside any other HALs. To avoid common issues in HALs, we're using the following principles:
1. There should be no attempt to `#include` the right peripheral code based on the device.
1. Peripheral code will not `#include` from other peripherals
1. Code using a peripheral will not `#include` anything related to the peripheral
1. If code has a dependency on a particular peripheral, it will `#error` if it doesn't have access.
1. `#define` switches will be minimized - instead, different configuration include files will be given (so multiple versions of I2cModule.hpp)
1. Files will not use `#include` unless they only contain `#include` statements (or will almost never do so)
1. When navigating the directory structure, the first `.hpp` files reached will be those which can included by user code, and will `#include` all other files in an appropriate order.
1. No other `.hpp` files will be intended for user code to include without replacing the configuration `.hpp`.
1. All `#include` statements will use global resolution (so `<>` instead of `""`), so the file with the `#include` will be position independent
1. The user is encouraged to take copies of the configuration `.hpp` files, and edit them for their own use. This gives far greater flexibility.
1. All peripheral usage will be specified by the user `#include` statements, as will all module code.
1. The user should have a single file (e.g. `ZscriptFullInclude.hpp`) which resolves all the includes from the peripherals and modules. A template for this may be auto-generated based on device description.
1. If there is automatic device-based resolution of this kind of thing, it should all happen in one file. 

This should make weird configurations far easier, and encourage user customization.
It should also make the include tree easier to navigate, allow for easier support of new devices, and produce readable code, even with compile time configuration.
It should also prevent weird #include issues, as the include statements are so restricted.




2023-10-7 Nodes and devices
---
The decision has been made that Zscript libraries will always function with a root node, through which all communication flows. This node may be a local node, allowing multiple external connections to be made.
It has also been decided that the tree of Zscript receivers will be a tree of nodes, where each node can have a device. The node represents the connectivity, where the device represents the capabilities. The connectors and modules live with the device, but the connections are active on the node.

2023-09-14 Notifications
---
Previously notifications have been slightly secondary, and have played a role as more of an "alert" than of actual data transfer, however, to facilitate smooth use of protocols like UARTs, UDP and TCP, where data can be received without prompt, we are considering allowing notifications with more flexible content, and allowing modules to support multiple levels of notifications.

2023-09-10 Command "modes"
---
Talked about module divisions across related areas. We're implementing command channels over TCP and UDP, and if each channel is associated with a module, then we'll need 2 modules. In particular, the generic _channelInfo_ / _channelSetup_ commands want to know some specifics, so even if all you're doing is using the channel, you'd have the module too. It raises the question "where would the _setMacAddress_ command live?" - both? a separate "IP/Ether" module?

Anyway, we decided on the following principles about modules and commands:
- Commands should NOT be multi-modal with respect to fields. We should avoid "if you supply A1, then you can supply B and C, but A2 means you have to supply E and F and not B, but then C is optional, and ...". This way lies madness. The command space has 60K command capacity. Just use it. Commands are cheap.
- Same with Modules - modules are cheap too, and you can choose to deploy only the commands you want.
- The _Base_ module-bank (commands from `Z00`-`Zff`) beyond the Zscript core is _basic stuff you'd find on an Arduino or PIC_. The more complex areas, such as IP networking and USB should have their own module bank. 

2023-08-20 3rd party module implementation
---
Talked about 'ranking' module implementations for quality.
- Diamond: Official Zscript implementation. Is tested as part of the release process.
- Platinum: Working out of the box and verified in hardware.
- Gold: Working out of the box, verified against compiler (and has related versions verified in hardware).
- Silver: Works to spec, but only with some config provided.
- Bronze: Provides functionality, but doesn't fully conform to spec.
- Tin: May work in some cases, but has major weaknesses in functionality, in violation of the spec.
- Paper: Doesn't actually work, but is promising.

2023-08-16 General terms and rules
---
A few other interesting discussions/decisions:
- The word 'port' is not a good fit for all communication protocols. Instead we'll switch to "interface" as a descriptor for physically different subsystems of the same protocol.
- We will not have boolean or tri-state values. Instead they will be two state enums, and two state optional enums. This allows for better descriptions and gives only one true/false type (flags)
- Channel info will have: Module (number, M), Notifications (opt-enum, N), Activated (flag, A), and Interface (number, I), and others as required. No string descriptors.
- Channel setup will have: Notifications (opt-enum, N), and other setting as required
- String descriptors should be avoided. Instead the machine-readable state should be unambiguous, and the client side should generate the strings (through lookup or dynamic generation). This saves memory, makes coms easier, etc.

2023-08-16 Unification of modules
---
Discussed whether UARTs, USB and TCP should be unified at all. Conclusion: NO.
The philosophy of Zscript should be: Any time two things are distinct, they should live in different modules, even if they act very similarly.
This should also be seen in the Pins system, where no attempt will be made to unify analog and digital read/write.
Instead they are considered different commands within the same module (which is valid), but unless the capabilities are as related as different ways of reading the same pin, they should be in different modules.
Zscript supports LOTS of modules (4096), and they should be used liberally. Abstracting shared functionality like that is not the role of the Zscript receiver, instead, the command layouts should share patterns and languages. Then it is the role of good client side software to provide meaningfully shared interfaces onto those capabilities. This way, no more tension is added to the difficult low-level code, making it easier to use on a range of devices, and no capabilities are hidden from the client side, so abstractions are optional rather than mandatory.
This gives better flexibility, moves complexity to where it can easily be absorbed, while still providing useful abstractions.
It also removes issues surrounding pointless settings, like setting the baud rate of a TCP serial connection.


2023-08-14 Optimisation for embedded builds
---
Spent a while optimising for code size on the arduino - got a minimal version (including deleting code which wasn't relevant) down to 8388 bytes, which is larger than `generic-core 2` (at ~7400 bytes), but not too large. To get this in a real version we'll need to add `#ifdef`s to the code.
More general optimisation guides appear to be:
- Inlining is very important, for both speed and code size. In light of this, calling a complex function twice (instead of once) costs ~200 bytes of flash.
- Bit-packing bools is free, bit-packing other values at the bottom of bytes is free, while putting them elsewhere in a byte isn't too expensive.
- Most other optimisation attempts result in marginal or minimal gains. Virtual functions aren't free, but aren't too bad either.


2023-07-20 Buffering, notifications and errors
---
Rules on peripheral buffering (and the distinction between receivers/transmitters with and without buffers):

A peripheral which has asynchronous data reception MUST buffer that data in some form (most likely a ring buffer).
It SHOULD allow notification generation when that buffer is near-full, to allow intelligent handling by a client, but it MUST make it unambiguous when data is lost due to buffer overrun, and where in the buffer the data was lost from. It MAY generate notifications when it believes a useful amount of data has accumulated in the buffer.
Errors/failures found in the reception of this data MUST be relayed at the appropriate point in the buffer - i.e. when the data with the error is read.

A peripheral MAY also buffer transmitted data. This allows a command which is transmitting data to exit before the data is actually transmitted. This MUST NOT be done when the transmission of that data can result in an error/failure other than one which implies a loss of device function.
The transmitted data MUST be transmitted in the order it was added to the buffer. If a command needs to add data to the transmit buffer, but the buffer is too full, it MUST either wait (ideally using the asynchronous system for command execution) for the buffer to be empty enough, or fail.

If a command would affect the functioning of the peripheral but either of the read or write buffers have data in them, it MUST NOT run until both are empty. This can either be accomplished by waiting like any other asynchronous command (particularly if the write buffer has data in it), or by failing. 
A 'force' flag MAY be allowed, which allows the command to take affect despite the current data state of the buffers. 

2023-07 Failure and Error codes swapped
---
Semantic parser (Java version) is done, and we've ported the tokenizer to C++. Interesting decisions along the way include:
* changing response status meanings (the 'S' field). So far, we've had 0 (success), 0x1-0xf (hard error, stop execution), and 0x10 onwards (command failures, skip to ORELSE ('|') commands). But actually, we have lots of detectable hard error conditions, like syntax errors (eg missing close-quote), resource issues (eg command too long), and command errors (eg required field missing). And yet we've only ever needed a single command-fail value. Error statuses are simply more diverse than failure statuses. 
*Decision*: we've reworked it: 0x1-0xf are command-fails, and 0x10+ are errors. Better.

* We realized that it might be bad not to be able to distinguish command sequences from responses - they both have the same general syntax and structure. *Decision*:  _All_ response-sequences MUST begin with `'!'`. Up to now, only notification (async) responses had them, to identify their source (eg script-space, or interrupt notification). Now, `'!'` really means `'!0'`, implying source `0`, which is the synchronous response source.

2023-07-14 Boolean fields
---
(Resolved 2023-08-16)

Working on what _required_ and _not required_ means for boolean fields. Decided to distinguish three types of boolean-like values: `flags`, `booleans` and `tri-states`. 
- A `flag` is either not present or present. 
- A `boolean` is either zero (false) or non-zero (true)
- A `tri-state` is not present, zero, or non-zero (so, like an optional boolean).

This is annoying, because if fields `A`,`B`,`C` are flag,boolean,tri-state respectively, then these are all false: `BC` and these are all true: `AB1C1` - that is, a _flag_ when set looks like a _boolean_ false.

2023-06 RingBuffer progress
---
Lots of progress with Java RingBuffer pilot. Much simplified tokenizing, but still got the complicated sequence-level semantic analyzer to go.


2023-04-09 RingBuffer tokenizer
---
Situation: we've been thinking about slots and parsing and general complexity of the parse system, realized that separating Zcode tokenizing from semantic parsing makes all components far simpler, and means that we don't need separate stores for the BigField, other Fields, etc. 

We've been trying to consolidate on a single design approach for a parser that would be easy to write in C, Java, Python, PIC assembly, etc ... ideally so that anyone can write a new Zcode code in a short time. Then we need to build a test framework to allow them to "certify" it. 

So, we're trialling a new approach in Java, where we have a fixed size ring-buffer, and the main parser writes its finding in a sequence of &lt;LEN> &lt;CODE> &lt;DATA...> tokens. By running as a ring-buffer, there can be a region where an incoming command byte-stream dumps its tokenized state, and another region where command-sequences are being read. Ideally the write phase is so lightweight and byte-by-byte that it could live in a MCU's interrupt handler, with small and bounded execution time.


Failures priorities - esp around parse/buffer overrun errors, in descending order of priority:
1. Leave devices in a usable state, locks not left locked, return suitable Sxx field: overrun overrides others
1. Ensure that caller knows what has been done and what has been aborted (using the returned 'S0 & S0 & | |' command separators
1. Failing as early as possible in command sequence - a parse error later will terminate sequence after any currently running commands
1. Include '_' echo field if readable
1. Include '&' and '|' to indicate the command where the error occurred

Probably reserve S1 as "Fatal Device Error" - we're not going to execute your command because the Zcode can't guarantee anything, eg battery is flat. Best effort. This might have been pre-warned with a Notification.
