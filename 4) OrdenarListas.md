#include <iostream>

struct No{
    int dado;
    No* prox;
};

No* ordenarListas(No*& lista, No*& lista2) {
    if (lista == nullptr){
       No* restante = lista2;
        return restante;
    }
    if (lista2 == nullptr){
        No* restante = lista;
        return restante;
    }
    No* resultado;
    if (lista->dado < lista2->dado){
        resultado = lista;
        resultado->prox = ordenarListas(lista->prox, lista2);
    } else {
        resultado = lista2;
        resultado->prox = ordenarListas(lista, lista2->prox);
    }
    return resultado;
}
