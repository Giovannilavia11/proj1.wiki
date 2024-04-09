# **Integrantes**

Nome: Felipe do Nascimento Fonseca - RA: 10409389

Nome: Giovanni Alves Lavia - RA: 10409448

<hr>

# **Código Fonte:**

<br>

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

#define NUM_TRANSACOES 100 // Define o número de transações

struct Conta {
int saldo;
};

typedef struct Conta Conta; // Define um tipo de dado 'Conta' que armazena o saldo

Conta conta1, conta2; // Declara duas variáveis do tipo Conta para representar as contas
sem_t mutex; // Declara um semáforo para sincronização

void *transferencia(void *arg) { // Define a função para realizar a transferência
int valor = *((int *)arg); // Obtém o valor a ser transferido da thread principal

sem_wait(&mutex); // Bloqueia o semáforo para acesso exclusivo

if (conta1.saldo >= valor) { // Verifica se há saldo suficiente na conta 1
    conta1.saldo -= valor; // Deduz o valor transferido da conta 1
    conta2.saldo += valor; // Adiciona o valor transferido à conta 2

    printf("Transferência concluída com sucesso!\n");
    printf("Saldo de conta1: %d\n", conta1.saldo); // Exibe o saldo atual da conta 1
    printf("Saldo de conta2: %d\n", conta2.saldo); // Exibe o saldo atual da conta 2
} else {
    printf("Saldo insuficiente para transferência.\n"); // Se não houver saldo suficiente, imprime uma mensagem
}

sem_post(&mutex); // Libera o semáforo para outros processos
pthread_exit(NULL); // Encerra a thread
}

int main() {
pthread_t threads[NUM_TRANSACOES]; // Declara um array de threads para armazenar IDs das threads
int valores[NUM_TRANSACOES]; // Declara um array para armazenar os valores das transações
int i;

// Inicializando as contas com saldo 100
conta1.saldo = 200;
conta2.saldo = 200;

// Inicializando o semáforo
sem_init(&mutex, 0, 1);

// Criando threads para realizar as transações
for (i = 0; i < NUM_TRANSACOES; i++) {
    valores[i] = 5; // Define o valor fixo de transferência para cada transação

    if (pthread_create(&threads[i], NULL, transferencia, &valores[i]) != 0) { // Cria uma nova thread para cada transação
        perror("Erro ao criar thread.");
        exit(EXIT_FAILURE);
    }
}

// Aguardando todas as threads serem concluídas
for (i = 0; i < NUM_TRANSACOES; i++) {
    pthread_join(threads[i], NULL); // Espera cada thread terminar sua execução
}

// Destruindo o semáforo
sem_destroy(&mutex); // Libera os recursos do semáforo

printf("Transferências concluídas.\n"); // Imprime uma mensagem de conclusão

return 0;
}
```

<hr>

### **Print do Resultado do programa:**

<br>

![image](https://github.com/Giovannilavia11/proj1/assets/89709011/01b9fbb9-eb94-4d4c-af5d-cc73f70c5777)


<hr>


