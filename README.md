<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:1e90ff,100:00bfbf&height=200&section=header&text=Wilson%20Yuri%20Alves&fontSize=48&fontColor=ffffff&fontAlignY=36" />

<p align="center">
  <a href="https://github.com/yuri-alves">
    <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=900&color=1E90FF&center=true&vCenter=true&width=640&lines=Transformo+processo+manual+em+sistema+que+roda+sozinho;Bots+de+IA+com+RAG+no+Telegram+(n8n+%2B+Ollama+%2B+Qdrant);Do+Access%2FVBA+legado+para+.NET+moderno;Dados+%2B+neg%C3%B3cio+%2B+tecnologia" alt="typing" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white" />
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram_Bots-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,30:00bfbf,70:1e90ff,100:0f2027&height=3" />

## Quem sou eu

Trabalho no time de **TI** de uma organização do terceiro setor, onde cuido de **sistemas internos, infraestrutura e automação**. Na prática: pego um processo manual e repetitivo, entendo como ele funciona de verdade e transformo em algo que roda sozinho, com controle e sem dor de cabeça.

Hoje meu tempo se divide em três frentes:

| Frente | O que eu faço |
|---|---|
| **IA aplicada** | Chatbots com RAG no Telegram, rodando em infraestrutura própria |
| **Modernização** | Migração de sistemas legados Access/VBA para uma stack web em .NET |
| **Dados & BI** | Modelagem, SQL e dashboards para apoiar decisão |

<p align="center">
  <img src="https://img.shields.io/badge/CERTIFICA%C3%87%C3%83O-ITIL%20V4%20Foundation-1e90ff?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FORMA%C3%87%C3%83O-Bacharel%20em%20Sistemas%20de%20Informa%C3%A7%C3%A3o-00bfbf?style=for-the-badge" />
  <img src="https://img.shields.io/badge/INSTITUI%C3%87%C3%83O-UNIVERSO-0f2027?style=for-the-badge" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,30:00bfbf,70:1e90ff,100:0f2027&height=3" />

## IA, Bots & Automação

O projeto que mais me empolga hoje: **chatbots internos com IA que respondem em cima dos documentos da própria empresa**, direto no Telegram.

### Bot Elza: assistente interno de suporte

Atende colaboradores com base em políticas, guias e procedimentos internos (senhas, OneDrive/Teams, LGPD, diretrizes de uso de IA, RH e mais). Começou só para TI e está sendo expandida para a organização inteira.

<p align="center">
  <img src="assets/elza-fluxo.svg" alt="Fluxo de uma pergunta na Elza" width="100%" />
</p>

| Camada | Tecnologia |
|---|---|
| Orquestração | **n8n** (Docker) |
| Embeddings | **Ollama** local (`nomic-embed-text`, 768 dimensões) |
| Banco vetorial | **Qdrant** |
| LLM | **Groq Cloud** (Llama 3.1). Migrei do Ollama local quando a inferência em CPU ficou lenta demais |
| Canal | **Telegram Bot API** com túnel **ngrok** e domínio fixo |
| Infra | **Docker Compose**, WSL2, Windows Server |

**Funcionalidades e decisões**

- Ingestão de PDFs na base de conhecimento por workflow n8n (chunking, embeddings e Qdrant)
- RAG de ponta a ponta: a resposta sai dos documentos reais, não da imaginação do modelo
- Tratamento de Markdown para o Telegram não quebrar com a formatação do LLM
- Orienta o usuário a abrir chamado no helpdesk quando o problema foge da base
- Comandos como `/links` (formulários e vídeos de onboarding) e `/documentos` (download de arquivos)
- Controle de acesso por usuário do Telegram (painel de aprovação em desenho)
- Migração de embeddings de API externa (Gemini) para 100% local com Ollama: sem cota, sem custo por token, dados dentro de casa
- Migração do bot do PC de desenvolvimento para servidor dedicado (Docker Compose, volumes persistentes, entrypoint customizado para patch de dependência)

