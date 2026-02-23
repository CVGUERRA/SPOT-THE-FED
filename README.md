
<p align="center">
<a href="https://x.com/i/communities/2025393333086916724">
  <img align="center" src="https://i.postimg.cc/FzkGjDyh/Design-sem-nome-(3).png" width="40%" />
</a>
</p>

<h4 align="center">OSINT (Open-source intelligence)</h4>

<p align="center">
<a href="https://github.com/CVGUERRA/SPOT-THE-FED/blob/main/LICENSE"><img src="https://img.shields.io/github/license/CVGUERRA/SPOT-THE-FED?color=blue" alt="License"></a>
<a href="https://github.com/CVGUERRA/SPOT-THE-FED/graphs/contributors"><img src="https://img.shields.io/github/contributors-anon/CVGUERRA/SPOT-THE-FED" alt="Contributors"></a>
<a href="https://github.com/CVGUERRA/SPOT-THE-FED/issues"><img src="https://img.shields.io/github/issues-raw/CVGUERRA/SPOT-THE-FED" alt="Issues"></a>
<a href="https://github.com/CVGUERRA/SPOT-THE-FED/discussions"><img src="https://img.shields.io/github/discussions/CVGUERRA/SPOT-THE-FED" alt="Discussions"></a>
<a href="https://github.com/CVGUERRA/SPOT-THE-FED/network/members"><img src="https://img.shields.io/github/forks/CVGUERRA/SPOT-THE-FED" alt="Forks"></a>
<img src="https://img.shields.io/github/stars/CVGUERRA/SPOT-THE-FED.svg?style=social" title="Stars" alt="Stars" /> 
</p>

# Introdução

O projeto **SPOT THE FED** nasceu para proteger comunidades reais que estão crescendo rápido.<br>
É minha pequena forma de ajudar o projeto BRAZIL ACC.


Seu objetivo é te dar o poder de identificar e remover:

- Bots de IA que floodam replies  
- Contas falsas que fingem apoiar a causa só pra causar discórdia  
- Infiltradores (“feds”) que tentam sabotar o movimento de dentro  

Tudo open-source, prático e focado em **ação rápida** — sem depender de APIs pagas ou ferramentas complicadas.

> “Se parece com fed, tem bico de fed… então provavelmente é um pato.”  

Happy spotting!

---

### 🚀 Navegação Rápida

<div align="center">

<a href="#coleta"><img src="https://img.shields.io/badge/📥_1._Coleta_de_Dados_&_Scraping-1E88E5?style=for-the-badge&logo=download&logoColor=white" alt="Coleta"></a>
&nbsp;&nbsp;&nbsp;
<a href="#deteccao"><img src="https://img.shields.io/badge/🤖_2._Detecção_de_Bots-FF5252?style=for-the-badge&logo=shield&logoColor=white" alt="Detecção"></a>
&nbsp;&nbsp;&nbsp;
<a href="#extensoes"><img src="https://img.shields.io/badge/🧹_3._Extensões_Navegador-4CAF50?style=for-the-badge&logo=chrome&logoColor=white" alt="Extensões"></a>
&nbsp;&nbsp;&nbsp;
<a href="#busca"><img src="https://img.shields.io/badge/🔍_4._Busca_&_Monitoramento-FFB300?style=for-the-badge&logo=search&logoColor=black" alt="Busca"></a>

</div>

## ⚠️ Avisos Legais e Éticos

> **ATENÇÃO**: Este repositório contém apenas fontes de informação PÚBLICAS e LEGAIS. O uso inadequado das informações aqui contidas é de responsabilidade exclusiva do usuário.

### 🔒 LGPD - Lei Geral de Proteção de Dados
> Todas as consultas devem respeitar a **Lei nº 13.709/2018 (LGPD)**. O tratamento de dados pessoais deve ter base legal e finalidade legítima.


> **⚖️ Base Legal**: Lei nº 13.709/2018 (LGPD) | Lei nº 12.965/2014 (Marco Civil) | Lei nº 12.527/2011 (LAI)

<details>
<summary>✅ Boas Práticas:</summary>

- Utilizar apenas fontes públicas oficiais
- Respeitar a privacidade e dignidade das pessoas
- Documentar fontes e metodologia utilizada
- Ter propósito legítimo (jornalismo, pesquisa, segurança, compliance)
- Não compartilhar dados sensíveis publicamente

</details>

<details>
<summary>❌ Práticas Proibidas:</summary>

- Engenharia social ou invasão de sistemas
- Perseguição (stalking) ou assédio
- Uso para discriminação ou preconceito
- Comercialização não autorizada de dados
- Violação de sigilo profissional

</details>

---

## 🛡️ Ferramentas Twitter/X

Ferramentas selecionadas para proteger sua comunidade contra bots, contas falsas e infiltradores que tentam causar discórdia ou sabotagem.

