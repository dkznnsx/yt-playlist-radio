<p align="center">
  <img src="plugins/gta6-custom-radio/yt-playlist-radio.jpeg" alt="Logo da YT Playlist Radio" width="180">
</p>

# YT Playlist Radio

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

Ouça suas playlists do YouTube ou YouTube Music numa estação personalizada do modo história de GTA VI. Depois de configurada, a rádio toca com o navegador fechado.

[Baixe o ZIP da versão mais recente](https://github.com/dkznnsx/yt-playlist-radio/releases/latest)

![YT Playlist Radio selecionada na roda de rádios do GTA VI em uma versão de teste](docs/images/radio-wheel.png)

## Instalação

1. Use um port Windows compatível com VISE e com a versão **1.0.2.1** do GTA VI. Instale o [VISE](https://github.com/letilav0/VISE/releases) no port se precisar. Testado no Larp 1.2.1 com VISE 0.3.2.
2. Feche o jogo e extraia o ZIP. Copie a pasta `plugins` para junto do executável do port. No Larp, copie para `Larp/bin/`, ao lado do `larp.exe`. Se você já usa o GTA6 Custom Radio, guarde uma cópia do plugin e das configurações antes de mesclar.
3. Abra `plugins/gta6-custom-radio/youtube.txt` nessa mesma pasta. No YouTube ou YouTube Music, abra a **página da playlist** e copie o endereço completo. Use o link com **`/playlist?list=`**. Ao clicar numa faixa da playlist, o YouTube costuma mostrar o endereço **`/watch?v=`** do vídeo individual.
4. Adicione uma linha por playlist no formato `Nome=URL`. O nome aparece no HUD da rádio. Troque o nome e o link inteiro pelos da sua playlist. A estação fica inativa até você adicionar um link de playlist.

```text
Viagem Noturna=https://www.youtube.com/playlist?list=SEU_ID_DA_PLAYLIST
```

5. Abra o modo história, entre num veículo e selecione **YT Playlist Radio**. Na primeira inicialização com uma playlist, o mod baixa as ferramentas de reprodução. Use uma playlist pública ou não listada que abra sem fazer login. A rádio pula os vídeos que o YouTube indica como privados ou indisponíveis.

## Controles

| Botão | Ação |
| --- | --- |
| RT + B | Próxima faixa |
| RT + X | Faixa anterior |
| Y | Aumentar o volume na roda da rádio |
| B | Abaixar o volume na roda da rádio |
| LT | Trocar de playlist na roda da rádio quando houver dois ou mais links |

O **Random Mix** embaralha as faixas de todas as playlists configuradas e elimina duplicatas. A playlist selecionada continua rodando em silêncio quando você sai da estação. Ao voltar, você entra na música que já estiver tocando.

## Créditos

Baseado no [GTA6 Custom Radio de kunaiss](https://github.com/kunaiss/GTA-6-Custom-Radio-Station), adaptação do [GTA6-FM de mastersword64](https://github.com/mastersword64/GTA6-FM). Desenvolvido com o [SDK do VISE](https://github.com/letilav0/VISE).