### Bot Internacional: irmão bilíngue (EN/ES)

Segundo bot na mesma arquitetura, reaproveitando a infra da Elza. Muda só o workflow, o token e a collection no Qdrant.

<p align="center">
  <img src="assets/infra-bots.svg" alt="Infraestrutura compartilhada entre os bots" width="100%" />
</p>

- Responde em **inglês ou espanhol** conforme o idioma do usuário
- Resumo de **atas de reunião por data**, com opção de baixar o original
- Devolve os **arquivos originais** relacionados à pergunta

### Automação de e-mail corporativo

- Executável em **Python** que dispara e-mails com **anexo (PDF)** a partir dos sistemas em VBA
- Integrado a fluxos de **aprovação** (gera o relatório em PDF e notifica contabilidade, RH e aprovador) e de **análise contábil em lote** (aprovar ou devolver lote com notificação ao analista)
- Validação para **nunca enviar e-mail sem anexo** e tratamento de falhas de envio

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,30:00bfbf,70:1e90ff,100:0f2027&height=3" />

## Sistemas Corporativos

### Migração Access/VBA para .NET

Modernizando aplicações legadas (jurídico, portfólio, RH) para uma stack web, sem perder o que já funciona.

<p align="center">
  <img src="assets/migracao.svg" alt="Migração de Access/VBA para .NET" width="100%" />
</p>

- **ASP.NET Core (C#)**, HTML/CSS e **SQL Server**
- Autenticação sobre a base de usuários existente

### Sustentação e evolução de sistemas VBA em produção

Enquanto a migração avança, os sistemas atuais continuam evoluindo:

| Sistema | O que foi feito |
|---|---|
| **Gestão Financeira / Contábil** | Análise e aprovação de lotes, regras de débito/crédito automatizadas, acesso somente leitura por perfil |
| **Integração Dynamics 365** | Exportação de diário contábil via Excel (view SQL, formatação de contas, zeros à esquerda, ordenação, validações) |
| **Orçamento de RH** | Cálculo de triênios, eventos, financeiro e análise de disparidades salariais |
| **Azure SQL** | Migração entre servidores, ODBC Driver 17 para 18, DSN no Terminal Server e relink de tabelas via VBA |
| **Deploy em Terminal Server** | Script `.bat` que distribui a cópia local do aplicativo para cada usuário |

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,30:00bfbf,70:1e90ff,100:0f2027&height=3" />

## Stack

<table>
<tr>
<td valign="top" width="33%">

**Backend & Automação**

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-867DB1?style=flat-square&logo=microsoft&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

</td>
<td valign="top" width="33%">

**IA & Infra**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![WSL](https://img.shields.io/badge/WSL2-0078D4?style=flat-square&logo=windows-terminal&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)

</td>
<td valign="top" width="33%">

**Dados & BI**

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_SQL-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=power-bi&logoColor=black)
![Access](https://img.shields.io/badge/Access-A4373A?style=flat-square&logo=microsoft-access&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=flat-square&logo=mysql&logoColor=white)

</td>
</tr>
</table>

**Web:** ![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,30:00bfbf,70:1e90ff,100:0f2027&height=3" />

## Como eu trabalho

- **Resolver o problema real**, não só entregar a feature
- **Falar a língua do negócio** e a da tecnologia, e traduzir entre as duas
- **Segurança e LGPD** desde o desenho, não como remendo no final
- **Infra simples e replicável**: o que eu monto num bot, consigo clonar para o próximo em minutos
- **Documentar e padronizar** para o time conseguir manter depois

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,30:00bfbf,70:1e90ff,100:0f2027&height=3" />

## Vamos conversar?

Se o assunto é **IA com RAG, automação com n8n, modernização de legado ou BI**, bora trocar ideia.

<p>
  <a href="https://www.linkedin.com/in/wilson-alves-47580323a/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:yuri.tinocoalves13@hotmail.com">
    <img src="https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white"/>
  </a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1e90ff,100:00bfbf&height=100&section=footer" />
