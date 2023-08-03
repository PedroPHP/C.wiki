# o que é e a diferençã entre:
matriz, vetor, array... uni, bi ,tri, multi...

# como declara um vetor
	int a[5];
tipo, nome, dentro de colchetes o numero de posiçoes
 
# como valorar posiçoes de um vetor - quatro formas... 	INDICE E O QUE COMEÇA EM 0
							POSIÇÃO E A QUANTIDADE QUE INICIA O INDICE ATE TERMINAR
PRIMEIRA FORMA DE INICIALIZAR VALORES DE UM VETOR
	int a[5]={10,20,30,40,50};
	
	printf("0=%i 1=%i 2=%i 3=%i 4=%i",a[0],a[1],a[2],a[3],a[4]);
SEGUNDA FORMA
	int a[5]={10,20,30,40};
	a[4]=50;	

	printf("0=%i 1=%i 2=%i 3=%i 4=%i",a[0],a[1],a[2],a[3],a[4]);
TERCEIRA FORMA
	int a[5]={10,20,30,40} y=50;
	a[4]=y;	
	
	printf("0=%i 1=%i 2=%i 3=%i 4=%i",a[0],a[1],a[2],a[3],a[4]);
QUARTA FORMA
	int a[5]={10,20,30,40,50};
	
	scanf("%i",&a[4]);
	
	printf("0=%i 1=%i 2=%i 3=%i 4=%i",a[0],a[1],a[2],a[3],a[4]);


# como exibir valores das posiçoes

atravez do printf(/\)

for(y=0;y<5;y++)
{
	printf("Posição %i tem o valor = %i",y,a[y]);
}

# uso de vetor com tipo char

char a[5]={'p','e','d','r','o'};	(sera uma string, cada posição tem uma letra)
	
printf("%s",a);


# Diferenças
VETOR: UMA VARIAVEL Q CONPORTA CASAS OU POSIÇOES,SEMPRE COMEÇA EM 0 UM VETOR OU MATRIZ
SE TIVER 5 POSIÇOES PODEMOS INCLUIR VALORES AS POSIÇOES

MATRIZ: SAO DOIS TIPO,MATRIZ BIDIMENCIONAIS COLUNAS E LINHAS, MATRIZ UNIDIMENCIONAL E UM VETOR

ARRAY: E A MESMA COISA QUE VETORES E MATRIZES SO QUE UNIDIMENCIONAIS

