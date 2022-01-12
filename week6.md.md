## RAM64
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in = load, sel = address[0..2], a = r1, b = r2, c = r3, d = r4, e = r5, f = r6, g = r7, h = r8);

    RAM8(in = in, load = r1, address = address[3..5], out = ro1); 
    RAM8(in = in, load = r2, address = address[3..5], out = ro2);
    RAM8(in = in, load = r3, address = address[3..5], out = ro3);
    RAM8(in = in, load = r4, address = address[3..5], out = ro4); 
    RAM8(in = in, load = r5, address = address[3..5], out = ro5);
    RAM8(in = in, load = r6, address = address[3..5], out = ro6);
    RAM8(in = in, load = r7, address = address[3..5], out = ro7);
    RAM8(in = in, load = r8, address = address[3..5], out = ro8);
    
    Mux8Way16(a = ro1, b = ro2, c = ro3, d = ro4, e = ro5, f = ro6, g = ro7, h = ro8, sel = address[0..2], out = out);
}
```
## RAM512
```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in = load, sel = address[0..2], a = r1, b = r2, c = r3, d = r4, e = r5, f = r6, g = r7, h = r8);

    RAM64(in = in, load = r1, address = address[3..8], out = ro1); 
    RAM64(in = in, load = r2, address = address[3..8], out = ro2);
    RAM64(in = in, load = r3, address = address[3..8], out = ro3);
    RAM64(in = in, load = r4, address = address[3..8], out = ro4); 
    RAM64(in = in, load = r5, address = address[3..8], out = ro5);
    RAM64(in = in, load = r6, address = address[3..8], out = ro6);
    RAM64(in = in, load = r7, address = address[3..8], out = ro7);
    RAM64(in = in, load = r8, address = address[3..8], out = ro8);
    
    Mux8Way16(a = ro1, b = ro2, c = ro3, d = ro4, e = ro5, f = ro6, g = ro7, h = ro8, sel = address[0..2], out = out);
}
```
## RAM4K
```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
        // Put your code here:
    DMux8Way(in=load,sel=address[9..11],a=L0,b=L1,c=L2,d=L3,e=L4,f=L5,g=L6,h=L7);
    RAM512(in=in,load=L0,address=address[0..8],out=R0);
    RAM512(in=in,load=L1,address=address[0..8],out=R1);
    RAM512(in=in,load=L2,address=address[0..8],out=R2);
    RAM512(in=in,load=L3,address=address[0..8],out=R3);
    RAM512(in=in,load=L4,address=address[0..8],out=R4);
    RAM512(in=in,load=L5,address=address[0..8],out=R5);
    RAM512(in=in,load=L6,address=address[0..8],out=R6);
    RAM512(in=in,load=L7,address=address[0..8],out=R7);
    Mux8Way16(a=R0,b=R1,c=R2,d=R3,e=R4,f=R5,g=R6,h=R7,sel=address[9..11],out=out);
}
```
## RAM16K
```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load, sel=address[12..13], a=L0, b=L1, c=L2, d=L3);
    RAM4K(in=in, load=L0, address=address[0..11], out=R0);
    RAM4K(in=in, load=L1, address=address[0..11], out=R1);
    RAM4K(in=in, load=L2, address=address[0..11], out=R2);
    RAM4K(in=in, load=L3, address=address[0..11], out=R3);
    Mux4Way16(a=R0,b=R1,c=R2,d=R3,sel=address[12..13],out=out);
}
```
## PC
```
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:
    Inc16(in = OB, out = OBA1);

    Mux16(a = OB, b = OBA1, sel = inc, out = OBI);
    Mux16(a = OBI, b = in, sel = load, out = OBIL);
    Mux16(a = OBIL, b = false, sel = reset, out = OBILR);

    Register(in = OBILR, load = true, out = OB,out = out);
}
```
![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week6/picture/bit.png)