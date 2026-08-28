# Sistema de Etiquetas Remotas — guia completo

## O resultado correto para TikTok em rolo 100 × 60 mm

A etiqueta TikTok recebida tem **808 × 1127 pontos**, equivalente a aproximadamente **100 × 141 mm** numa Zebra de 203 dpi. Portanto, matematicamente ela não pode virar **uma única** etiqueta de 100 × 60 mm mantendo todos os textos, QR e códigos legíveis. Só existem três opções:

1. Reduzir tudo para caber em uma etiqueta — os textos e códigos ficam pequenos; **não é usado por este sistema**.
2. Cortar informação — **não é usado por este sistema**.
3. Imprimir em partes sequenciais de 100 × 60 mm — é o modo seguro implementado.

O programa mantém a imagem binária original, remove apenas a margem externa branca e envia ZPL direto para a Zebra em **800 × 480 pontos**. Ele não deixa o driver do Windows inverter o rolo ou reduzir novamente a imagem. Para o TikTok, cada código de barras e QR fica inteiro dentro da sua própria parte. Se não houver ponto seguro de divisão, ele mostra um erro em vez de produzir um código partido.

Se for indispensável uma única etiqueta TikTok, o rolo precisa ter no mínimo **100 × 141 mm** (na prática, 100 × 150 mm). Não há uma configuração de software que coloque 141 mm de informação legível dentro de 60 mm sem perda.

## Estrutura que você vai copiar

```text
PC-DA-IMPRESSORA\              ← fica somente no PC que tem a Zebra USB
  Central de Impressão.exe      ← aplicativo que deve ficar aberto
  server\                       ← fila Node + Cloudflare
    .env                         ← você cria a partir de .env.example
    INICIAR-SISTEMA-GRATIS.cmd

OUTROS-PCS\                     ← copie esta pasta para cada computador que envia
  Enviar Etiquetas.exe           ← único programa que a pessoa abre
  ENTRADA\                       ← onde a pessoa pode colocar os arquivos
  ENVIADAS\                      ← criado após o envio para guardar o histórico

Código-GitHub\                   ← entregue em um download separado, só para backup no GitHub
```

Não existe pasta compartilhada na rede. A **ENTRADA** é local em cada outro PC; ela é apenas uma forma prática de escolher o que enviar. A pessoa também pode selecionar uma etiqueta que esteja em qualquer outra pasta.

## 1 — Preparar o PC da impressora (faz uma vez)

1. Copie a pasta `PC-DA-IMPRESSORA` completa para um local permanente, por exemplo `C:\Etiquetas-Remotas\PC-DA-IMPRESSORA`.
2. Instale o driver da Zebra e confirme que a impressora aparece no Windows. Para esta mídia, deixe o tamanho no driver como **100 mm de largura × 60 mm de altura**.
3. Instale o Node.js LTS (versão 18 ou mais recente) e o `cloudflared` oficial da Cloudflare. Feche e abra o terminal depois da instalação.
4. Abra a pasta `server`. Copie `.env.example`, renomeie a cópia para `.env` e substitua `RELAY_TOKEN` por uma senha aleatória com 24 ou mais caracteres. Guarde essa senha: ela será digitada nos outros PCs.
5. Abra um terminal dentro de `server` e execute uma única vez:

   ```powershell
   npm install
   ```

6. Abra `Central de Impressão.exe`.
7. Preencha o mesmo token usado no `.env` e mantenha a fila `zebra-principal` (ou escolha outro nome simples).
8. Clique **Iniciar servidor + Cloudflare**. Uma janela preta abre: **não feche essa janela**. Em alguns segundos a Central mostra uma URL como `https://alguma-coisa.trycloudflare.com`.
9. Clique **Salvar configuração**, selecione `ZDesigner LP 2844` na aba **PC da impressora**, confirme `100,0` × `60,0` e clique **Iniciar agente**.

Enquanto a Central, o agente e a janela preta estiverem ativos, a impressora está pronta para receber trabalhos. A Zebra nunca é compartilhada pela rede; somente esse PC imprime por USB.

## 2 — Preparar cada outro PC (faz uma vez por PC)

1. Copie a pasta `OUTROS-PCS` inteira para esse PC, por exemplo `C:\Etiquetas-Remotas\OUTROS-PCS`.
2. A pessoa deve abrir somente `Enviar Etiquetas.exe`.
3. Informe a URL HTTPS mostrada na Central, o mesmo token e a mesma fila `zebra-principal`; depois clique **Salvar configuração**.
4. Para enviar, ela pode:
   - clicar **Escolher** e selecionar uma etiqueta; ou
   - colocar arquivos em `OUTROS-PCS\ENTRADA`, abrir o aplicativo e clicar **Enviar próxima da pasta**.

Após o envio aceito pela fila, o arquivo de `ENTRADA` vai para `ENVIADAS`. Formatos aceitos: ZPL, TXT, PNG, JPG, BMP, TIFF, GIF e ZIP contendo esses arquivos.

## 3 — O que fica ligado todos os dias

O computador da Zebra deve permanecer ligado, conectado à internet e com estes três itens ativos:

1. `Central de Impressão.exe` aberto, com **Agente ativo**.
2. A janela preta do Cloudflare aberta.
3. A Zebra USB ligada e pronta.

No modo gratuito (Quick Tunnel), a URL muda quando a janela preta, o PC ou o túnel é reiniciado. Copie a nova URL na Central e atualize a configuração de `Enviar Etiquetas.exe` nos outros PCs. Se o PC da Zebra desligar, os outros computadores não conseguem enviar até ele voltar; isso é inevitável porque é ele que hospeda a fila e tem a impressora física.

## GitHub e Cloudflare — o papel de cada um

```text
Outro PC: Enviar Etiquetas.exe
        │ HTTPS + token
        ▼
Cloudflare Tunnel (URL externa gratuita)
        │ conexão de saída
        ▼
PC da Zebra: servidor Node + Central de Impressão.exe
        │ USB
        ▼
Zebra LP 2844

GitHub: guarda o código e o backup do sistema; NÃO executa o servidor Node.
```

### Publicar no GitHub

1. Entre em `github.com` com a conta da empresa.
2. Crie um repositório **privado**, por exemplo `etiquetas-remotas`.
3. Baixe o pacote separado `Código-GitHub` e envie somente essa pasta.
4. Nunca envie `.env`, token, etiquetas de clientes, `ENTRADA`, `ENVIADAS`, `node_modules` ou `server-data`.

O GitHub Pages também não serve para esta fila: ele hospeda site estático e não executa Node.js nem guarda trabalhos de impressão. O GitHub é o local seguro para o código; o PC da Zebra é o servidor; a Cloudflare dá a URL HTTPS externa.

### Cloudflare gratuito

O botão da Central usa **Quick Tunnel**: é grátis e não exige abrir portas no firewall, mas a URL muda a cada reinício. Para uma URL fixa gratuita, será preciso uma conta Cloudflare e um domínio cujo DNS a empresa controle; isso é uma alteração administrativa no domínio e deve ser feita só com autorização de quem administra o site. Não use o site da Bagy como servidor desta fila.

## Segurança

- O token é uma senha: entregue apenas às pessoas que podem imprimir.
- A fila mantém o arquivo temporariamente e o apaga conforme a retenção configurada.
- Não publique o repositório como público, pois etiquetas têm nome, endereço e rastreio.
- Antes de imprimir lotes, teste uma etiqueta e leia o QR/código com o celular. Se a impressão física sair fraca, ajuste a intensidade/velocidade no driver da Zebra e limpe a cabeça térmica; isso é manutenção da impressora, não escala do arquivo.
