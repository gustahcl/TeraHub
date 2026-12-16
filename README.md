# TeraHub

**A infraestrutura de automação de deploy da Terabits.** Um push no GitHub testa, gera a imagem Docker, publica no GitHub Container Registry e coloca a aplicação no ar na VPS, com HTTPS, sem ninguém precisar entrar no servidor por SSH.

O TeraHub não é um painel nem uma API: é a camada de infraestrutura que automatiza o caminho do commit até a aplicação rodando. Ele usa apenas ferramentas open source e o que a Terabits já usa (GitHub, GitHub Actions, Docker, Linux). É desenvolvido como Projeto Integrador por uma equipe de 5 pessoas, com entrega até **31/12/2026**.

> **Status:** em fase inicial. O repositório ainda não tem os arquivos de infraestrutura. Este README descreve o que será construído e será atualizado com os comandos reais assim que existirem.

## Sumário

- [O problema](#o-problema)
- [O que o TeraHub faz](#o-que-o-terahub-faz)
- [Escopo](#escopo)
- [Requisitos](#requisitos)
- [Arquitetura e stack](#arquitetura-e-stack)
- [Fluxo de deploy e rollback](#fluxo-de-deploy-e-rollback)
- [Segurança, LGPD e DevSecOps](#segurança-lgpd-e-devsecops)
- [Como usar](#como-usar)
- [Como contribuir](#como-contribuir)
- [Limitações conhecidas](#limitações-conhecidas)

## O problema

Hoje o deploy na Terabits é parcialmente manual e depende de quem tem acesso técnico à VPS: o código vai para o Git, alguém atualiza o código no servidor via SSH, faz o build, recria os containers Docker e reinicia os serviços quando precisa. Isso deixa o processo lento, difícil de padronizar e arriscado na hora de voltar uma versão.

## O que o TeraHub faz

| Dor atual | Como o TeraHub resolve |
| --- | --- |
| Deploy manual, com várias etapas | Pipeline automático no GitHub Actions a partir do push |
| Só quem tem SSH consegue publicar | O pipeline publica; a equipe só precisa de acesso ao repositório |
| Rollback difícil: achar a versão estável e recriar o ambiente | Cada imagem é marcada com o hash do commit; o rollback reusa uma imagem anterior, sem rebuild |
| Variáveis de ambiente soltas no servidor | Segredos guardados no GitHub e entregues ao container só no deploy |
| Não há política única de testes | Testes e verificações de segurança obrigatórios no pipeline |
| Cada projeto publicado de um jeito | Um pipeline reutilizável, igual para todos os projetos |

**Critério de sucesso:** um push no GitHub coloca uma aplicação de exemplo no ar sozinho, com HTTPS, e um rollback volta a versão anterior sem rebuild.

## Escopo

### Entra

- Pipeline de CI/CD reutilizável no **GitHub Actions**, que qualquer projeto da Terabits pode chamar
- Build da imagem **Docker** e push para o **GitHub Container Registry (GHCR)**, com tag pelo hash do commit
- Deploy automático na **VPS** a cada push na branch configurada, ou manual pelo botão "Run workflow"
- Rollback para uma imagem anterior que já está no GHCR
- Preparação da VPS: Docker, usuário de deploy com permissões mínimas, firewall
- **Nginx** como proxy reverso, um subdomínio por aplicação, com **HTTPS** via Let's Encrypt
- Segredos e variáveis por aplicação gerenciados no GitHub
- Logs do pipeline no GitHub Actions e logs da aplicação via Docker
- Health check do container antes de considerar o deploy concluído
- Uma aplicação de exemplo publicada pelo fluxo completo

### Fica de fora

- Painel web (front-end) e API própria (back-end)
- Kubernetes/K3s e vários servidores
- Cofre de segredos dedicado (Vault ou Kubernetes Secrets)
- Dashboards Prometheus + Grafana integrados
- Terraform para portabilidade entre AWS, Azure e GCP
- Registry de imagens próprio
- Acesso para clientes da Terabits

A arquitetura não fecha a porta para esses itens: tudo roda em containers, então eles podem ser adicionados depois sem refazer o pipeline.

## Requisitos

### Funcionais

| ID | Requisito |
| --- | --- |
| RF01 | Um push na branch configurada dispara o pipeline do projeto |
| RF02 | A equipe pode disparar um deploy manualmente pelo GitHub Actions |
| RF03 | O pipeline roda os testes do projeto e para se algum falhar |
| RF04 | O pipeline gera a imagem Docker, marca com o hash do commit e envia ao GHCR |
| RF05 | O pipeline sobe o container novo na VPS e só remove o antigo se o novo passar no health check |
| RF06 | Cada aplicação fica acessível por um subdomínio próprio, com HTTPS |
| RF07 | Variáveis e segredos de cada aplicação são definidos no GitHub e entregues ao container no deploy |
| RF08 | A equipe faz rollback para qualquer imagem anterior informando a tag |
| RF09 | Os logs de cada etapa ficam visíveis no GitHub Actions |

### Não funcionais

| ID | Requisito |
| --- | --- |
| RNF01 | Deploy completo em poucos minutos; rollback em menos de 1 minuto |
| RNF02 | Nenhum segredo no repositório, na imagem Docker ou nos logs |
| RNF03 | Somente ferramentas open source ou já usadas pela Terabits |
| RNF04 | Tudo em containers, para rodar em outra VPS ou provedor sem mudanças grandes |
| RNF05 | Acesso às aplicações somente por HTTPS |
| RNF06 | Acesso à VPS restrito: usuário de deploy dedicado, sem login por senha, só as portas necessárias abertas |
| RNF07 | Toda mudança na infraestrutura passa por pull request revisado |

## Arquitetura e stack

O GitHub Actions é o centro: recebe o push, testa, gera a imagem, publica no GHCR e manda a VPS atualizar o container. Na VPS, o Nginx recebe o tráfego HTTPS e encaminha para o container de cada aplicação.

```
 Desenvolvedor ── push ──▶ GitHub ──▶ GitHub Actions
                                       │  testes + verificações de segurança
                                       │  docker build (tag = hash do commit)
                                       ▼
                                      GHCR
                                       │  deploy
                                       ▼
 Usuário ── HTTPS ──▶ ┌──────────────────── VPS ────────────────────┐
                      │  Nginx (proxy reverso + Let's Encrypt)       │
                      │     ├──▶ app-1 (container)                   │
                      │     ├──▶ app-2 (container)                   │
                      │     └──▶ ...                                 │
                      └──────────────────────────────────────────────┘
```

| Camada | Tecnologia | Por quê |
| --- | --- | --- |
| CI/CD | GitHub Actions | Já usado pela Terabits e integrado ao GitHub |
| Containers | Docker e Docker Compose | Padrão atual da Terabits |
| Registry | GitHub Container Registry | Integrado ao GitHub, sem custo extra |
| Proxy reverso | Nginx | Roteia os subdomínios para os containers |
| HTTPS | Let's Encrypt | Certificados gratuitos e renovação automática |
| Servidor | VPS Linux da Terabits | Infraestrutura que a empresa já tem |

**Decisão em aberto:** como o GitHub Actions chega na VPS. As opções são SSH com um usuário de deploy dedicado e chave guardada nos segredos do GitHub, ou um runner self-hosted do GitHub Actions instalado na própria VPS. A escolha será registrada aqui.

## Fluxo de deploy e rollback

1. Um push na branch configurada (ou "Run workflow") inicia o pipeline.
2. O pipeline roda os testes e as verificações de segurança. Se algo falhar, para aqui e nada muda na VPS.
3. A imagem Docker é gerada, marcada com o hash do commit e enviada ao GHCR.
4. Na VPS, o container novo sobe ao lado do atual.
5. Se passar no health check, o Nginx passa o tráfego para ele e o antigo é removido. Se falhar, o atual continua no ar e o pipeline fica vermelho.

O **rollback** pula o build: a equipe roda o workflow de rollback informando a tag de uma versão anterior, e a VPS sobe aquela imagem que já está no GHCR pelo mesmo fluxo.

## Segurança, LGPD e DevSecOps

A infraestrutura guarda credenciais e tem acesso ao servidor, então segurança e privacidade são requisitos desde o primeiro arquivo. Esta seção lista as diretrizes que o projeto deve seguir; ela não descreve controles já implementados.

### Diretrizes de segurança

- **Segredos fora do código:** nenhuma senha, token ou chave entra no repositório ou na imagem. Segredos ficam nos *Secrets* e *Environments* do GitHub e um arquivo de exemplo sem valores reais documenta o que é preciso.
- **Menor privilégio:** o pipeline usa tokens com as permissões mínimas, e o usuário de deploy na VPS só consegue o que o deploy precisa.
- **VPS protegida:** login só por chave, sem root remoto, firewall com apenas as portas 22, 80 e 443, e atualizações de segurança em dia.
- **Docker com cuidado:** o acesso ao Docker equivale a root no servidor, então nunca é exposto na rede.
- **Containers enxutos:** imagens base oficiais e pequenas, rodando com usuário sem privilégios sempre que possível.
- **HTTPS obrigatório** em todas as aplicações, com redirecionamento de HTTP para HTTPS.
- **Aprovação para produção:** o deploy em produção pode exigir aprovação de uma pessoa da equipe pelas regras de *Environment* do GitHub.

### DevSecOps no pipeline

A segurança entra no pipeline junto com os testes, para que um problema apareça no pull request e não em produção. O plano é usar ferramentas open source para:

- Análise estática de código (SAST)
- Verificação de dependências vulneráveis
- Varredura de segredos commitados por engano
- Varredura das imagens Docker antes do push ao GHCR
- Verificação dos próprios arquivos de infraestrutura (Dockerfiles e workflows)

### LGPD

O TeraHub em si não guarda dados pessoais: ele não tem banco nem cadastro de usuários, e o controle de acesso é o do próprio GitHub. As aplicações que ele publica podem tratar dados pessoais, então a infraestrutura ajuda a cumprir a Lei Geral de Proteção de Dados (Lei nº 13.709/2018) assim:

- **Segurança como obrigação legal:** HTTPS, segredos protegidos e acesso restrito ao servidor são a base técnica pedida pelo art. 46 da LGPD.
- **Logs sem dados pessoais nem segredos:** o pipeline não imprime variáveis sensíveis, e os logs têm tempo de retenção definido.
- **Rastreabilidade:** cada deploy fica registrado no GitHub, com quem disparou, qual commit e quando.
- **Responsabilidade de cada aplicação:** os dados tratados por uma aplicação são responsabilidade dela; a infraestrutura não lê nem copia esses dados.

### Reportar uma vulnerabilidade

Encontrou uma falha de segurança? **Não abra uma issue pública.** Use o reporte privado de vulnerabilidades do GitHub, na aba *Security* do repositório, ou fale diretamente com a equipe.

## Como usar

Ainda não há arquivos para usar. O plano é que um projeto da Terabits adote o TeraHub em três passos:

1. Ter um `Dockerfile` na raiz do projeto.
2. Adicionar um workflow curto que chama o pipeline reutilizável do TeraHub.
3. Cadastrar os segredos e o subdomínio da aplicação no GitHub.

Os arquivos, as variáveis exigidas e o passo a passo de preparação da VPS entram nesta seção junto com o código que os cria.

## Como contribuir

Todo trabalho nasce de um card no Trello e termina em um pull request revisado. Nada vai direto para a `main`.

1. Pegue um card em "A Fazer", coloque seu nome e mova para "Em Andamento".
2. Crie a branch `feature/<numero>-<nome-curto>`, por exemplo `feature/06-pipeline-build`.
3. Faça commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/): `feat:`, `fix:`, `docs:`, `ci:`, `chore:`.
4. Abra um pull request citando o card e mova o card para "Em Revisão / Testes".
5. Outra pessoa da equipe revisa e aprova; com o pipeline verde, o pull request é mergeado.
6. Marque o checklist e mova o card para "Concluído".

**Definition of Done:** um card só está concluído quando atende aos critérios de aceite, passou no pipeline (incluindo as verificações de segurança), foi revisado por outra pessoa da equipe, não expõe segredos nem dados pessoais e está documentado neste README.

## Limitações conhecidas

- O rollback volta a imagem, mas não reverte migrações de banco das aplicações.
- Uma única VPS: sem alta disponibilidade.
- Sem painel próprio: deploys, histórico e logs são vistos no GitHub.
- Métricas apenas básicas (status e health check do container), sem histórico.
