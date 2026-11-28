---
name: edicao-video
description: Edicao de video segura com ffmpeg local. Use para cortar, juntar, legendar, redimensionar para Reels/Stories/Shorts (9:16), comprimir, extrair audio e gerar thumbnails de videos de clientes. Nunca baixa nada nem usa a rede.
---

# Edicao de video (ffmpeg local)

## Regras de seguranca (sempre seguir)
1. Usar **somente** o `ffmpeg` e o `ffprobe` ja instalados. Nunca instalar pacotes, baixar scripts ou ferramentas, nem usar `curl`/`wget` para isso.
2. **Nunca sobrescrever o original.** Saida sempre em arquivo novo dentro de uma pasta `saida/`. Nao usar `-y` sem confirmar que o destino e novo.
3. Entrada e saida entre aspas e sem interpolar texto vindo do arquivo (nomes, legendas) em comandos de shell. Usar caminhos passados como argumentos.
4. Videos de clientes sao privados: nao enviar a nenhum servico externo e nao commitar videos no git (so scripts e documentos).
5. Antes de processar, rodar `ffprobe` e mostrar duracao, resolucao e tamanho. Se o arquivo for muito grande, avisar sobre o tempo.
6. Mostrar o comando que vai rodar e depois conferir o resultado com `ffprobe`.

## Inspecionar
```bash
ffprobe -v error -show_entries format=duration,size:stream=codec_name,width,height,r_frame_rate -of default=nw=1 "entrada.mp4"
```

## Receitas

**Cortar um trecho** (sem recodificar, rapido)
```bash
mkdir -p saida && ffmpeg -ss 00:00:10 -to 00:00:45 -i "entrada.mp4" -c copy "saida/corte.mp4"
```

**Vertical 9:16 para Reels/Stories/Shorts** (corta o centro)
```bash
mkdir -p saida && ffmpeg -i "entrada.mp4" -vf "crop=ih*9/16:ih,scale=1080:1920" -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 160k "saida/vertical.mp4"
```

**Vertical com fundo desfocado** (nao corta o video)
```bash
mkdir -p saida && ffmpeg -i "entrada.mp4" -filter_complex "[0:v]scale=1080:1920,boxblur=25:5[bg];[0:v]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:v libx264 -crf 20 -c:a aac "saida/vertical-blur.mp4"
```

**Comprimir para enviar ao cliente** (WhatsApp/e-mail)
```bash
mkdir -p saida && ffmpeg -i "entrada.mp4" -vf "scale=-2:720" -c:v libx264 -crf 26 -preset slow -c:a aac -b:a 128k -movflags +faststart "saida/leve.mp4"
```

**Juntar varios clipes** (mesmo codec e resolucao). Crie `lista.txt` com uma linha `file 'clipe1.mp4'` por clipe:
```bash
mkdir -p saida && ffmpeg -f concat -safe 0 -i lista.txt -c copy "saida/junto.mp4"
```

**Queimar legenda (.srt) no video**
```bash
mkdir -p saida && ffmpeg -i "entrada.mp4" -vf "subtitles=legenda.srt:force_style='FontName=Arial,FontSize=22,PrimaryColour=&H00FFFFFF&,OutlineColour=&H00000000&,BorderStyle=1,Outline=2,Alignment=2'" -c:a copy "saida/legendado.mp4"
```
Perguntar ao usuario antes: cor, fonte e se a legenda vai palavra por palavra ou por frase.

**Extrair audio**
```bash
mkdir -p saida && ffmpeg -i "entrada.mp4" -vn -c:a libmp3lame -b:a 192k "saida/audio.mp3"
```

**Thumbnail (capa) de um instante**
```bash
mkdir -p saida && ffmpeg -ss 00:00:05 -i "entrada.mp4" -frames:v 1 -q:v 2 "saida/capa.jpg"
```

**Acelerar ou remover silencios curtos**: preferir `-filter:v "setpts=0.8*PTS" -filter:a "atempo=1.25"` e sempre revisar o resultado.

## Medidas de referencia
- Reels/Stories/Shorts: 1080x1920 (9:16), ate ~90 s.
- Feed Instagram: 1080x1350 (4:5).
- YouTube/site: 1920x1080 (16:9).
- Para web (hero de site): ate 10 MB, mp4 H.264, sem audio, `-movflags +faststart`.

## Fluxo
1. Inspecionar com `ffprobe`.
2. Propor o comando e a pasta de saida.
3. Rodar e conferir o resultado.
4. Informar caminho completo do arquivo gerado e tamanho final.
