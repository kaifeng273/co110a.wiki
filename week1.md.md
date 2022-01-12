## Not
```
CHIP Not {
    IN in;
    OUT out;
    PARTS:
    Nand(a=in, b=in, out=out);
}
```
 ![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week1/picture/not.png)
## And
```
CHIP And {
    IN a, b;
    OUT out;
    PARTS:
    Nand(a=a,b=b,out=miku);
    Not(in=miku,out=out);
}
```
![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week1/picture/and.png)
## Or
```
CHIP Or {
    IN a, b;
    OUT out;
    PARTS:
    Not(in=a, out=na);
    Not(in=b, out=nb);
    Nand(a=na, b=nb, out=out);
}
```
![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week1/picture/or.png)
## Xor
```
CHIP Xor {
    IN a, b;
    OUT out;
    PARTS:
    Or(a=a,b=b,out=miku);
    Nand(a=a,b=b,out=miko);
    And(a=miku,b=miko,out=out);
}
```
![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week1/picture/xor.png)
## Mux
```
CHIP Mux {
    IN a, b, sel;
    OUT out;
    PARTS:
    Not(in=sel, out=s);
    And(a=a, b=s, out=as);
    And(a=b, b=sel, out=bs);
    Or(a=as, b=bs, out=out);
}
```
![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week1/picture/mux.png)
## DMux
```
CHIP DMux {
    IN in, sel;
    OUT a, b;
    PARTS:
    Not(in=sel,out=miku);
    And(a=in,b=miku,out=a);
    And(a=sel,b=in,out=b);
}
```
![image](https://raw.githubusercontent.com/kaifeng273/co110a/master/home/week1/picture/dmux.png)