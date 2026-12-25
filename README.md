<p align="center"><img src="imagens/banner.svg" alt="CSC Explorer: FPS nos jogos, teclado, mouse e headset em um lugar só" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows%2011-64%20bits-7A3FFF?style=for-the-badge" alt="Windows 11 de 64 bits">
  <img src="https://img.shields.io/github/v/release/CSCLeonardo/CSC-Explorer?style=for-the-badge&label=vers%C3%A3o&color=B15BFF" alt="Versão mais recente">
  <img src="https://img.shields.io/badge/pre%C3%A7o-gr%C3%A1tis-22D3EE?style=for-the-badge" alt="Grátis">
</p>

<p align="center"><b><a href="../../releases/latest">⬇️ Baixar a versão mais recente</a></b> · <a href="../../issues/new">🐞 Contar um problema</a> · <a href="CREDITOS.md">💜 Créditos</a></p>

O **CSC Explorer** mostra o desempenho do PC por cima do jogo e ajusta teclado e mouse sem os programas dos fabricantes.

<p align="center"><img src="imagens/monitoramento.png" width="100%" alt="Monitoramento ao vivo, com FPS, tempo de quadro e uso de CPU, placa de vídeo e memória"></p>

<img src="imagens/linha.svg" width="100%" height="4" alt="">

## ✨ O que ele faz

| | |
|---|---|
| 🎮 **Overlay nos jogos** | FPS, tempo de quadro, CPU, placa de vídeo e memória, com as métricas, as cores e a posição que você escolher. |
| ⌨️ **Teclado** | Iluminação com prévia animada e, no AULA F75 HE, profundidade das teclas, Rapid Trigger, SOCD, funções e macros. |
| ⏱️ **Teste de Hz** | Mede a taxa de resposta real do teclado e do mouse e acende na tela as teclas que você aperta. |
| 🖱️ **Mouse** | Estágios de DPI, taxa de resposta, luz, função de cada botão, macros e repetição de tecla ou clique. |
| ↩️ **Padrão de fábrica** | Desfaz os ajustes do teclado e do mouse sem mexer no firmware. |
| 🎧 **Headset** | Depois de 5 minutos de silêncio, toca um som baixo para o headset não se desligar, e mostra a carga pelo Bluetooth. |
| 🔋 **Bateria** | Carga e uma estimativa do tempo que falta, aprendida com o seu uso. |

<p align="center">
  <img src="imagens/iluminacao.png" width="49%" alt="Iluminação do teclado">
  <img src="imagens/teste-de-hz.png" width="49%" alt="Teste de Hz do teclado">
</p>
<p align="center">
  <img src="imagens/mouse.png" width="49%" alt="Central de controle do mouse">
  <img src="imagens/botoes.png" width="49%" alt="Função de cada botão do mouse">
</p>
<p align="center">
  <img src="imagens/macros.png" width="49%" alt="Macros do teclado">
  <img src="imagens/headset.png" width="49%" alt="Página do headset">
</p>

<p align="center">
  <img src="imagens/viserion.png" width="49%" alt="Central de controle do Redragon Viserion">
  <img src="imagens/ryu.png" width="49%" alt="Central de controle do Redragon Ryu">
</p>

<p align="center"><sub>Telas do programa com valores de exemplo.</sub></p>

<img src="imagens/linha.svg" width="100%" height="4" alt="">

## 🧩 Aparelhos compatíveis

O monitoramento funciona em qualquer PC com Windows 11. Os ajustes valem **só para estes modelos**:

| Aparelho | Ajustes | Bateria |
|---|---|---|
| **AULA F75 HE** | No cabo ou no receptor 2.4 | No receptor e no Bluetooth |
| **Redragon Storm Pro M808-KS** | No cabo ou no receptor | Sim |
| **Redragon Infernal Ryu ID711** | No cabo | Não tem |
| **Redragon Infernal Dragon Viserion ID582** | No cabo: luz e taxa de resposta | Não tem |
| **Redragon Zeus Pro H510-PRO** | Permanecer ligado | Só pelo Bluetooth |

