Trabalhos em grupos (3o bimestre) - lista 1

Exercício 1)
#include <stdio.h>

long long factorial(int n) {
    if (n < 0) {
        return 0; 
    }
    if (n == 0 || n == 1) {
        return 1;
    }
    long long result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}

int main() {
    printf("Soma e produto das raizes da equacao (x + 1)! = x! + 6x\n");

    long long sum_roots = 0;
    long long product_roots = 1;
    int root_count = 0;

    for (int x = 0; x < 10; x++) {
        long long left_side = factorial(x + 1);
        long long right_side = factorial(x) + 6 * x;

        if (left_side == right_side) {
            printf("Raiz encontrada: x = %d\n", x);
            sum_roots += x;
            if (root_count == 0) {
                
                product_roots = x; 
                if (x == 0) {
                    product_roots = 1;
                }
            }
            if (x != 0) {
                product_roots *= x;
            }
            root_count++;
        }
    }

    printf("Soma das raizes:8 %lld\n", sum_roots);
    printf("Produto das raizes: %lld\n", product_roots);
    
    
    printf("\n");
    

    return 0;
}


Exercício 2)
#include <stdio.h>

long long factorial(int n) {
    if (n < 0) {
        return 0; 
    }
    if (n == 0 || n == 1) {
        return 1;
    }
    long long result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}

int main() {
    int total_pessoas = 7;
    int lugares_disponiveis = 5;

    
    long long arranjos = factorial(total_pessoas) / factorial(total_pessoas - lugares_disponiveis);
    
    printf("Numero de modos diferentes para as pessoas se sentarem: %lld\n", arranjos);

    return 0;
}


Exercício 3)
#include <stdio.h>

int main() {
    int total_letras, letras_usadas;
    int total_numeros, numeros_usados;
    int possib_letras = 1, possib_numeros = 1;
    int i;
    int total;

    printf("Digite o total de letras disponíveis: ");
    scanf("%d", &total_letras);
    printf("Digite o número de letras na placa: ");
    scanf("%d", &letras_usadas);

    printf("Digite o total de números disponíveis: ");
    scanf("%d", &total_numeros);
    printf("Digite o número de números na placa: ");
    scanf("%d", &numeros_usados);

    for(i = 0; i < letras_usadas; i++) {
        possib_letras *= (total_letras - i);
    }

    for(i = 0; i < numeros_usados; i++) {
        possib_numeros *= (total_numeros - i);
    }

    total = possib_letras * possib_numeros;

    printf("O número de placas possíveis eh: %d\n", total);

    return 0;
}

Exercício 4)
#include <stdio.h>

void fibonacci(int n, int *resultado) {
    if(n == 0) {
        *resultado = 1;
    } else if(n == 1) {
        *resultado = 1;
    } else {
        int a, b;
        fibonacci(n-1, &a);
        fibonacci(n-2, &b);
        *resultado = a + b;
    }
}

int main() {
    int N, FN;
    printf("Digite o número do mês: ");
    scanf("%d", &N);

    fibonacci(N, &FN);

    printf("Número de casais de coelhos no mês %d: %d\n", N, FN);
    return 0;
}

Exercício 5)
#include <stdio.h>

int main() {
    int n, i;
    unsigned long long fatorial = 1;

    printf("Digite um número inteiro: ");
    scanf("%d", &n);

    if (n < 0) {
        printf("Fatorial não definido para números negativos.\n");
        return 0;
    }

    for (i = 1; i <= n; i++) {
        fatorial *= i;
    }

    printf("O fatorial de %d é: %llu\n", n, fatorial);
    return 0;
}

Exercício 6)
#include <stdio.h> int engenharia(){
printf("Engenharia");
}
int edificacoes(){ printf("Edificacoes");
}
int sistemas(){ printf("Sistemas");
}
int codinva(){ printf("Codigo Invalido");
}
int main()
{
int cod;
printf("Insira o codigo do curso"); scanf("%d",&cod);
switch(cod){
case 1: engenharia(); break; case 2: edificacoes(); break; case 3: sistemas(); break; default: codinva(); break;
}
return 0;
}

Exercício 7)
#include<stdio.h>
#include<stdlib.h>
#include<math.h>
void potencia(float a,float b){
	a= a*a*a*a;
	b= b*b*b*b;
	printf("Os numeros elevados a potencia 4 resultam:\n%.2f\n%.2f\n",a,b);
}

void raiz(float a, float b ){
	a=sqrt(a);
	b=sqrt(b);
	printf("A raiz quadrada resulta:\n%.2f\n%.2f\n",a,b);
}

