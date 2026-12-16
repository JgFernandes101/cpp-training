#include <iostream>

struct No {
    int dado;
    No* prox;
};

void inserirOrdenado(No*& inicio, int x){
    if (No* p = new No){
        p->dado = x;
        p->prox = nullptr;
        if (inicio == nullptr || x < inicio->dado){
            p->prox = inicio;
            inicio = p;
            return;
        }
        No* atual = inicio;
        while (atual->prox != nullptr && atual->prox->dado < x){
            atual = atual->prox;
        }
        p->prox = atual->prox;
        atual->prox = p;
    }   
}
