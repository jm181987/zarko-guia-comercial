# ZARKO Guia Comercial

Landing page original em português, com imagens e PDF incorporados no HTML.

## Deploy no Coolify
- Repositório: jm181987/zarko-guia-comercial
- Branch: main
- Build Pack: Dockerfile
- Base directory: /
- Dockerfile: /Dockerfile
- Porta interna: 80
- Domínio: https://guia.grupozarko.com.br

No DNS, criar um registro A para guia apontando ao IP público do servidor Coolify. O proxy gerencia HTTPS. Não requer banco de dados nem variáveis de ambiente. O cadastro encaminha os dados via WhatsApp, sem armazenamento centralizado.