void fatorial(float a,float b){
	float resultadoA=1,resultadoB=1;
	for(int i=1;i<=a;++i){
		resultadoA *= i;
	}
	for(float i=1;i<=b;++i){
		resultadoB *= i;
	}
	printf("O fatorial dos numeros resulta:\n%.2f\n%.2f\n",resultadoA,resultadoB);
}
int main(){
	float x,y;
	char lgl;
	int menu=0;
	printf("Insira os dois valores reais\n");
	scanf("%f %f",&x,&y);
	system("cls");
	while(menu != 4){
	printf("\nMENU\n1 Para potenciar a 4\n2 Para fazer a raiz quadrada\n3 Para fatorial\n4 Para finalizar o programa\nDigite a opcao: ");
	scanf("%d",&menu);
	switch (menu){
		case 1:potencia(x,y);break;
		case 2:raiz(x,y);break;
		case 3:fatorial(x,y);break;
		case 4:printf("Finalizando programa\n"); break;
		default: printf("Opcao invalida\n");
	}
}
	return 0;
}


Exercício 8)
#include <stdio.h>

int main() {
    int i, aprovados = 0;
    float notas[19][4];

    for (i = 0; i < 19; i++) {
        printf("Aluno %d:\n", i + 1);
        printf("Digite a nota P1: ");
        scanf("%f", &notas[i][0]);
        printf("Digite a nota P2: ");
        scanf("%f", &notas[i][1]);
        printf("Digite a nota Trabalho: ");
        scanf("%f", &notas[i][2]);

        notas[i][3] = (notas[i][0] + notas[i][1]) * 0.7 + notas[i][2] * 0.3;

        if (notas[i][3] >= 6.0) {
            aprovados++;
        }
    }

    printf("\nResultados:\n");
    printf("P1\tP2\tTrabalho\tMédia\n");

    for (i = 0; i < 19; i++) {
        printf("%.2f\t%.2f\t%.2f\t\t%.2f\n", notas[i][0], notas[i][1], notas[i][2], notas[i][3]);
    }

    printf("\nTotal de alunos aprovados: %d\n", aprovados);

    return 0;
}


Exercício 9)
#include <stdio.h>
#include <string.h>
 struct nome{
char nome[50];
};
char decrescente(struct nome lista[10]) { char x[50];
int i,j;
for (i = 0; i <= 8; ++i) {
for (j = i + 1; j <= 9; ++j) {
if (strcmp(lista[i].nome,lista[j].nome) < 0) { strcpy(x, lista[i].nome); strcpy(lista[i].nome, lista[j].nome); strcpy(lista[j].nome, x);
}
}

}
}
 
char pesquisa(struct nome lista[10],char pesq[50], int*achou, int*posicao) { int j = 0;
*achou=0; decrescente(lista);
while (j <= 9 && *achou == 0) {
if (strcmp(pesq, lista[j].nome) == 0) {
*achou = 1;
*posicao= j;
} else { j++;
}
}
}
 
int main() {
struct nome lista[10]; int i,j;
int acha,pos; char pesq[50];
char nome[10][50], x[50];
printf("Escreva o nome dos 10 alunos:\n"); for (i = 0; i <= 9; ++i) {
printf("Aluno %d:\n", i + 1); fgets(lista[i].nome, 50, stdin);
}
decrescente(lista);
printf("Nomes em ordem decrescente:\n"); for (j = 0; j <= 9; ++j) {
printf("%s\n", lista[j].nome);
}
printf("Insira o nome a ser pesquisado:\n"); fgets(pesq, 50, stdin); pesquisa(lista,pesq,&acha,&pos);
if (acha == 1) {
printf("Nome %s achado na posicao: %d", pesq, pos + 1);
} else {
printf("Nome nao encontrado\n");
}
 
return 0;
}


Exercício 10)
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void strToLower(char str[]) {
    for (int i = 0; str[i]; i++) {
        str[i] = tolower(str[i]);
    }
}

int main() {
    char meses[12][15] = {"janeiro", "fevereiro", "março", "abril",
                          "maio", "junho", "julho", "agosto",
                          "setembro", "outubro", "novembro", "dezembro"};

    int dias[12] = {31, 28, 31, 30, 31, 30,
                    31, 31, 30, 31, 30, 31};

    char mesUsuario[20];
    int encontrado = 0;

    printf("Digite o nome do mês: ");
    scanf("%19s", mesUsuario);

    strToLower(mesUsuario);

    for (int i = 0; i < 12; i++) {
        if (strcmp(mesUsuario, meses[i]) == 0) {
            printf("O mês de %s tem %d dias.\n", meses[i], dias[i]);
            encontrado = 1;
            break;
        }
    }

    if (!encontrado) {
        printf("Mês inválido!\n");
    }

    return 0;
}
