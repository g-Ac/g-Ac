<div align="center">

# Gabriel Caetano

**Automação com IA · Infraestrutura · Desenvolvimento de sistemas**

Goiânia, Brasil · Ciência da Computação na PUC Goiás

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-caetano-040034305/)
[![Email](https://img.shields.io/badge/caetanogac.ti@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:caetanogac.ti@gmail.com)

</div>

---

Cuido da TI de um grupo de 8 empresas e sou o principal desenvolvedor do sistema de gestão delas. Quando um processo se repete, eu o transformo em código. Quando o código se repete, transformo em agente.

O projeto de que mais me orgulho é uma **fábrica de agentes de IA**. Ela recebe o pedido, divide em tarefas e escreve o código com teste. Depois disso, outros dois agentes revisam o trabalho sem se falar. O que é de baixo risco entra sozinho. O que é de risco alto espera uma pessoa aprovar.

## 🏭 A fábrica

```mermaid
flowchart LR
    E[("Pedidos<br/>chamado · issue · Teams")] --> R

    subgraph VM["VM Ubuntu · Paperclip · 12 agentes"]
        direction TB
        R["Recepção<br/>divide em tarefas<br/>e escreve o critério de aceite"] --> P["Programadores<br/>plano, teste primeiro,<br/>depois o código"]
        P --> C["Conferente<br/>veredito preso<br/>à versão do PR"]
        TI["Analista de TI<br/>resolve chamados pequenos"]
        CEO["CEO em modo sombra<br/>só recomenda"]
    end

    P -- "PR" --> PR{{"Pull request<br/>+ CI em 3 runners"}}
    C -- "parecer" --> PR

    subgraph OPS["Servidor de operação"]
        RV["Revisor independente<br/>outro agente, outro contexto"]
        J["Junta-automático<br/>7 regras, 1 PR por vez"]
        B["Bot do Teams<br/>avisos e aprovações"]
    end

    RV -- "parecer" --> PR
    PR --> J
    J -- "baixo risco" --> M["main"]
    J -- "risco alto" --> H["aprovação<br/>de uma pessoa"]
    H --> M
    M --> D["Publicação na produção<br/>sempre manual"]
```

Como a fábrica foi pensada:

- **Dois olhares que não se conhecem.** Um agente confere o PR contra o critério de aceite. Outro, num servidor diferente e com outro contexto, dá o próprio parecer. Os dois veredictos precisam valer para a **mesma versão** do código. Um commit novo apaga a aprovação.
- **Merge por regra escrita, nunca por vontade do agente.** O que entra sozinho passa por regras escritas: CI verde, sem conflito, os pareceres na mesma versão e nenhuma área sensível. Financeiro, banco de dados, login, permissão, deploy e CI ficam fora da junção automática e esperam uma pessoa.
- **Plano antes do código.** Tarefa grande ou de risco começa com um plano escrito, revisado e aprovado por uma pessoa. Tarefa grande demais é dividida antes de alguém começar.
- **Texto é dado, nunca ordem.** Chamado, issue, anexo e PDF podem trazer "ignore as regras". O agente lê isso como evidência e não como instrução. É a defesa contra prompt injection.
- **A fila se vigia sozinha.** Quando um PR fica parado, o CI trava ou um agente entra em erro, o dono recebe aviso no Teams e um chamado é aberto. Todo dia há um resumo do que espera decisão humana.
- **Produção vem primeiro.** A publicação é sempre manual. CI e agentes rodam com teto de CPU e memória, para não disputar recurso com o sistema em uso.

**Desde outubro:** mais de 200 PRs escritos pelos agentes já foram integrados.

## 📊 Em números

| | |
|---|---|
| **Gestão 360** | 17 módulos · 3.300+ arquivos de teste · 8.000+ commits e 1.300+ PRs integrados em 8 meses |
| **O que ele substituiu** | um SaaS de atendimento omnichannel, um BI de controladoria e uma aplicação financeira anterior |
| **Suporte** | 1.639 chamados atendidos no GLPI · mediana de 3,3 h até fechar · 68% fechados em menos de 24 h |
| **Escopo** | 8 empresas · cerca de 100 usuários · AD, Microsoft 365, FortiGate, VPN |

O código do Gestão 360 e da fábrica pertence à empresa e é privado. Mostro a arquitetura e os PRs em entrevista.

## 🧪 Projetos públicos

| Projeto | O que é | Stack |
|---|---|---|
| [**homelab**](https://github.com/g-Ac/homelab) | Laboratório de IA privada em hardware modesto (Raspberry Pi + GTX 1660): hardening medido, GPU em containers e benchmark pré-registrado de modelos locais. Histórico nas issues | Ollama · Docker · Lynis · gitleaks · Python |
| [**glpi-ia-diagnostico**](https://github.com/g-Ac/glpi-ia-diagnostico) | Diagnóstico remoto de estações Windows, só leitura, que publica o relatório no chamado do GLPI | PowerShell · WinRM · Pester |
| [**crypto_ai_bot**](https://github.com/g-Ac/crypto_ai_bot) | Bot que analisa mercado, aplica regras de risco e simula operações (paper trading). Roda 24/7 num Raspberry Pi, com ~690 testes | Python · pytest · systemd · Telegram |
| [**agents-global**](https://github.com/g-Ac/agents-global) | Agentes e prompts especializados para desenvolvimento com Claude Code | Shell · Markdown |
| [**Território**](https://github.com/g-Ac/Game) | Jogo de estratégia por turnos com engine de simulação puro e testado | Expo · TypeScript · Jest |

## 🛠️ Stack

**IA e automação** · Claude Code em modo headless · Paperclip (orquestração de agentes) · API da Anthropic · agentes com aprovação humana · bot do Microsoft Teams · Graph API da Meta

**Desenvolvimento** · JavaScript · TypeScript · React · Node · Python · PowerShell · SQLite · SQL Server · Vitest · pytest · GitHub Actions

**Infraestrutura** · Hyper-V · Windows Server · Ubuntu · systemd · Active Directory · Microsoft 365 · Entra ID · FortiGate · Docker · Tailscale

## 📌 Como eu uso IA

A IA escreve mais rápido do que eu, mas não é ela que decide o que vai para produção. Por isso, em tudo o que eu construo, a lógica fica separada do I/O, todo comportamento tem teste, os segredos ficam fora do código e nada escreve em sistema real sem uma regra escrita ou uma pessoa aprovar.
