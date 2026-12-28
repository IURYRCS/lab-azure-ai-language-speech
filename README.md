# Lab Azure AI — Language Studio & Speech Studio

Este repositório documenta minha experiência prática com os serviços **Azure AI Language** e **Azure AI Speech** usando os ambientes **Language Studio** e **Speech Studio** durante o lab da Digital Innovation One (DIO).

## Objetivo

Explorar o que os serviços de IA do Azure oferecem para processamento de **linguagem natural (NLP)** e **fala**, testando recursos no-code pelos estúdios web, entendendo quais problemas cada funcionalidade resolve e registrando insights para uso futuro em projetos reais.

## Serviços Explorados

### Azure AI Language
Serviço gerenciado para compreensão de **texto não estruturado**. Reúne vários recursos de NLP sob o mesmo recurso do Azure:

- **Análise de Sentimento e Mineração de Opinião** — classifica o texto como *positive*, *negative*, *neutral* ou *mixed*, com pontuação de confiança por sentença.
- **Extração de Frases-Chave (Key Phrase Extraction)** — identifica os principais conceitos em um texto, retornando uma lista.
- **Detecção de Idioma** — reconhece automaticamente o idioma predominante de um documento.
- **Reconhecimento de Entidades Nomeadas (NER)** — identifica pessoas, locais, organizações, datas, quantidades, etc.
- **Vinculação de Entidades** — associa entidades encontradas a verbetes da Wikipédia para remover ambiguidade.
- **PII Detection** — detecta e redige informações sensíveis (CPF, cartão, e-mail).
- **Summarization** — gera resumos extrativos ou abstrativos de documentos e conversas.
- **Question Answering** — cria base de conhecimento para chatbots a partir de perguntas e respostas.
- **Conversational Language Understanding (CLU)** — compreende intenções e entidades em frases do usuário (substituto do antigo LUIS).

> **Observação importante**: *Conversão de texto em fala* **não** faz parte do Azure AI Language — esse recurso pertence ao Azure AI Speech.

### Azure AI Speech
Serviço gerenciado para processamento de voz:

- **Speech to Text** — transcrição de áudio em texto em tempo real ou em lote.
- **Text to Speech** — síntese de voz neural com dezenas de idiomas e vozes.
- **Speech Translation** — tradução de fala em tempo real.
- **Speaker Recognition** — identificação ou verificação de locutor pela voz.
- **Custom Speech** e **Custom Voice** — treinamento de modelos personalizados para vocabulário técnico ou vozes de marca.

## Ambientes de Teste

- **Language Studio:** https://language.cognitive.azure.com
- **Speech Studio:** https://speech.microsoft.com

Ambos permitem testar as capacidades dos serviços no navegador, sem escrever código, antes de integrar em uma aplicação.

## Passo a Passo Realizado

### 1. Criação dos Recursos no Portal do Azure
- **Grupo de Recursos:** `rg-lab-ai`
- **Recurso de Linguagem (Language):** nome `lang-lab-dio`, região `East US`, camada gratuita `F0`
- **Recurso de Fala (Speech):** nome `speech-lab-dio`, região `East US`, camada gratuita `F0`

### 2. Language Studio — Exercícios Executados

**Análise de Sentimento**
- Entrada: *"Adorei o atendimento, foi rápido e cordial. Mas o produto chegou com um pequeno defeito."*
- Saída observada: sentimento geral `mixed`, com sentenças classificadas separadamente (`positive` e `negative`), mineração de opiniões associando *"atendimento"* a `positive` e *"produto"* a `negative`.

**Extração de Frases-Chave**
- Entrada: um parágrafo sobre computação em nuvem.
- Saída: lista das principais frases-chave como `escalabilidade`, `pagamento por consumo`, `nuvem pública`.

**Detecção de Idioma**
- Entradas misturando português, inglês e espanhol foram classificadas corretamente, com `confidenceScore` próximo de 1.0.

**Reconhecimento de Entidades (NER)**
- Entrada: *"Em março de 2023, Satya Nadella anunciou um investimento da Microsoft em Nova Iorque."*
- Entidades detectadas: `Satya Nadella` (Person), `Microsoft` (Organization), `Nova Iorque` (Location), `março de 2023` (DateTime).

**Question Answering**
- Criada uma base de conhecimento a partir de perguntas e respostas sobre o curso.
- Testado o projeto no **Test** do Language Studio — respostas corretas para perguntas parafraseadas, graças à compreensão semântica.

### 3. Speech Studio — Exercícios Executados

**Fala para Texto (Speech to Text)**
- Gravação de uma frase curta em português via microfone do navegador.
- Transcrição exibida em tempo real com alta acurácia.

**Texto para Fala (Text to Speech)**
- Entrada: *"Olá, este é um teste de síntese de voz do Azure AI Speech."*
- Testadas vozes neurais `pt-BR-FranciscaNeural` e `pt-BR-AntonioNeural`.
- Download do áudio em `.wav` para uso posterior.

**Tradução de Fala**
- Entrada em português foi traduzida em tempo real para inglês e espanhol com saída em áudio e texto.

### 4. Limpeza
- Exclusão do Grupo de Recursos `rg-lab-ai` para remover todos os recursos e evitar cobranças.

## Insights e Boas Práticas

- **Camada gratuita (`F0`) é suficiente para labs** — ambos os serviços oferecem cota diária gratuita, excelente para aprendizado e provas de conceito.
- Use um **único recurso multi-serviço (Azure AI Services)** se você for integrar vários serviços cognitivos — simplifica o faturamento e a autenticação.
- Para **Question Answering**, importe arquivos FAQ ou URLs públicas como base de conhecimento — o próprio Language Studio sugere pares de perguntas e respostas.
- **Sempre teste no estúdio antes de codificar** — acelera o descobrimento de limitações e ajusta expectativas.
- **Privacidade**: use **PII Detection** antes de armazenar transcrições de conversas com clientes.
- Em produção, prefira **SDKs oficiais** (Python, .NET, Node.js, Java) em vez de chamadas REST diretas — tratam retries, telemetria e estruturas de dados tipadas.

## Casos de Uso Reais

| Serviço/Recurso | Aplicação de Negócio |
|---|---|
| Análise de Sentimento | Monitoramento de redes sociais e CSAT automático |
| Key Phrase Extraction | Roteamento inteligente de tickets de suporte |
| Question Answering | Chatbots de FAQ e atendimento 24/7 |
| Speech to Text | Transcrição de call center e geração de atas de reunião |
| Text to Speech | Acessibilidade e audiobooks dinâmicos |
| Speech Translation | Legendagem em tempo real em eventos multilíngues |

## Estrutura do Repositório

```
lab-azure-ai-language-speech/
├── README.md
└── images/   # capturas de tela (opcional)
```

## Referências

- [Language Studio](https://language.cognitive.azure.com)
- [Speech Studio](https://speech.microsoft.com)
- [Explore Speech Studio — Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/recognize-synthesize-speech/)
- [Analyze text with Language Studio — Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/analyze-text-ai-language/)
- [Azure AI Language — documentação](https://learn.microsoft.com/pt-br/azure/ai-services/language-service/)
- [Azure AI Speech — documentação](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/)

---

**Autor:** Iury Rodrigues Correia de Siqueira — [@IURYRCS](https://github.com/IURYRCS)
