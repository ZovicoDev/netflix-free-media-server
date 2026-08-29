# Netflix-Free — Servidor de Mídia com Docker e Jellyfin

Servidor de mídia pessoal, similar ao Netflix, implementado com ferramentas de código aberto em uma VM Debian 12. O projeto aplica na prática conceitos de virtualização, containerização, redes e administração de sistemas Linux.

## 🎯 Objetivo

Construir uma infraestrutura funcional capaz de:
- Servir conteúdo de vídeo (filmes e séries) por interface web
- Gerenciar múltiplos containers Docker de forma organizada
- Aplicar boas práticas de proxy reverso e controle de acesso

## 🧰 Ambiente e ferramentas

| Item | Detalhe |
|---|---|
| Sistema Operacional | Debian 12 (Bookworm) |
| Virtualização | Oracle VM VirtualBox |
| Containers | Docker CE |
| Orquestração | Docker Compose |

| Serviço | Imagem Docker | Porta | Função |
|---|---|---|---|
| Jellyfin | `jellyfin/jellyfin` | 8096 | Servidor de mídia (filmes/séries) |
| Portainer | `portainer/portainer-ce` | 9000 | Gerenciamento visual do Docker |
| Nginx Proxy Manager | `jc21/nginx-proxy-manager` | 80/81/443 | Proxy reverso |
| Komga *(adicional)* | `gotson/komga` | 8080 | Servidor de HQs/quadrinhos |

## 🗂️ Estrutura do projeto

```
netflix-free/
├── docker-compose.yml
├── jellyfin/        (config/ e cache/ — ignorados no Git)
├── portainer/        (data/ — ignorado no Git)
├── nginx/            (data/ e letsencrypt/ — ignorados no Git)
├── komga/            (config/ — ignorado no Git)
└── data/              (media/movies, media/series, comics — ignorados no Git)
```

> Volumes com dados reais (mídia, cache, certificados) ficam de fora do repositório via `.gitignore` — só a configuração (`docker-compose.yml`) é versionada.

## 🎬 Jellyfin — Servidor de mídia

Configurações realizadas:
- Bibliotecas de Filmes e Séries apontando para `/media/movies` e `/media/series`
- Plugin TMDb para metadados e capas automáticas
- Usuário administrador e usuário restrito (perfil infantil) com controle parental configurado (classificação etária máxima 12/A12)

## 🐳 Portainer — Gerenciamento Docker

Interface gráfica web para visualizar, iniciar, parar e configurar os containers sem depender da linha de comando.

## 🌐 Nginx Proxy Manager — Proxy reverso

Redireciona requisições por nome de domínio em vez de IP:porta, tornando o acesso mais organizado:

- `jellyfin.local` → porta 8096
- `portainer.local` → porta 9000
- `komga.local` → porta 8080

## 📚 Komga — Servidor de quadrinhos (adicional)

Não fazia parte do escopo original do projeto. Foi adicionado por iniciativa própria, aproveitando um acervo pessoal de HQs (CBZ/CBR) já disponível, como forma de expandir a infraestrutura além do exigido.

## 💭 Reflexões técnicas

**Vantagens de containers:** isolamento (evita conflito de dependências), portabilidade, menor overhead que VMs, e gerenciamento facilitado via Docker Compose e Portainer.

**Self-hosted vs. SaaS:** self-hosted dá controle total e privacidade, sem mensalidade, mas exige conhecimento técnico e manutenção própria. SaaS (ex: Netflix) entrega comodidade e catálogo pronto, com custo recorrente e dependência de terceiros.

**Escalar para milhares de usuários** exigiria orquestração com Kubernetes, balanceadores de carga, CDN para distribuição de conteúdo, clusters de GPU para transcodificação e armazenamento distribuído (ex: Ceph).

**Segurança:** principais riscos são exposição de serviços internos, imagens desatualizadas, senhas fracas e dados sem criptografia. Mitigações: atualizações constantes, 2FA, HTTPS com certificados válidos, firewall (UFW/iptables), fail2ban e backups criptografados.

## ▶️ Como executar

```bash
git clone https://github.com/ZovicoDev/netflix-free-media-server.git
cd netflix-free-media-server
docker compose up -d
```

Acesse o Jellyfin em `http://<IP_DA_VM>:8096`.

---
Projeto desenvolvido como atividade prática de infraestrutura e containerização — UNICEPLAC.
