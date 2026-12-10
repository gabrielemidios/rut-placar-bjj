# Placar Jiu-Jitsu

Placar eletrônico para controlar um combate de Jiu-Jitsu. O sistema funciona diretamente no navegador, sem precisar instalar um aplicativo ou manter conexão com a internet.

## 1. O que o sistema faz

O placar tem duas telas:

- **Tela do mesário:** usada para controlar o cronômetro, os pontos, as vantagens, as penalidades e as cores dos kimonos.
- **Tela do público:** exibe o placar em formato ampliado, ideal para uma TV ou segundo monitor. Ela acompanha automaticamente as alterações feitas pelo mesário.

O sistema também permite:

- Escolher kimono branco, azul ou preto para cada lado.
- Marcar em qual lado está a munhequeira do árbitro.
- Definir o tempo do combate, usando os botões de ajuste de um minuto ou digitando minutos e segundos.
- Exibir o nome e a logo do evento.
- Alternar entre tema escuro e claro.
- Abrir a tela do público em uma segunda janela e colocá-la em tela cheia.

## 2. Como usar sem internet

O arquivo é independente: o HTML contém o código, os estilos e as imagens vetoriais usados pelo placar. Não há dependência de servidor externo, CDN, fonte remota ou API.

1. Copie `Placar-Jiu_Jitsu.html` para o computador que será usado no evento.
2. Abra o arquivo com um navegador atualizado, como Google Chrome, Microsoft Edge ou Safari.
3. A tela do mesário será aberta automaticamente.
4. Desconecte o computador da internet, se desejar. O placar continuará funcionando.
5. Para exibir o placar na TV, conecte a TV ou o monitor ao computador e use o botão **Tela do público** no topo da tela do mesário.

**Importante:** para usar as duas telas, mantenha o mesário e a tela do público no mesmo computador e no mesmo navegador. A comunicação entre as janelas é local, feita pelo próprio navegador; não depende de Wi-Fi ou internet.

### Se a tela do público não abrir

- Permita pop-ups para a página/arquivo no navegador.
- Clique novamente em **Tela do público**.
- Se estiver usando dois monitores, configure o sistema operacional para estender as telas, em vez de espelhá-las.
- Se o navegador não conseguir posicionar a janela automaticamente no segundo monitor, arraste-a manualmente para a TV e pressione `F11` ou dê dois cliques na tela para entrar em tela cheia.

### Alternativa: abrir por um servidor local

Se o navegador apresentar limitações ao abrir o HTML diretamente como arquivo, é possível executá-lo por um servidor local. Isso continua funcionando sem internet.

1. Coloque o HTML em uma pasta no computador.
2. Abra o Terminal nessa pasta.
3. Execute:

   ```bash
   python3 -m http.server 8000
   ```

4. No navegador, acesse `http://localhost:8000/Placar-Jiu_Jitsu.html`.
5. Use o botão **Tela do público** normalmente.

Para encerrar o servidor, volte ao Terminal e pressione `Ctrl + C`. O servidor local é apenas uma alternativa de abertura; não é necessário quando o arquivo funciona normalmente.

## 3. Preparação de um combate

1. Abra **Configurações**.
2. Informe o nome do evento, se quiser exibi-lo no placar.
3. Escolha uma logo em PNG, JPG, JPEG ou WebP. O arquivo deve ter até 15 MB. Uma imagem PNG com fundo transparente costuma funcionar melhor.
4. Escolha o tema claro ou escuro.
5. Clique em **Salvar** para guardar o nome e a logo.
6. Na tela principal, selecione a cor do kimono de cada atleta.
7. Ajuste o cronômetro. É possível clicar nos campos de minutos e segundos para digitar o tempo ou usar os botões `−` e `+` para diminuir ou aumentar um minuto.
8. Clique em **Iniciar** quando o combate começar.

O tempo pode ser configurado entre 00:01 e 99:59.

## 4. Controle do placar

Cada lado possui controles independentes:

| Ação | Controle |
|---|---|
| Adicionar pontos | `+2`, `+3` ou `+4` |
| Retirar pontos | `−2`, `−3` ou `−4` |
| Adicionar vantagem | `+1` |
| Retirar vantagem | `−1` |
| Adicionar penalidade | `+1` |
| Retirar penalidade | `−1` |
| Alterar a cor do kimono | Branco, Azul ou Preto |
| Marcar a munhequeira | Botão **Munhequeira** |

Os valores de pontos, vantagens e penalidades não ficam negativos: ao tentar retirar mais do que o valor registrado, o placar permanece em zero.

### Atalhos de teclado

Os atalhos funcionam na tela do mesário quando o foco não está em um campo de texto ou botão e quando a janela de configurações não está aberta.