### <a id="coleta"></a>1. Coleta de Dados & Scraping

- **[twscrape](https://github.com/vladkens/twscrape)** — Scraper Python mais atualizado e ativo (2025) com suporte a login. Extrai seguidores, seguindo, tweets, likes e buscas sem API oficial. Ideal para exportar sua lista completa de seguidores + metadados (idade da conta, volume de posts) toda semana e detectar influxo de fakes.
- **[twint](https://github.com/twintproject/twint)** — Scraper clássico sem API para tweets, seguidores, likes e menções. Ótimo para análise histórica de contas suspeitas.
- **[SocialData](https://socialdata.tools/)** — API não oficial que permite scraping de tweets, perfis, listas e Spaces sem usar a API do Twitter.
- **[ExportData](https://www.exportdata.io/)** — Exporta dados históricos de tweets, seguidores, seguindo e tendências.
- **[Nitter](https://github.com/zedeus/nitter/)** — Front-end alternativo do Twitter (útil para navegar e fazer scraping leve sem login).

### <a id="deteccao"></a>2. Detecção de Bots e Contas Falsas

- **[Botometer](https://botometer.osome.iu.edu/)** — Ferramenta oficial mais precisa para calcular probabilidade de uma conta ser bot (pontuação 0-5).
- **[AccountAnalysis](https://accountanalysis.app/)** — Análise detalhada de autenticidade, comportamento e sinais de contas falsas.
- **[twitter-bot-detector](https://github.com/aross2010/twitter-bot-detector)** — Modelo de Machine Learning (Random Forest) pronto + interface web. Treinado no dataset TwiBot-22. Basta colocar o @ e recebe a % de chance de ser bot.
- **[Twitter-Bot-Detection](https://github.com/rrsr28/Twitter-Bot-Detection)** — Classificador ML rápido (com LSH) baseado em ratio seguidores/seguindo, verificação, localização e padrões de tweets. Perfeito para análise em massa.
- **[TWITTER-FAKE-ACCOUNT-DETECTION](https://github.com/DIVYAMPARHWAL/TWITTER-FAKE-ACCOUNT-DETECTION)** — Projeto completo de detecção de contas falsas com datasets e scripts inclusos. Fácil de adaptar para sua comunidade.
- **[twitter-bot-detection (XGBoost)](https://github.com/scrapfishies/twitter-bot-detection)** — Modelo avançado com XGBoost e demo web para testar rapidamente.

### <a id="extensoes"></a>3. Extensões do Navegador para Limpeza Rápida

- **[x-bot-cleaner](https://github.com/iuzn/x-bot-cleaner)** — Extensão Chrome que permite marcar seguidores como “Bot” ou “Real” com um clique na própria página do X. Salva suas marcações localmente.
- **[x-bot-sweeper](https://github.com/sleeyax/x-bot-sweeper)** — Extensão semi-automática para identificar e bloquear bots/fakes diretamente no X.

### <a id="busca"></a>4. Busca Avançada, Monitoramento e Análise de Perfis

- **[Twitter Advanced Search](https://twitter.com/search-advanced)** — Busca oficial com filtros avançados (data, engajamento, frases exatas, etc) para encontrar padrões de sabotagem.
- **[Twitter Search Engine (Google CSE)](https://cse.google.com/cse?cx=5857bab69c8b8e37e)** — Motor de busca personalizado do Google focado apenas no Twitter.
- **[Foller.me](https://foller.me/)** — Análise completa de qualquer perfil (bio, atividade, hashtags mais usadas, etc).
- **[Twitonomy](https://www.twitonomy.com/)** — Estatísticas detalhadas de contas, tweets e engajamento.
- **[Socialbearing](https://socialbearing.com/)** — Insights e analytics de tweets e timelines.
- **[Tweet Binder](https://www.tweetbinder.com/)** — Analytics gratuito de até 200 posts de uma hashtag nos últimos 7 dias.
- **[MyTweetAlerts](https://www.mytweetalerts.com/)** — Cria alertas por e-mail automáticos para palavras-chave ou contas específicas.
- **[BirdHunt](https://birdhunt.co/)** — Mostra todos os tweets dentro de uma localização geográfica escolhida.
- **[geosocial footprint](http://geosocialfootprint.com/)** — Analisa a “pegada geossocial” deixada por usuários (GPS, check-ins, localização no perfil).
- **[TweetDeck](https://tweetdeck.twitter.com/)** — Dashboard oficial para monitorar menções, replies e palavras-chave em tempo real (essencial para ver discórdia sendo plantada).
- **[TweeterID](https://tweeterid.com/)** — Converte entre username e ID do Twitter (útil para rastrear contas antigas).
- **[Thread Reader](https://threadreaderapp.com/)** — Lê e formata threads inteiras facilmente (bom para analisar campanhas coordenadas).