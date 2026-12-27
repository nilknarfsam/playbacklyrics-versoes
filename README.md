# PlaybackLyrics — versões do programa

**Projeção de louvor com a letra sincronizada sozinha e o culto no piloto automático.**

Este repositório guarda só as **versões compiladas** do PlaybackLyrics, na aba [Releases](../../releases). É um programa para
Windows, no estilo do Holyrics, feito para um operador sozinho conduzir o louvor do culto.

## O que o programa faz

- **Letra sincronizada:** a letra entra no telão no tempo certo da música, sem ninguém marcar o tempo à mão.
- **Piloto automático:** toca o culto bloco a bloco (Celebração, Oferta, Adoração…), cada música com o seu tema.
  Um toque (Espaço ou o passador de slides) começa o bloco seguinte.
- **Voz guia e troca de tom:** instrumental e voz separados, cada um com o seu volume. O tom muda na hora, sem mudar a velocidade.
- **Plataforma inteligente:** monta o culto a partir de uma música, confere o tom e o andamento de cada passagem e sugere músicas
  que combinam, com o motivo de cada sugestão.
- **Músicas emendadas:** a próxima entra enquanto a atual termina, sem cortar frase cantada, e todas tocam no mesmo volume.
- **Mesa de instrumentos:** nas músicas com multitracks, volume e mudo por instrumento.
- **Estúdio de música:** ajuste a letra e os tempos, ou crie uma música do zero com os arquivos separados no Moises. Salva sozinho.
- **Biblioteca organizada:** pastas, favoritas, versões da mesma música juntas e busca por letra e tom.
- **Bíblia** em tela própria, **imagens**, **vídeos**, **papel de parede** e **fundo musical**.
- **Celular:** a letra no celular de quem canta e o controle remoto pela rede Wi-Fi, sem instalar nada. O controle pede um código.
- **Google Drive** opcional, para levar as músicas de um computador ao outro e guardar cópia ([privacidade](PRIVACIDADE.md)).
- **Tema escuro ou claro**, telas maximizadas e projeção automática no 2º monitor.
- **Funciona sem internet.** A internet só serve para o Google Drive, o plugin de IA e as atualizações.

## Instalar

1. Baixe o `Instalar-PlaybackLyrics-….exe` da [última versão](../../releases/latest) e abra. Não precisa ser administrador.
2. Se preferir sem instalar, baixe o `.zip`, descompacte numa pasta (ex.: `Documentos\PlaybackLyrics-programa`) e abra o `PlaybackLyrics.exe`.
   Não precisa instalar o .NET nem nada mais.
3. Requisitos: Windows 10 (versão 2004 ou mais nova) ou Windows 11, de 64 bits.

## Atualizar

Quando há versão nova, o programa mostra um aviso embaixo da Biblioteca. Nada é instalado sem o seu OK.

No programa, abra **Configurações (Ctrl+,) → Sobre e atualização → Buscar atualização…**
1. O programa consulta este repositório e mostra o que mudou.
2. Com o seu OK, baixa a versão nova e confere o SHA-256.
3. Troca só os arquivos do programa. Se algo falhar, volta para a versão anterior.

## O que **não** tem aqui

**Nenhuma música, letra, áudio ou vídeo.** Cada zip leva só o programa, e uma trava na publicação recusa qualquer arquivo de mídia.
As músicas e as mídias ficam no computador de quem usa, em `Documentos\PlaybackLyrics`.

As músicas usam o formato aberto **`.plyr`**: uma pasta com os áudios (instrumental e voz guia) e um `musica.json` legível com a
letra, os tempos de cada slide, o tom e o BPM. Sem criptografia e sem trava.

---

Feito por Franklin Carvalho para o ministério de louvor.
