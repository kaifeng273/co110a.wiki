##ALU
```
CHIP ALU {
    IN  
        x[16], y[16],  // 16-bit inputs        
        zx, // zero the x input?
        nx, // negate the x input?
        zy, // zero the y input?
        ny, // negate the y input?
        f,  // compute out = x + y (if 1) or x & y (if 0)
        no; // negate the out output?

    OUT 
        out[16], // 16-bit output
        zr, // 1 if (out == 0), 0 otherwise
        ng; // 1 if (out < 0),  0 otherwise

    PARTS:
   // Put you code here:
   // zx
   Mux16(a = x, b = false, sel = zx, out = xzx);
   // nx
   Not16(in = xzx, out = Nxzx);
   Mux16(a = xzx, b = Nxzx, sel = nx, out = xzxnx);

   // zy
   Mux16(a = y, b = false, sel = zy, out = yzy);
   // ny 
   Not16(in = yzy, out = Nyzy);
   Mux16(a = yzy, b = Nyzy, sel = ny, out = yzyny);

   // f
   Add16(a = xzxnx, b = yzyny, out = Addxy);
   And16(a = xzxnx, b = yzyny, out = Andxy);
   Mux16(a = Andxy, b = Addxy, sel = f, out = xyf);

   // no // ng 
   Not16(in = xyf, out = Nxyf);
   Mux16(a = xyf, b = Nxyf, sel = no, out = out, out[0..7]=outP1,out[8..15]=outP2, out[15] = ng);
   
   // zr
   Or8Way(in = outP1, out = OrOut01);
   Or8Way(in = outP2, out = OrOut02);
   Or(a = OrOut01, b = OrOut02, out = Nzr);
   Not(in = Nzr, out = zr);

}
```