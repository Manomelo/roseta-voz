# Modelos do Roseta Voz

O Roseta Voz é um programa para Windows que escreve as notas da voz de uma música. O instalador dele baixa daqui os dois arquivos do SheetSage2, que estão em [Releases](https://github.com/Manomelo/roseta-voz/releases/tag/modelos). Sozinhos eles não abrem nada.

## Crédito e licença

O modelo é o [SheetSage2](https://huggingface.co/m-a-p/SheetSage2), de m-a-p, que usa o [MERT-v2-FullSong](https://huggingface.co/m-a-p/MERT-v2-FullSong). Os dois têm a licença [Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), e estes arquivos seguem a mesma: **não podem ter uso comercial**.

O que mudou em relação ao original: os pesos foram convertidos para ONNX em meia precisão e divididos em dois arquivos, `ouvir.onnx` (lê o áudio) e `escrever.onnx` (escreve as notas). Não houve novo treino, e os autores do SheetSage2 não têm ligação com este repositório.

O outro modelo do programa, o [GAME](https://github.com/openvpi/GAME), é baixado da página dele.
