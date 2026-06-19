# XWiki

Deploy do XWiki para `wiki.librecode.coop` usando a imagem oficial `xwiki/xwiki-docker` com PostgreSQL e o `nginx-proxy` já existente no host `motoko-new`.

## Estrutura

- `docker-compose.yml`: define o XWiki, o PostgreSQL e a ligação com o proxy externo.
- `.env`: concentra a versão do XWiki e as credenciais do banco.
- `volumes/`: armazena os dados persistentes no padrão usado no `motoko-new`.

## Pré-requisitos

- O container do `nginx-proxy` precisa estar rodando no `motoko-new`.
- O companion de TLS precisa estar rodando junto com ele.
- O host `wiki.librecode.coop` precisa apontar para esse servidor.
- A rede Docker externa `reverse-proxy` precisa existir.
- O diretório do projeto no host pode ficar em `/root/projects/xwiki`, seguindo o mesmo padrão dos demais serviços.

## Deploy

1. Ajuste os valores em `.env` se quiser trocar senhas ou versão.
2. Suba a pilha com:

```bash
docker compose up -d
```

3. Acesse `https://wiki.librecode.coop`.

## Observações

- A imagem usada segue o padrão do repositório oficial `xwiki/xwiki-docker` para PostgreSQL.
- O serviço web não expõe porta pública direta; ele é publicado só pela rede `nginx-proxy`.
- O TLS é negociado pelo companion separado, então os valores `LETSENCRYPT_HOST` e `LETSENCRYPT_EMAIL` já ficam preparados no serviço web.
