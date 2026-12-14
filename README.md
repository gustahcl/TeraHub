# TeraHub

**A plataforma de deploy da Terabits.** O desenvolvedor conecta um repositório do GitHub e a aplicação vai do commit ao ar em poucos minutos, sem acesso SSH ao servidor.

A proposta segue a linha de Render, Vercel e Railway, mas roda na infraestrutura própria da Terabits e usa apenas ferramentas open source. O TeraHub é desenvolvido como Projeto Integrador por uma equipe de 5 pessoas, com entrega do MVP em **15/01/2027**.

> **Status:** em fase inicial. O repositório ainda não tem código: API, frontend e ambiente local entram a partir dos cards de setup (#02) em diante. Este README descreve o que será construído e será atualizado com os comandos reais assim que existirem.

## Sumário

- [O problema](#o-problema)
- [O que o TeraHub faz](#o-que-o-terahub-faz)
- [Escopo do MVP](#escopo-do-mvp)
- [Fora do escopo (visão futura)](#fora-do-escopo-visão-futura)
- [Requisitos](#requisitos)
- [Arquitetura e stack](#arquitetura-e-stack)
- [Fluxo de deploy e rollback](#fluxo-de-deploy-e-rollback)
- [Segurança, LGPD e DevSecOps](#segurança-lgpd-e-devsecops)
- [Como rodar](#como-rodar)
- [Como contribuir](#como-contribuir)
- [Cronograma](#cronograma)
- [Limitações conhecidas](#limitações-conhecidas)

## O problema

Hoje o deploy na Terabits é parcialmente manual e depende de quem tem acesso técnico à VPS: o código vai para o Git, alguém atualiza o código no servidor via SSH, faz o build, recria os containers Docker e reinicia os serviços quando precisa. Isso deixa o processo lento, difícil de padronizar e arriscado na hora de voltar uma versão.

## O que o TeraHub faz

| Dor atual | Como o TeraHub resolve |
| --- | --- |
| Deploy manual, com várias etapas | Pipeline automático a partir do push no GitHub |
| Só quem tem SSH consegue publicar | Deploy pela interface, com login e perfis de acesso |
| Rollback difícil: achar a versão estável e recriar o ambiente | Histórico de deploys e rollback em um clique para a imagem anterior |
| Variáveis de ambiente soltas no servidor | Variáveis gerenciadas na plataforma, criptografadas |
| Pouca visibilidade do que está rodando | Logs e métricas de CPU e memória por aplicação |
| Não há política única de testes | Testes no pipeline de CI do próprio TeraHub |

**Critério de sucesso do MVP:** na apresentação, um push no GitHub coloca uma aplicação no ar sozinho e um clique faz o rollback.

## Escopo do MVP

Entrega em **15/01/2027**, cobrindo o fluxo completo em **uma VPS** (cards #01 a #15 no Trello):

- Login e perfis de acesso (**ADMIN** e **DEV**)
- Cadastro de aplicações ligadas a um repositório GitHub
- Deploy automático por **webhook de push** do GitHub, ou manual pelo botão
- Build da imagem **Docker** e push para o **GitHub Container Registry (GHCR)**
- Criação e gestão de containers: iniciar, parar, reiniciar
- Variáveis de ambiente por aplicação, criptografadas
- Histórico de deploys e rollback em um clique
- Logs de build e da aplicação
- Métricas básicas: CPU, memória, online/offline
- O próprio TeraHub publicado na VPS com **HTTPS**

## Fora do escopo (visão futura)

Ficam para depois do MVP e aparecem no roadmap (cards #F1 a #F6):

| Card | Item |
| --- | --- |
| #F1 | Kubernetes/K3s e vários servidores |
| #F2 | Cofre de segredos (Vault ou Kubernetes Secrets) |
| #F3 | Dashboards Prometheus + Grafana integrados |
| #F4 | Terraform para portabilidade entre AWS, Azure e GCP |
| #F5 | Registry de imagens próprio |
| #F6 | Acesso para clientes da Terabits |

Uma ideia nova entra como card na Visão Futura, não no MVP, a menos que a equipe decida trocar outro item por ela.

## Requisitos

### Funcionais

| ID | Requisito | Card |
| --- | --- | --- |
| RF01 | Usuário faz login e recebe um token de acesso | #03 |
| RF02 | ADMIN gerencia usuários; DEV gerencia apenas aplicações | #03 |
| RF03 | Usuário cadastra, edita, lista e exclui aplicações | #04 |
| RF04 | Push na branch configurada dispara um deploy | #05 |
| RF05 | Usuário dispara um deploy manualmente | #05 |
| RF06 | Sistema gera a imagem Docker, versiona com o hash do commit e envia ao GHCR | #06 |
| RF07 | Sistema sobe o container novo e remove o antigo, mostrando o status de cada etapa | #07 |
| RF08 | Usuário gerencia variáveis de ambiente de cada aplicação | #08 |
| RF09 | Usuário vê o histórico de deploys e faz rollback para qualquer versão anterior | #09 |
| RF10 | Usuário vê logs de build, logs da aplicação, CPU, memória e status | #10, #11 |

### Não funcionais

| ID | Requisito |
| --- | --- |
| RNF01 | Deploy completo em poucos minutos; rollback em menos de 1 minuto |
| RNF02 | Senhas com hash (BCrypt); variáveis sensíveis criptografadas e nunca exibidas nos logs |
| RNF03 | Somente ferramentas open source, rodando na VPS da Terabits |
| RNF04 | Arquitetura preparada para vários servidores e outros provedores (AWS, Azure, GCP) |
| RNF05 | Build sem travar a API (execução assíncrona) |
| RNF06 | Acesso à plataforma somente por HTTPS |
| RNF07 | API documentada no Swagger e coberta por testes no CI |

## Arquitetura e stack

A API do TeraHub é o centro: recebe o webhook do GitHub, usa o Docker Engine para gerar a imagem e subir o container, e guarda o estado no PostgreSQL. O Nginx roteia os subdomínios para os containers e cuida do HTTPS. Só o GitHub e o GHCR ficam fora da VPS.

```
                 push                        webhook
 Desenvolvedor ───────▶ GitHub ─────────────────────────┐
       │                                                ▼
       │  HTTPS     ┌────────┐     ┌──────────────┐   ┌─────────────────────┐
       └──────────▶ │ Nginx  │───▶ │  Frontend    │──▶│  API (Spring Boot)  │
                    └───┬────┘     │  (Next.js)   │   └──┬──────────┬───────┘
                        │          └──────────────┘      │          │
                        │                                ▼          ▼
                        │                        ┌────────────┐ ┌────────────────┐  push/pull
                        │                        │ PostgreSQL │ │ Docker Engine  │◀──────────▶ GHCR
                        │                        └────────────┘ └───────┬────────┘
                        │                                               ▼
                        └──────────────────────────────────▶  Apps hospedadas (containers)
```

| Camada | Tecnologia | Por quê |
| --- | --- | --- |
| Frontend | Next.js, React, Tailwind | Stack que a Terabits já usa |
| Backend | Spring Boot (Java) | Stack principal da equipe e já usada na Terabits |
| Banco | PostgreSQL | Open source e conhecido pela equipe |
| Containers | Docker Engine API | Padrão atual da Terabits |
| Registry | GitHub Container Registry (GHCR) | Já integrado ao GitHub, sem custo extra |
| Proxy reverso | Nginx | Roteia os subdomínios para os containers e cuida do HTTPS |
| CI | GitHub Actions | Já usado pela Terabits |

Decisões tomadas:

- **Monorepo:** API e frontend no mesmo repositório.
- **Desenvolvimento local com docker-compose**; a mesma estrutura vai para a VPS da Terabits depois.
- **Portabilidade:** como tudo é container, a mesma estrutura roda em outra VPS, AWS, Azure ou GCP. Kubernetes e Terraform entram depois (#F1, #F4).

## Fluxo de deploy e rollback

1. Um push na branch configurada (ou o botão "Deploy") cria um deploy com status **PENDENTE**.
2. A API clona o repositório e gera a imagem Docker em segundo plano (**BUILDANDO**).
3. A imagem é marcada com o hash do commit e enviada ao GHCR.
4. O container novo sobe ao lado do atual (**DEPLOYANDO**).
5. Se passar no health check, o Nginx passa o tráfego para ele e o antigo é removido (**RODANDO**). Se falhar, o atual continua no ar e o deploy fica como **FALHOU**.

O **rollback** pula o build: reusa a imagem daquela versão que já está no GHCR e sobe o container pelo mesmo fluxo.

## Segurança, LGPD e DevSecOps

O TeraHub guarda credenciais, variáveis de ambiente e código de terceiros, então segurança e privacidade são requisitos do projeto desde o primeiro card, não uma etapa no fim. Esta seção lista as diretrizes que o código deve seguir; ela não descreve controles já implementados.

### Diretrizes de segurança

- **Segredos fora do código:** nenhuma senha, token ou chave entra no repositório. Configuração sensível vem de variáveis de ambiente, e um `.env.example` sem valores reais documenta o que é preciso.
- **Senhas com hash BCrypt** e autenticação por token com expiração (RNF02, RF01).
- **Menor privilégio:** perfis ADMIN e DEV com permissões separadas (RF02), e cada componente só com o acesso de que precisa.
- **Variáveis das aplicações criptografadas** no banco e nunca exibidas em logs ou respostas da API (RNF02).
- **Webhooks verificados:** toda chamada do GitHub tem a assinatura (`X-Hub-Signature-256`) validada com o segredo do webhook antes de disparar qualquer deploy.
- **HTTPS obrigatório** em toda a plataforma (RNF06).
- **Containers com cuidado:** o acesso ao Docker Engine equivale a acesso root à VPS, então fica restrito à API e nunca é exposto na rede.
- **Validação de entrada** em todos os endpoints e tratamento de erro que não vaze detalhes internos.

### DevSecOps no pipeline

A segurança entra no CI (GitHub Actions) junto com os testes, para que um problema apareça no PR e não em produção. O plano é usar ferramentas open source:

- Testes automatizados obrigatórios no pipeline (RNF07)
- Análise estática de código (SAST)
- Verificação de dependências vulneráveis
- Varredura de segredos commitados por engano
- Varredura das imagens Docker antes do push ao GHCR

As ferramentas escolhidas e a configuração entram junto com o card #02 (Setup e CI).

### LGPD

O TeraHub trata dados pessoais de quem usa a plataforma (nome, e-mail, registros de acesso) e pode hospedar aplicações que tratam dados de clientes. Para seguir a Lei Geral de Proteção de Dados (Lei nº 13.709/2018):

- **Minimização:** coletar só os dados necessários para login e auditoria.
- **Finalidade clara:** os dados de usuários servem apenas para autenticação, controle de acesso e registro de quem fez cada deploy.
- **Logs sem dados pessoais desnecessários** e sem segredos; retenção definida em vez de guardar para sempre.
- **Direitos do titular:** um usuário pode ter seus dados consultados, corrigidos e excluídos pelo ADMIN.
- **Segurança como obrigação legal:** os controles acima (criptografia, HTTPS, menor privilégio) são também a base para cumprir o art. 46 da LGPD.
- **Dados das aplicações hospedadas** são responsabilidade de cada aplicação; o TeraHub não lê nem copia esses dados, apenas executa os containers.

### Reportar uma vulnerabilidade

Encontrou uma falha de segurança? **Não abra uma issue pública.** Use o reporte privado de vulnerabilidades do GitHub, na aba *Security* do repositório, ou fale diretamente com a equipe. Descreva o problema e como reproduzir, e a equipe responde o quanto antes.

## Como rodar

Ainda não há código para rodar. O plano é:

- Ambiente local com **docker-compose** (API, frontend e PostgreSQL), definido no card #02 (Setup e CI).
- Produção na VPS da Terabits com Nginx e HTTPS, no card #14.

Os comandos de instalação, as variáveis de ambiente e o link do Swagger entram nesta seção junto com o código que os cria.

## Como contribuir

Todo trabalho nasce de um card no Trello e termina em um PR revisado na branch `develop`.

1. Pegue um card em "A Fazer", coloque seu nome e mova para "Em Andamento".
2. Crie a branch `feature/<numero>-<nome-curto>`, por exemplo `feature/06-build-docker`.
3. Faça commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/): `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
4. Abra um PR para `develop` citando o card e mova o card para "Em Revisão / Testes".
5. Outra pessoa da equipe revisa; com o pipeline verde, o PR é mergeado.
6. Marque o checklist e mova o card para "Concluído".

**Branches (Git Flow):**

- `main`: só o que está em produção ou pronto para a apresentação
- `develop`: integração de tudo que foi aprovado
- `feature/*`: uma por card
- `hotfix/*`: correção urgente a partir da `main`

**Definition of Done:** um card só está concluído quando atende aos critérios de aceite, tem testes unitários para a regra de negócio, passou no pipeline de CI (incluindo as verificações de segurança), foi revisado por outra pessoa da equipe, não expõe segredos nem dados pessoais em código ou logs, e tem os endpoints novos documentados no Swagger.

## Cronograma

- **21/12/2026:** marco decisivo. Um push precisa colocar uma app no ar sozinho.
- **22/12/2026 a 04/01/2027:** período de festas, com menos trabalho novo.
- **15/01/2027:** entrega do MVP e apresentação.

Os prazos de cada card estão no Trello do TeraHub.

## Limitações conhecidas

- O rollback volta a imagem, mas não reverte migrações de banco das aplicações.
- Uma única VPS: sem alta disponibilidade.
- Métricas apenas do momento atual, sem histórico.
