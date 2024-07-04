General notes, so we don't forget stuff
===


2021 - Keeping ARM target size small
---
Do not use static variables inside methods - they can (sometimes) cause the compiler to pull in 70k of handler code, as they have complicated edge cases. Instead declare the variables in the class, and access them from there.

When pulling in large templated libraries, ensure that only one cpp file includes the whole thing, as otherwise compilation times can explode. This includes zscript.hpp, Ethernet.h, etc.

2021 - USB Helpful Links
---
* https://www.kernel.org/doc/html/latest/driver-api/usb/error-codes.html

* https://docs.kernel.org/usb/usbmon.html