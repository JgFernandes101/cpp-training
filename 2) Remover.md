int remover(No*& inicio, int x){
    int quantos = 0;
    while (inicio != nullptr && inicio->dado == x) {
        No* aux = inicio;
        inicio = inicio->prox;
        delete aux;
        quantos++;
    }

    if (inicio == nullptr) {
        return quantos;
    }

    No* atual = inicio;
    while (atual->prox != nullptr){
        if (atual->prox->dado == x){
            No* apagar = atual->prox;
            atual->prox = apagar->prox;
            delete apagar;
            quantos++;
        } else {
            atual = atual->prox;
        }
    }
    return quantos;
}
