# chinese_palmvein
I recently received a chinese palmvein device. 
https://www.alibaba.com/product-detail/Binocular-Hand-Palm-Vein-Recognition-Camera_1601515690057.html?spm=a2756.order-detail-ta-bn-b.0.0.1daff19cbUUdgB

Its a neat little device. Bout the size of half a deck of playing cards. Metal casing. Reassuringly heavy. Plug it into you USB port et voila.
Works with Linux to the extent that you can run it with "cheese" and get images out of it in RGB *and* NIR. Prrty goof for under 100$ CAD.

But...
It came with an SDK but that SDK was *heavily* biased towards Windows and Android (ARM). 
That's OK except to get it do to actual useful things with palms, you need to use the algorithms in the lib, and thats where it gets wierd.
The lib needs to be "activated" with a code. 
To get the code you need to decrypt a license. 

Getting the license isn't hard. There is sample C code that talks to the device and you get 112 bytes out. 
You then have to crunch these 112 bytes to get a 16 bytes "activation code" for the palmvein lib. 
But to do the crunching you need to send and receive data to/from the device. 
And the methods to send and reciver data is baked into a WINDOWS ONLY DDL in one version of the "SDK".

So our task is to write some C code to send the 112 bytes license to the device and get a 16 bytes activation code back so we can use the palmvein algorithms.

The SDKs provided by the manufacturer sort of have everything we need, but its lost in a vortex on JNI and other superfluous crap. 
Our task is to just get down to the brass tacks: the 100 or so lines of C code that we need to get that damned activation code so we can use the device 
 in the way we intended to when we handed over our 100$ CAD. 


