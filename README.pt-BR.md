# Linceu Performance Monitor

[English](README.md) · Português (Brasil)

O Linceu é um aplicativo para Windows que mostra como os jogos rodam no seu PC. Acompanhe o tempo de cada quadro e as temperaturas enquanto joga, grave uma sessão para investigar travadinhas ou ajuste as curvas das ventoinhas em hardware compatível.

**[Baixar para Windows x64](https://github.com/zezim7/Linceu-Releases/releases/latest/download/Linceu-Setup-win-x64.exe)** · [ZIP portátil](https://github.com/zezim7/Linceu-Releases/releases/latest/download/Linceu-Performance-Monitor-win-x64.zip) · [Todas as versões](https://github.com/zezim7/Linceu-Releases/releases)

![Painel do Linceu com gráficos de FPS, tempo de quadro e uso da GPU](images/dashboard-pt.png)

*O painel mostra uma sessão em modo de demonstração.*

## Durante o jogo

- **Veja quando o jogo engasga.** Acompanhe o gráfico de tempo de quadro junto com o FPS médio e as métricas de 1% e 0,1% low. Pressione `Ctrl + Shift + O` para mostrar ou ocultar as métricas sobre o jogo em janela sem bordas. [Ver o overlay](images/overlay.png)
- **Compare duas sessões.** Use `Ctrl + Shift + L` para iniciar ou parar o registro em CSV. Ative o histórico para comparar duas partidas depois de mudar uma configuração gráfica.
- **Acompanhe o hardware.** Veja uso e temperatura da CPU e da GPU, consumo de RAM e uso de VRAM. A aba opcional **Processos** mostra quanto da GPU e da memória de vídeo cada aplicativo usa. As leituras disponíveis dependem do hardware.
- **Ajuste a refrigeração.** Defina curvas de temperatura para as ventoinhas da GPU ou para as saídas compatíveis da placa-mãe. O controle vem desligado por padrão. Você pode salvar as curvas e a configuração do overlay em um perfil. [Ver o editor de curvas](images/fans-pt.png)

## Primeiros passos

1. No **Windows 10 versão 2004 ou posterior, ou Windows 11 (x64)**, execute o instalador pelo link acima. Se preferir a edição portátil, extraia o ZIP inteiro e abra `Linceu.exe`. Mantenha a pasta `PresentMon` ao lado dele. O .NET já está incluído.
2. O Windows pede acesso de administrador para que o Linceu possa medir os quadros e ler os sensores. Abra um jogo e escolha as métricas que quer exibir na seção **Rastreamento**.
3. Para ler a temperatura e a potência da CPU ou controlar ventoinhas da placa-mãe em sistemas compatíveis, instale o driver opcional PawnIO pelas configurações de hardware do Linceu.

O aplicativo pode procurar atualizações neste repositório e pede confirmação antes de baixar e executar o instalador. A versão mais recente inclui [checksums SHA-256](https://github.com/zezim7/Linceu-Releases/releases/latest/download/SHA256SUMS.txt) para conferir o instalador e o ZIP portátil.

Criado por Gabriel Lau.
