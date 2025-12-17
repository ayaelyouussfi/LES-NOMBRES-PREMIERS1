# LES-NOMBRES-PREMIERS1
LES NOMBRES PREMIERS1

#include <stdio.h>
#include <stdlib.h>

int main() {
    int N;
    printf("Entrez un nombre entier (limite) : ");
    scanf("%d", &N);
    if (N < 2) {
        printf("Il n'y a pas de nombres premiers.\n");
        return 0;
    }
    int *prime = malloc((N + 1) * sizeof(int));
    for (int i = 0; i <= N; i++) {
        prime[i] = 1;
    }
    for (int p = 2; p * p <= N; p++) {
        if (prime[p] == 1) {
            for (int i = p * p; i <= N; i += p) {
                prime[i] = 0;
            }
        }
    }
    printf("Nombres premiers jusqu'a %d :\n", N);
    for (int i = 2; i <= N; i++) {
        if (prime[i] == 1) {
            printf("%d ", i);
        }
    }
    printf("\n");
    free(prime);
    return 0;
}


