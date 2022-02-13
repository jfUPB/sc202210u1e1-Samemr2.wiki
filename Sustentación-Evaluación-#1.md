# Sustentación Evaluación #1
### Samuel Morales Rodríguez

***
Para la implementación tanto en bajo como en alto nivel, el primer paso a seguir es definir las variables

Alto nivel:


Bajo nivel: 
`@67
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
	M=M`

Se realiza la comprobación de las teclas, tanto de la F como de la C y también si no se presiona ninguna de las 2

Alto nivel: `void Keyboard_input ()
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
}  `
 