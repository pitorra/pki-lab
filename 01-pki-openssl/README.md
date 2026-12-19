# Projeto 1: PKI com OpenSSL

## Objetivo
Montar uma hierarquia de certificação em dois níveis (CA raiz e CA intermédia) e emitir um certificado de servidor, usando apenas OpenSSL em Debian 13.

## Arquitetura
Lab Root CA (10 anos) -> Lab Intermediate CA (5 anos) -> web.lab.internal (90 dias)

- Algoritmo das CAs: ECDSA P-384 com SHA-384
- Algoritmo do servidor: ECDSA P-256 com SHA-256
- A CA intermédia tem `pathlen:0`, por isso não pode criar outras CAs
- As chaves das CAs estão cifradas com AES-256 e nunca são publicadas neste repositório

## Passos
1. Criar a estrutura de pastas
2. Gerar a chave e o certificado autoassinado da CA raiz
3. Gerar a chave e o pedido (CSR) da CA intermédia
4. Assinar a intermédia com a raiz (extensões em `int-ext.cnf`)
5. Gerar a chave e o CSR do servidor
6. Assinar o servidor com a intermédia (extensões em `web-ext.cnf`)

## Verificação
openssl verify -CAfile root/certs/root.crt intermediate/certs/int.crt
openssl verify -CAfile intermediate/certs/chain.crt intermediate/certs/web.crt
Ambos devolvem `OK`. Os detalhes do certificado final estão em `web-cert-details.txt`.



