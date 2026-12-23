# Roseta Voz

O Roseta Voz escreve as notas que a voz canta em uma música. Você solta a música na janela, e ele mostra cada nota como uma barra, com a altura e a duração. Dá para corrigir o que saiu errado e exportar a partitura em PDF.

**[Baixar o Roseta Voz para Windows](https://github.com/Manomelo/roseta-voz/releases/download/v0.1.0/Setup.exe)** (22 MB, e a instalação baixa mais 1,9 GB)

![As notas da voz de uma música, cada uma em uma barra](imagens/notas.png)

## O que dá para fazer

Solte uma música na janela (mp3, wav, flac, ogg, m4a ou aiff). Pode ser a música inteira ou só a voz separada, por exemplo pelo [Refrata](https://github.com/Manomelo/refrata). Em uma RTX 2060, uma música de 3min34 leva uns 20 segundos.

![A tela inicial, onde a música é solta](imagens/inicio.png)

Depois você pode:

- ouvir as notas, a gravação ou as duas juntas, para comparar;
- mudar o BPM em que a música toca, sem mudar o tom;
- corrigir as notas: mudar a altura e a duração, cortar, juntar, criar e apagar;
- acertar o compasso e a divisão da batida em "Ajustes";
- salvar o projeto e continuar depois, sem transcrever de novo.

![O modo de edição, com uma nota selecionada](imagens/editar.png)

| Tecla | O que faz |
|---|---|
| Espaço | toca e pausa |
| E | liga e desliga a edição |
| Ctrl + roda do mouse | aproxima e afasta |
| Ctrl + S | salva o projeto |
| Ctrl + R | abre as opções de exportar |

Os comandos da edição estão em "Menu", "Comandos".

## Exportar

O botão "Exportar" salva a partitura em PDF, as notas em texto ou um áudio com a gravação de um lado e as notas do outro, para conferir de ouvido.

![O menu de exportar](imagens/exportar.png)

Este é um exemplo da partitura, com uma melodia escrita à mão, não transcrita de uma gravação:

![Partitura de "Ode à Alegria" gerada pelo programa](imagens/partitura.png)

## O que o computador precisa ter

- Windows 10 ou 11 de 64 bits (testado só no 11).
- Uns 2,2 GB livres no disco.
- Uma placa de vídeo. Só testei em uma RTX 2060, de 6 GB. Com menos memória pode ficar lento ou não funcionar.

## Instalação

Abra o `Setup.exe` e siga as telas. Ele não pede senha de administrador. Os modelos que ouvem a música são baixados nessa hora, então é preciso ter internet. Depois de instalado, o programa funciona sem ela, e a música não é enviada para lugar nenhum.

O programa não tem assinatura digital, e por isso o Windows pode mostrar um aviso azul dizendo que protegeu o computador. Clique em "Mais informações" e depois em "Executar assim mesmo". Se quiser conferir o arquivo antes, o SHA256 está na página da [versão](https://github.com/Manomelo/roseta-voz/releases/tag/v0.1.0).

Para remover, use a lista de aplicativos do Windows.

## Limites

O programa erra notas. Comparei duas músicas inteiras com a partitura, sílaba por sílaba: em "Tom Sawyer" ele acertou 219 de 241, e em "Mr. Brightside", 151 de 170. São músicas famosas, que o modelo pode ter ouvido no treino, então em outras o resultado pode ser pior.

Só sai uma nota por vez. De duas vozes cantando juntas, ele escreve uma.

O compasso é o mesmo do começo ao fim. Se a música muda de compasso no meio, as barras ficam deslocadas dali em diante. O tom da partitura é estimado pelas notas e também pode sair errado.

## Uso não comercial

As notas são achadas por dois modelos, e nenhum deles pode ter uso comercial:

- [SheetSage2](https://huggingface.co/m-a-p/SheetSage2), de m-a-p, que usa o [MERT-v2-FullSong](https://huggingface.co/m-a-p/MERT-v2-FullSong). Licença [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
- [GAME](https://github.com/openvpi/GAME), de openvpi. Licença [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). É baixado da página dele.

O SheetSage2 foi convertido para ONNX em meia precisão e dividido em dois arquivos, `ouvir.onnx` e `escrever.onnx`, que ficam na release [modelos](https://github.com/Manomelo/roseta-voz/releases/tag/modelos) com a mesma licença do original. Não houve novo treino. Os autores dos modelos não têm ligação com este programa.

Os direitos das músicas continuam sendo de quem as gravou e escreveu.

Este repositório tem só o programa pronto, sem o código. Se algo der errado, abra uma [issue](https://github.com/Manomelo/roseta-voz/issues) contando o que aconteceu e qual é a sua placa de vídeo.

A janela é feita com [Slint](https://slint.dev).
