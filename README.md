# CommunityLink

## Sistema de Voluntariado para Ações Comunitárias

---

## Sobre o Projeto

Este projeto foi desenvolvido como Atividade Prática Supervisionada (APS) na disciplina de **Análise e Projeto de Sistema** do curso de **Sistemas para Internet** do **Instituto Federal da Paraíba (IFPB) - Campus João Pessoa**, no período **2024.2**.

O **CommunityLink** é uma plataforma digital inovadora voltada para facilitar o engajamento de voluntários em atividades comunitárias e ambientais. O sistema oferece ferramentas centralizadas para gestão de eventos, comunicação entre organizadores e voluntários, acompanhamento de impacto social e reconhecimento de participantes.

### Repositório Original

Este repositório é um fork do projeto original desenvolvido pela equipe:
**[https://github.com/l-e-t-i-c-i-a/APS](https://github.com/l-e-t-i-c-i-a/APS)**

---

## Equipe de Desenvolvimento

| Desenvolvedor | GitHub |
|---------------|--------|
| **Ananda Guedes** | [@agu3des](https://github.com/agu3des) |
| **Angélica Araújo** | [@araujo-angel](https://github.com/araujo-angel) |
| **Letícia Leite** | [@l-e-t-i-c-i-a](https://github.com/l-e-t-i-c-i-a) |
| **Maira Larissa** | [@Maira-larissa](https://github.com/Maira-larissa) |

---

## Objetivos

O **CommunityLink** visa resolver os seguintes problemas:

- **Dificuldade em localizar e divulgar ações voluntárias** - Plataforma centralizada para conectar voluntários e organizadores
- **Ferramentas descentralizadas e complicadas** - Interface intuitiva e acessível para todos os perfis de usuários
- **Falta de monitoramento do impacto social** - Sistema de relatórios e análises detalhadas
- **Baixa retenção de voluntários** - Sistema gamificado com pontuação e reconhecimento
- **Esquecimento de datas importantes** - Notificações e lembretes automatizados
- **Riscos de compartilhamento de dados pessoais** - Conformidade total com LGPD e criptografia avançada

---

## Funcionalidades Principais

### Para Administradores da Comunidade
- Criar e gerenciar eventos com informações detalhadas
- Realizar backup de dados para segurança da informação
- Enviar notificações aos membros sobre atualizações e eventos
- Gerenciar membros e permissões
- Gerar relatórios detalhados de participação e impacto social

### Para Membros da Comunidade
- Cadastro e autenticação segura (incluindo login com Google)
- Visualizar e inscrever-se em eventos de interesse
- Configurar perfil personalizado com informações e interesses
- Buscar eventos já participados e baixar certificados
- Verificar regras de participação e avaliações

### Para Visitantes
- Visualizar informações públicas sobre comunidades e eventos
- Conhecer iniciativas antes de se cadastrar

### Para Patrocinadores/Parceiros
- Promover anúncios segmentados
- Visualizar métricas de alcance e engajamento

### Funcionalidades Gerais
- Autenticação dupla fator (2FA)
- Suporte multilíngue (Português, Inglês, Espanhol)
- Acessibilidade conforme WCAG
- Fóruns de discussão e enquetes
- Sistema de pontuação e recompensas
- Disponível para Web, Android e iOS

---

## Tecnologias e Arquitetura

### Arquitetura
- **Modelo:** Cliente-servidor
- **Hospedagem:** 100% Cloud (nuvem)
- **Comunicação:** HTTPS com criptografia em trânsito
- **Escalabilidade:** Dinâmica
- **Disponibilidade:** 24/7/365

### Segurança
- **Criptografia:** SHA-512 para dados sensíveis
- **Autenticação:** OAuth2 com Google + 2FA
- **Conformidade:** LGPD (Lei Geral de Proteção de Dados)

### Plataformas Suportadas
- **Web:** Chrome, Firefox, Edge (Windows, Linux, macOS)
- **Mobile:** Android e iOS (aplicativos nativos)

### Integração
- Google Authentication API
- APIs RESTful para integração com sistemas externos
- Ferramentas de CRM e análise de dados

### Documentação
- **Diagramas UML:** PlantUML
- **Versionamento:** Git
- **Licença:** MIT

---

## Estrutura do Projeto

```
communitylink_aps/
├── DVP.md                                      # Documento de Visão do Produto
├── requisitos-funcionais-e-nao-funcionais.md  # Especificação de Requisitos
├── LICENSE                                     # Licença MIT
├── README.md                                   # Este arquivo
├── historico/                                  # Documentação histórica
│   ├── diagrama-de-classes.md
│   ├── elicitacao_requisitos.md
│   ├── requisitos.md
│   ├── teste.md
│   └── uml-*.md
├── specs/                                      # Especificações e diagramas UML
│   ├── casos-de-uso/
│   │   ├── diagramas-de-uso.md
│   │   └── uml-casos-de-uso.md
│   ├── diagrama-de-atividades/
│   │   ├── diagrama_atividades.md
│   │   └── uml_diagrama_atividades.md
│   └── diagrama-de-classes/
│       ├── diagrama-de-classes.md
│       └── uml-diagrama-de-classes.md
└── images/                                     # Diagramas e visualizações
    ├── arquitetura.jpg
    ├── diagrama-de-classe-*.png
    ├── diagrama-de-caso-de-uso-geral.png
    └── diagramas_de_atividades/
```

---

## Documentação Disponível

### Principais Documentos

1. **[Documento de Visão do Produto (DVP)](DVP.md)** - Versão 1.0 (30/11/2024)
   - Propósito e escopo do produto
   - Stakeholders e usuários
   - Características de alto nível
   - Restrições e limitações

2. **[Requisitos Funcionais e Não-Funcionais](requisitos-funcionais-e-nao-funcionais.md)** - Versão 1.0 (16/01/2025)
   - 6 módulos de requisitos funcionais
   - Requisitos não-funcionais por categoria
   - Priorização usando matriz GUT

3. **[Diagramas UML](specs/)**
   - Casos de Uso
   - Diagrama de Classes
   - Diagramas de Atividades

### Requisitos por Módulo

| Módulo | Descrição | Requisitos |
|--------|-----------|------------|
| **Módulo 1** | Administrador da Comunidade | RF001-RF005 |
| **Módulo 2** | Membro da Comunidade | RF200-RF206 |
| **Módulo 3** | Visitante | RF300 |
| **Módulo 4** | Patrocinadores/Parceiros | RF400-RF401 |
| **Módulo 5** | Administrador do Sistema | RF500-RF503 |
| **Módulo 6** | Usuário Comum | RF600-RF607 |

---

## Requisitos Não-Funcionais

| Categoria | Descrição | IDs |
|-----------|-----------|-----|
| **Disponibilidade** | Sistema 24/7/365 com escalabilidade dinâmica | RNF001-RNF004 |
| **Privacidade e Segurança** | Criptografia, LGPD, proteção de dados | RNF200-RNF202 |
| **Usabilidade** | Acessibilidade e facilidade de uso | RNF300-RNF301 |
| **Suportabilidade** | Multiplataforma (Web, Android, iOS) | RNF400-RNF401 |
| **Interoperabilidade** | Integração com APIs externas | RNF500 |
| **Manutenibilidade** | Facilidade de atualização e manutenção | RNF600-RNF602 |
| **Desempenho** | Tempo de resposta máximo de 5 segundos | RNF700 |
| **Implementação** | APIs RESTful para integração | RNF800 |

---

## Contexto Acadêmico

### Instituição
**Instituto Federal da Paraíba (IFPB) - Campus João Pessoa**
Curso: Sistemas para Internet
Disciplina: Análise e Desenvolvimento de Projetos
Período: 2024.2

### Objetivos de Aprendizagem

Este projeto teve como objetivos pedagógicos:

- Aplicar conceitos de engenharia de software
- Realizar levantamento e especificação de requisitos
- Desenvolver documentação técnica completa
- Criar diagramas UML (Casos de Uso, Classes, Atividades)
- Aplicar metodologias de priorização (Matriz GUT)
- Trabalhar em equipe seguindo boas práticas de versionamento
- Considerar aspectos de acessibilidade, segurança e privacidade (LGPD)
