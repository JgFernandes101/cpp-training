#include <iostream>

struct No{
    int dado;
    No* prox;
};

void inverter(No*& inicio){
    if (inicio == nullptr || inicio->prox == nullptr) {
        return;
    }
    No* aux = inicio;
    No* aux2 = inicio;
    if (aux->prox->prox == nullptr) {
        aux = aux->prox;
        aux2->prox = nullptr;
        aux->prox = aux2;
        return;
    }
    No* aux3 = inicio;
    aux = aux->prox->prox;
    aux2 = aux2->prox;
    aux3->prox = nullptr;
    aux2->prox = aux3;
    while (aux != nullptr) {
        aux3 = aux2;
        aux2 = aux;
        aux = aux->prox;
        aux2->prox = aux3;
    }
    return;        
}