O **Redragon Cobra M711** também é reconhecido, mas em caráter experimental: foi feito a partir do programa oficial e nunca foi testado em um mouse de verdade.

Outros modelos não são reconhecidos, e o programa não envia nada para eles.

> [!IMPORTANT]
> Este é um projeto independente, sem ligação com a AULA ou a Redragon. O programa grava ajustes na memória do teclado e do mouse, como os programas dos fabricantes, e **não tem função de atualizar firmware**. Antes da primeira gravação, ele guarda uma cópia do que estava no aparelho. O uso é por sua conta.

## 📦 Como instalar

1. Abra a [página da versão mais recente](../../releases/latest) e baixe o arquivo **CSC Explorer Installer**.
2. Execute o instalador. Ele **não pede privilégio de administrador**.
3. Aceite a pasta sugerida ou clique em **Procurar** para escolher outra.

> [!NOTE]
> O instalador não tem assinatura digital, então o Windows pode mostrar "O Windows protegeu o computador". Se você baixou desta página, clique em **Mais informações** e depois em **Executar assim mesmo**. Para conferir o arquivo, compare o SHA-256 dele com o que o GitHub mostra na versão.

**Requisitos:** Windows 11 de 64 bits. FPS, temperatura e consumo da CPU só aparecem com permissão de administrador, exigência do Windows. A temperatura e o consumo da CPU também usam o driver PawnIO, que é opcional.

## 🔄 Atualizações

Ao abrir e uma vez por dia, o programa consulta esta página para saber se há uma versão nova e avisa. Ele não faz isso com um jogo aberto, e nada é instalado sem você clicar. Em **Configurações** dá para procurar na hora ou desligar a busca.

O arquivo baixado só é executado se tiver exatamente o tamanho e o SHA-256 publicados pelo GitHub.

## 🔒 Privacidade

- Sem conta, sem anúncios e sem coleta de dados.
- A única conexão é com o GitHub, para saber se há versão nova, e a busca automática pode ser desligada.
- No teste de Hz, nada do que você digita é guardado: a conta usa só o tempo entre os toques.
- Os ajustes ficam na pasta do programa, no seu computador.

## ❓ Dúvidas comuns

<details><summary><b>Como fecho o programa?</b></summary><br>Clique com o botão direito no ícone perto do relógio do Windows e escolha <b>Sair</b>. O X apenas esconde a janela.</details>

<details><summary><b>Posso usar junto com o programa do fabricante?</b></summary><br>Melhor não ao mesmo tempo. Os dois podem gravar no aparelho e um desfazer o ajuste do outro.</details>

<details><summary><b>Por que o teclado não mostra a carga no cabo?</b></summary><br>No cabo, o AULA F75 HE não informa a porcentagem. O programa mostra uma estimativa do tempo de carga.</details>

<details><summary><b>Como recebo uma versão nova?</b></summary><br>O programa avisa. Em <b>Configurações</b>, clique em <b>Baixar e instalar</b>. A versão 1.0 ainda não avisa: baixe o instalador novo nesta página e execute por cima. Seus ajustes continuam.</details>

<details><summary><b>Como desinstalo?</b></summary><br>Nas <b>Configurações do Windows</b>, em <b>Aplicativos</b>. O desinstalador pergunta se você quer apagar também os ajustes.</details>

## 🐞 Achou um problema?

[Abra uma issue](../../issues/new) contando o que você fez, o que aconteceu, a versão do programa e o modelo do aparelho. Se puder, junte uma imagem.

<img src="imagens/linha.svg" width="100%" height="4" alt="">

## 📄 Licença e créditos

O uso é gratuito, e o código do CSC Explorer é fechado. Leia a [licença](LICENSE.md). Os componentes de terceiros, como [PresentMon](https://github.com/GameTechDev/PresentMon) e [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), seguem as próprias licenças, listadas em [CREDITOS.md](CREDITOS.md).
