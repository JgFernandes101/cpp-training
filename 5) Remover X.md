#include <iostream>
struct No{
    int dado;
    No* prox;
    No* prev;
};

bool remover(No*& lista, int x){
    if (lista == nullptr){
        return false;
    }
    if (lista->dado == x && lista->prox == nullptr){
        delete lista;
        lista = nullptr;
        return true;
    }
    if  (lista->dado == x && lista->prox != nullptr){
        No* remove = lista;
        lista = lista->prox;
        delete remove;
        lista->prev = nullptr;
        return true;
    }
    No* aux = lista;
    while (aux != nullptr){
        if (aux->prox != nullptr && aux->prox->dado == x){
            No* frente = aux->prox->prox;
            No* remove = aux->prox;
            delete remove;
            if (frente != nullptr){
                frente->prev = aux;
            }
            aux->prox = frente;
            return true;
        }
        aux = aux->prox;
    }
    return false;
}
