
***
**Para la implementación tanto en bajo como en alto nivel, el primer paso a seguir es definir las variables.**

_Alto nivel:_
```
byte C = 67;
byte F = 70;
int K = 24576;
int indice_pixel = 24575;
sbyte fill = 0;
```

_Bajo nivel: _
```
        @67
	D=A
	@c
	//cogigo c
	M=D
	@70
	D=A
	@f
	//codigo F
	M=D
	@24576
	D=A 
	@k
	//input keyboard
	M=D 
	@24575
	D=A 
	@indice_pixel
	M=D
	@fill
	M=M
```
**Se realiza la comprobación de las teclas, tanto de la F como de la C y también si no se presiona ninguna de las 2.**

_Alto nivel:_ 
```
void Keyboard_input ()
{
    indice_pixel = 24575;
    if (RAM[K]==F)
    {
        fill = -1;
        Paint();
    }
    else if (RAM[K]==C)
    {
        fill = 0;
        Paint();
    }
    else
    {
        fill = RAM[indice_pixel];
    }
} 
```
_Bajo nivel:_
```
  (kEYBOARD_INPUT) 
        @24575
	D=A 
	@indice_pixel
	M=D
    //COMPROBACION DE TECLADO
        @k
	A=M 
	D=M 
	@fill 
	M=-1
    //COMPROBAMOS SI ES LA LETRA F 
	@f 
	D=D-M
	@PAINT 
	D;JEQ 
    //RETORNAMOS AL VALOR DEL INPUT 
        @f
	D=D+M 
	@fill 
	M=0
    //COMPROBAMOS SI ES LA LETRA C
	@c 
	D=D-M
	@PAINT 
	D;JEQ 
    //SI NO ES NINGUNA DE LAS DOS
	@24575
	D=M 
	@fill 
	M=D
```
**Utilizamos la función PAINT para que recorra cada pixel de la pantalla, y se realiza el ciclo de iteración.**

_Alto nivel:_ 
```
void Paint ()
{
    for(int i = indice_pixel; i < 16384; i--)
    {
        RAM[i] = fill;
    }
}

while (true)
{
    Keyboard_input();
}
```
_Bajo nivel:_
```
(PAINT)
        @fill
	D=M
        @indice_pixel
	A=M 
	M=D
	@indice_pixel
	D=M 
	@16384
	D=D-A
	@kEYBOARD_INPUT
	D;JLE
	@indice_pixel 
	M=M-1
	@PAINT
        0;JMP
   
