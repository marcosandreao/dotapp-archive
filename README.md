# DotApp: código aberto de um app de Dota que passou de 500 mil instalações

<p align="center">
  <img src="imagens/Icon.png" alt="Ícone do DotApp" width="140">
</p>

O **DotApp** foi um aplicativo Android criado para ajudar jogadores de DotA a consultar heróis, itens, builds e informações do mapa diretamente pelo celular. O app ficou disponível na Google Play por alguns anos e chegou a aparecer em páginas públicas de acompanhamento com mais de **500 mil instalações**.

Este repositório reúne o código que sobrou dessa história:

- **Dotapp**: o aplicativo Android.
- **Dotapp-tools**: as ferramentas usadas para extrair, converter e preparar os dados do mapa/conteúdo do DotA para o app.

O projeto não está mais publicado na Google Play porque o perfil de desenvolvedor foi removido pela plataforma. Como as alterações feitas no app não seriam mais publicadas pela conta original, a decisão aqui foi preservar o projeto e liberar o código como registro técnico e histórico.

## Links dos repositórios

- Dotapp: <https://gitlab.com/marcosandreao/Dotapp>
- Dotapp-tools: <https://gitlab.com/marcosandreao/Dotapp-tools>

Este README também pode ser publicado em um repositório no GitHub como página de apresentação do projeto, apontando para os repositórios originais no GitLab.

## O que era o DotApp

O **DotApp** era um app Android nativo para consulta de informações de DotA. Ele foi feito em Java, usando o Android SDK da época, com dados locais e integração com Firebase/AdMob.

Pelo código preservado, a última versão do app era:

- pacote Android: `br.com.uarini.dotaapp`
- versão: `2.2`
- versionCode: `14`
- mapa/conteúdo principal: `6.83`
- suporte a Android antigo, a partir de API 9

Entre as funcionalidades do app estavam:

- consulta de heróis;
- consulta de itens;
- busca por heróis e itens;
- detalhes de skills;
- ordem sugerida de skills;
- builds por herói;
- criação e edição de builds próprias;
- itens necessários para montar itens maiores;
- vantagens e desvantagens entre heróis;
- conteúdo traduzido em diferentes idiomas, incluindo português, espanhol, russo e filipino.

Em termos simples: o DotApp era um guia de bolso para jogadores de DotA, feito para responder perguntas comuns durante ou antes de uma partida, como qual item comprar, onde encontrar um item, quais itens combinavam com um herói e qual sequência de skills seguir.

## Screenshots

Algumas telas preservadas da versão publicada do app:

<p align="center">
  <img src="imagens/screenshot_01.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_02.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_03.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_04.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_05.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_06.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_07.png" alt="Screenshot do DotApp" width="180">
  <img src="imagens/screenshot_08.png" alt="Screenshot do DotApp" width="180">
</p>

## O que é o Dotapp-tools

O **Dotapp-tools** era o conjunto de ferramentas usado para alimentar o app com dados.

Ele inclui código Java, bases SQLite, scripts SQL e recursos auxiliares para:

- extrair dados de heróis, itens e skills;
- converter informações do mapa para estruturas usadas pelo app;
- gerar e atualizar bancos SQLite;
- importar dados de arquivos e páginas externas;
- validar dados extraídos;
- traduzir ou complementar conteúdo em outros idiomas;
- preparar assets e recursos usados pelo aplicativo Android;
- exportar ou sincronizar parte dos dados para Firebase.

Houve uma tentativa separada de criar/publicar um site em Laravel para o projeto, mas ela não foi adiante e foi removida para manter este histórico focado no app Android e nas ferramentas reais de geração dos dados.

## Números públicos encontrados

Como o app não está mais acessível diretamente pela conta original da Google Play, estes números não devem ser tratados como exportação oficial do Play Console. Eles vêm de páginas públicas indexadas que preservaram metadados do app.

Fontes encontradas:

- AppBrain: <https://www.appbrain.com/app/dotapp/br.com.uarini.dotaapp>
- AndroidRank: <https://www.androidrank.org/application/dotapp/br.com.uarini.dotaapp>
- APKPure: <https://apkpure.com/dotapp/br.com.uarini.dotaapp>
- APKPure, página de download da versão 2.2: <https://apkpure.com/dotapp/br.com.uarini.dotaapp/download>

Dados preservados nessas páginas:

- mais de **500.000 instalações**;
- estimativa pública de cerca de **710 mil downloads** no AppBrain;
- nota por volta de **4.18 a 4.21**;
- aproximadamente **8,8 mil avaliações**;
- última versão pública: **2.2**;
- última atualização pública: **1 de dezembro de 2016**;
- tamanho aproximado do APK: **11,4 MB**;
- classificação indicativa: **Everyone**;
- categoria listada: **Arcade/Game Arcade**;
- desenvolvedor listado: **Uarini Studios**.

O AndroidRank também preserva alguns marcos históricos de instalação:

- **10.000 instalações** em 11/04/2013;
- **50.000 instalações** em 17/10/2013;
- **100.000 instalações** em 21/10/2014;
- **500.000 instalações** em 10/04/2017.

## Por que liberar o código

O DotApp foi um projeto independente que conseguiu alcançar muitos jogadores mesmo sendo simples, feito com ferramentas disponíveis na época e mantido em torno de uma comunidade específica.

Liberar o código agora tem alguns objetivos:

- preservar a memória técnica do projeto;
- mostrar como o app Android era estruturado;
- mostrar como os dados do mapa eram extraídos e transformados;
- deixar disponível um exemplo real de app mobile antigo que teve uso expressivo;
- permitir que outras pessoas estudem, reaproveitem ideias ou simplesmente conheçam a história do projeto.

Este código reflete escolhas, bibliotecas e APIs de sua época. Ele não deve ser visto como um template moderno de Android, mas como um registro real de um app que saiu do desenvolvimento individual para centenas de milhares de instalações.

## Observação sobre a Google Play

O app foi removido junto com o perfil de desenvolvedor, e as mudanças feitas na conta original não seriam mais publicadas. Por isso, este repositório não tenta substituir a página da loja nem fingir que os dados públicos são relatórios oficiais.

Caso algum dia apareçam exports antigos do Play Console, e-mails de relatórios, screenshots da loja ou dados de Analytics/AdMob/Firebase, eles podem complementar esta história com métricas oficiais.
