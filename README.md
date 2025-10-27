# chinese_palmvein
I recently received a chinese palmvein device. 
https://www.alibaba.com/product-detail/Binocular-Hand-Palm-Vein-Recognition-Camera_1601515690057.html?spm=a2756.order-detail-ta-bn-b.0.0.1daff19cbUUdgB

Its a neat little device. About half the size of a deck of playing cards. Metal casing. Reassuringly heavy. Plug it in to your Linux USB port et voila.
Works with Linux to the extent that you can run it with "cheese" and get images out of it in RGB *and* NIR. Pretty good for under 100$ CAD.

But...
Despire being advertised as cmopatible with Linux, it came with an SDK that was *heavily* biased towards Windows and Android (ARM). 
That's OK except to get it do to actual useful things with palms in Linux, you need to use the algorithms in libXRCommonVeinAlgAPI.so, and thats where it gets weird.
Weird because
1. the lib needs to be "activated" with a 16 byte code
2. to get the code you need to decrypt a 112 byte license key
3. the decryption has to happen on the device on hardware against the license key
4. the license key also lives on the device

Now getting the license isn't hard. There is sample C code that talks to the device and you get 112 uint_8 bytes out. 
The problem is step (3) - running the on-device decryption. 
The SDK developer was 2 approaches.
1. In the Windows world, the camera DLL will do it for you
2. In teh Linux world, they provide a patched/hacked libuvc.so FOR ARM ... so if you have x86 Linux you're out of luck.

Now I know what you're thinking: who the actual **** would go to all those lengths to lock down a 100$ CAD device and a free SDK. Good question. 
This is one of those cases where they're in danger of making the product such a PITA to use that people (ie people like me) won't bother. 
Not when the documentation, quality and support is at a level where you are essentially on your own.

So anyway. 
Thre are a couple of ways we can (legally) go about it, in order of ascending complexity.
1. wait for the seller to provide a Linux x86 SDK, or at least a modified libuvc - waiting for the seller to update me .. whenever that will be
2. run the SDK on Windows and acquire the device key, installing the device key in your product as a configuration option - not an option for me
3. run the SDK on ARM and acquire the device key, installing the device key in your product as a configuration option - trying this with an ARM/Armbian SBC
4. reverse engineering based on USB packet sniffing - 
5. something else entirely