| Tecla | Ação |
|---|---|
| `Espaço` | Iniciar, pausar ou continuar o cronômetro |
| `Esc` | Pausar o cronômetro |
| `1` | +2 pontos para o lado esquerdo |
| `2` | +3 pontos para o lado esquerdo |
| `3` | +4 pontos para o lado esquerdo |
| `Shift + 1` | −2 pontos para o lado esquerdo |
| `Shift + 2` | −3 pontos para o lado esquerdo |
| `Shift + 3` | −4 pontos para o lado esquerdo |
| `4` | +1 vantagem para o lado esquerdo |
| `5` | +1 penalidade para o lado esquerdo |
| `8` | +2 pontos para o lado direito |
| `9` | +3 pontos para o lado direito |
| `0` | +4 pontos para o lado direito |
| `Shift + 8` | −2 pontos para o lado direito |
| `Shift + 9` | −3 pontos para o lado direito |
| `Shift + 0` | −4 pontos para o lado direito |
| `-` | +1 vantagem para o lado direito |
| `=` | +1 penalidade para o lado direito |

Os atalhos de pontos usam as teclas numéricas da fileira superior do teclado.

## 5. Cronômetro e comandos de combate

- **Iniciar:** começa a contagem regressiva.
- **Pausar:** interrompe o tempo e mantém o valor restante.
- **Continuar:** retoma a contagem de onde parou.
- **Reiniciar tempo:** volta o cronômetro ao tempo originalmente configurado. Se o combate estiver em andamento ou pausado, o botão pede uma segunda confirmação.
- **Novo combate:** zera pontos, vantagens e penalidades e prepara outro combate. As cores dos kimonos são mantidas. Se houver um combate em andamento ou pausado, o botão pede uma segunda confirmação.

Quando o cronômetro chega a zero, o sistema marca o tempo como encerrado.

## 6. Tela do público e transmissão para a TV

1. Conecte a TV ao computador por HDMI ou por outro meio compatível.
2. Se possível, configure a área de trabalho como **tela estendida**.
3. Na tela do mesário, clique em **Tela do público**.
4. Posicione a janela na TV, se necessário.
5. Pressione `F11` ou dê dois cliques na tela do público para ativar a tela cheia.

A tela do público mostra o nome/logo do evento, as cores dos kimonos, os pontos, as vantagens, as penalidades, a indicação da munhequeira e o cronômetro. Ela recebe as atualizações automaticamente da tela do mesário.

A tela do público é somente para exibição. Todos os comandos devem ser feitos na tela do mesário.

## 7. O que fica salvo

O navegador guarda localmente:

- Nome do evento.
- Logo do evento.
- Preferência de tema claro ou escuro.

Essas configurações ficam no armazenamento local do navegador (`localStorage`) e normalmente continuam disponíveis quando o arquivo é aberto novamente no mesmo navegador e perfil.

**O placar de cada combate não é salvo como histórico.** Pontos, vantagens, penalidades e estado do cronômetro ficam em memória durante a sessão. Ao recarregar ou fechar a página, não conte com a recuperação do combate em andamento.

A logo é processada pelo próprio navegador e armazenada como dado de imagem local. Não é necessário manter o arquivo original da logo em uma pasta específica depois de salvá-la nas configurações.

## 8. Recomendações para o dia do evento

- Teste o arquivo, a TV e a segunda janela antes do início das lutas.
- Mantenha o computador conectado à energia.
- Desative temporariamente suspensão automática e descanso de tela.
- Feche programas e abas desnecessários para evitar interrupções.
- Faça um combate de teste para conferir cores, cronômetro, atalhos e comunicação com a TV.
- Evite atualizar ou fechar a página durante um combate, pois o estado da luta não possui salvamento automático.
- Mantenha o arquivo HTML original em um local seguro e, se possível, leve uma cópia de backup.

## 9. Solução de problemas

| Problema | O que fazer |
|---|---|
| A tela do público não abre | Permita pop-ups e clique novamente em **Tela do público**. |
| A TV mostra a mesma imagem do computador | Altere a configuração de vídeo para **Estender telas**. |
| A tela do público não atualiza | Feche a janela do público e abra-a novamente pelo botão da tela do mesário. |
| A logo não aparece | Verifique se o arquivo é PNG, JPG, JPEG ou WebP e tem até 15 MB. Tente uma imagem menor. |
| O nome ou a logo não permanecem após reabrir | Use o mesmo navegador e perfil e verifique se o armazenamento local não está sendo apagado ao fechar. |
| Os atalhos não respondem | Clique na área principal da tela do mesário e verifique se nenhum campo de texto está selecionado. |
| O navegador apresenta problemas ao abrir o arquivo diretamente | Experimente a alternativa de servidor local descrita na seção 2. |

---

**Resumo:** basta manter o arquivo `Placar-Jiu_Jitsu.html` no computador, abri-lo em um navegador e usar a tela do mesário. A operação é local e pode ser feita completamente offline.
