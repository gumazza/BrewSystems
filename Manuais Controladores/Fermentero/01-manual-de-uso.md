<!-- Visual Brew Systems. CSS em manual.css. -->
<link rel="stylesheet" href="manual.css">

<table class="manual-header" cellpadding="10" cellspacing="0" width="100%">
<tr>
<td>
<p align="center">Brew Systems - Automação Cervejeira</p>
</td>
</tr>
</table>

# Fermentero PRO-32 - Manual de uso

Obrigado por adquirir o **Fermentero PRO-32**. Ele conduz a fermentação com a temperatura sob controle, o processo visível no painel e no celular, e o histórico guardado para repetir o que deu certo.

A refrigeração e o aquecimento obedecem ao Fermentero. O ajuste do dia a dia fica no encoder. O perfil, o registro, a densidade, a pressão e o envio para a nuvem ficam na página.

<p class="figura-painel">
<img class="painel" src="images/painel/fermentero-pro-32.png" alt="Painel do Fermentero PRO-32">
<em>Painel do Fermentero PRO-32: visor OLED, encoder e símbolo de Wi‑Fi.</em>
</p>

### O que o Fermentero oferece

- **Temperatura estável.** Sensores na cerveja e na câmara ligam a refrigeração ou o aquecimento só quando precisa. A fermentação segue a temperatura pedida, em vez de oscilar com a refrigeração sozinha.
- **Comando no painel.** O visor OLED mostra o modo, as temperaturas e o que o controle está fazendo. O encoder troca o modo e a temperatura sem abrir o celular.
- **Acompanhamento na rede.** A página, no celular ou no computador, mostra o gráfico, ajusta o processo e guarda as configurações.
- **Perfil ao longo dos dias.** A temperatura muda sozinha nas etapas da fermentação: espera, rampa, e avanço por tempo ou por densidade.
- **Registro da fermentação.** Temperaturas, densidade e pressão ficam gravadas. Dá para revisar a curva e repetir a receita com a mesma condução.
- **Densidade, pressão e spunding.** O densímetro e o transdutor entram no gráfico e nas decisões do perfil e do fechamento do fermentador.
- **Nuvem e CraftBeerPi.** As leituras podem ir para o Brewfather e serviços parecidos. O CraftBeerPi pode supervisionar o Fermentero e mandar a temperatura pedida.

O equipamento chega configurado pela Brew Systems. Este manual ensina o uso. A instalação elétrica está na seção 14.

## Índice

| Seção | Assunto |
| --- | --- |
| [1. O equipamento e as duas formas de comandar](#1-o-equipamento-e-as-duas-formas-de-comandar) | Painel e página |
| [2. Primeira conexão Wi‑Fi](#2-primeira-conexao-wifi) | Rede, senha e IP |
| [3. O painel](#3-o-painel) | Visor e encoder |
| [4. A Interface Web](#4-a-interface-web) | Páginas do Fermentero |
| [5. Modos de temperatura](#5-modos-de-temperatura) | Cerveja, refrigeração, perfil e desligado |
| [6. Perfil de fermentação](#6-perfil-de-fermentacao) | Etapas, rampas e condições |
| [7. Registros e gráficos](#7-registros-e-graficos) | Gravar e consultar a fermentação |
| [8. Envio de registros para a nuvem](#8-envio-de-registros-para-a-nuvem) | Brewfather, ThingSpeak e outros |
| [9. CraftBeerPi](#9-craftbeerpi) | Supervisão pelo CBPi |
| [10. Densidade](#10-densidade) | Manual, iSpindel, Tilt e RAPT |
| [11. Pressão e spunding](#11-pressao-e-spunding) | Leitura, calibração e fechamento |
| [12. Cuidados no uso](#12-cuidados-no-uso) | Senha, rede e registro |
| [13. Atualizar o firmware](#13-atualizar-o-firmware) | Backup e nova versão |
| [14. Instalação e dados técnicos](#14-instalacao-e-dados-tecnicos) | Conectores, saídas e alimentação |

## 1. O equipamento e as duas formas de comandar

Dá para acompanhar a fermentação no visor e ajustar modo e temperatura no encoder. Dá também para fazer o mesmo pela página, no celular ou no computador.

O perfil de fermentação, o registro, a densidade, a pressão, a nuvem e o CraftBeerPi se configuram na página. O painel mostra o resultado e permite o ajuste rápido do dia a dia.

O visor tem quatro linhas de texto e uma faixa de data e hora embaixo. A primeira linha é amarela. As demais são azuis. Alguns avisos de estado ainda aparecem em inglês, como `Wait to Cool`, `Cooling for` e `Heating for`. A página traduz esses estados.

<img class="oled" src="images/displays-oled/oled-cerveja-constante.png" alt="Tela principal do OLED">

*Tela principal: modo, temperaturas e estado.*

## 2. Primeira conexão Wi‑Fi

<div class="compacta" markdown="1">

Ao ligar, o visor mostra `Iniciando Wi-Fi`.

<img class="oled" src="images/displays-oled/oled-iniciando-wifi.png" alt="OLED iniciando Wi-Fi">

*Partida: o Fermentero inicia o Wi‑Fi.*

O Fermentero usa Wi‑Fi **2,4 GHz**. Rede só em 5 GHz o controlador não usa.

De fábrica:

| Item | Valor |
| --- | --- |
| Nome da rede própria | **Fermentero** |
| Senha da rede própria | <strong>brew*ferm</strong> |
| Página na rede própria | **http://192.168.4.1/** |
| Usuário da página | **Fermentero** |
| Senha da página | <strong>brew*ferm</strong> |
| Nome na rede da casa | **Fermentero.local** |

### Entrar na rede do estabelecimento

1. No celular, entre na rede Wi‑Fi **Fermentero**. A senha é **brew*ferm**.
2. Abra o navegador em <strong>http://192.168.4.1/</strong>
3. Se a página pedir usuário e senha, use **Fermentero** e **brew*ferm**.
4. Abra **rede**, toque no nome da rede e escolha a Wi‑Fi da casa. Informe a senha.
5. Confirme. O Fermentero reinicia e entra na rede da casa.

Se a lista não mostrar a rede da casa, escreva o nome e a senha mesmo assim.

<img class="web" src="images/web/03-rede.png" alt="Página rede do Fermentero">

*Página **rede**. O nome da rede e o IP da figura são só ilustração.*

<img class="web" src="images/web/04-rede-wifi.png" alt="Escolha da rede Wi-Fi">

*Toque no nome da rede para escolher a Wi‑Fi da casa.*

Depois disso, o celular volta para a Wi‑Fi da casa. Abra **http://Fermentero.local** ou o IP que aparece na tela adicional do visor.

<img class="oled" src="images/displays-oled/oled-ip.png" alt="OLED com o endereço IP">

*Tela adicional com o IP. O número do exemplo é só ilustração.*

Gire o encoder para passar da tela principal para a tela adicional. A opção **LCD Display**, na página **rede**, escolhe se o visor fica na tela principal, na adicional, ou alterna entre as duas (**Rotate**).

Troque a senha de fábrica na página **rede** no primeiro uso. A senha nova precisa ter pelo menos 8 caracteres. Guarde a senha nova.

**Sempre solicitar senha** faz a página pedir login. Ligue essa opção se outras pessoas usam a mesma Wi‑Fi.

</div>

## 3. O painel

Na tela principal:

| Linha | O que mostra |
| --- | --- |
| 1, amarela | `Modo` e o modo atual |
| 2 | `Cerveja`: temperatura lida e temperatura pedida |
| 3 | `Refrig.`: temperatura da câmara e temperatura pedida. De tempos em tempos, essa linha mostra `Room`, a temperatura ambiente |
| 4 | O que o controle está fazendo, e o tempo |
| Faixa de baixo | Data e hora |

<img class="oled" src="images/displays-oled/oled-ambiente.png" alt="OLED mostrando temperatura ambiente">

*A terceira linha alterna entre a refrigeração e o ambiente.*

### Encoder

- **Girar**, fora do ajuste, troca a tela principal e a tela adicional.
- **Pressionar** entra no ajuste. O item em edição pisca.
- Com o modo piscando, gire para escolher o modo e pressione para confirmar.
- Em seguida pisca a temperatura pedida. Gire para mudar e pressione para gravar.
- Se ninguém mexer por cerca de 10 segundos, o ajuste é abandonado e o valor anterior permanece.

<div class="figuras-oled">
<figure>
<img class="oled" src="images/displays-oled/oled-ajuste-modo.png" alt="OLED no ajuste de modo">
<figcaption>Ajuste do modo. O valor em edição pisca.</figcaption>
</figure>
<figure>
<img class="oled" src="images/displays-oled/oled-ajuste-cerveja.png" alt="OLED no ajuste da cerveja">
<figcaption>Ajuste da temperatura da cerveja.</figcaption>
</figure>
<figure>
<img class="oled" src="images/displays-oled/oled-ajuste-refrig.png" alt="OLED no ajuste da refrigeração">
<figcaption>Ajuste da temperatura da câmara.</figcaption>
</figure>
</div>

## 4. A Interface Web

Abra a página pelo IP ou por **http://Fermentero.local**. O menu, no canto, leva às páginas:

| Página | Para que serve |
| --- | --- |
| **gráfico** | Temperaturas, densidade, pressão e estado ao longo do tempo |
| **modos de fermentação** | Escolher o modo, a temperatura e montar o perfil |
| **registros** | Gravar a fermentação, enviar para a nuvem e configurar o CraftBeerPi |
| **dispositivos** | Conferir sensores e saídas. O equipamento já vem configurado |
| **rede** | Wi‑Fi, nome, senha, visor e cópia das configurações |
| **densidade** | Densímetro, calibração e filtro da leitura |
| **Pressão** | Transdutor, calibração e controle de pressão |

Na página **gráfico** aparecem a temperatura da cerveja, a da refrigeração, o estado e, quando houver, densidade e pressão. Toque no número ao lado de **SG:** ou **OG:** para lançar uma densidade medida com densímetro.

<img class="web" src="images/web/01-grafico.png" alt="Página gráfico do Fermentero">

*Página **gráfico**: estado, temperaturas, densidade, pressão e a curva das últimas horas.*

Na página **rede** também ficam **Desligar LCD**, o modo de rede e **Setting Backup/Restore**, a cópia e a restauração das configurações. Mudança de nome, usuário, senha ou rede reinicia o controlador.

A página **dispositivos** lista o que está instalado. Não apague a EEPROM nem troque a função de um sensor ou de uma saída sem orientação da Brew Systems. Uma troca errada desliga o controle da refrigeração ou do aquecimento.

<img class="web" src="images/web/12-dispositivos.png" alt="Página dispositivos do Fermentero">

*Página **dispositivos**, só para conferir o que está instalado. Os pinos da figura são exemplo. Não altere sem orientação.*

## 5. Modos de temperatura

<div class="compacta" markdown="1">

Há quatro modos. O visor e a página **modos de fermentação** mostram o mesmo controle.

### Sensor da Cerveja

No visor: `Cerv. Const.` Na página: **Sensor da Cerveja**.

O Fermentero lê o sensor da cerveja e liga a refrigeração ou o aquecimento para manter a temperatura pedida. É o modo do dia a dia, quando a fermentação fica numa temperatura só.

### Sensor da Refrigeração

No visor: `Refrig. Const.` Na página: **Sensor da Refrigeração**.

O controle passa a olhar o sensor da câmara. Serve para segurar a refrigeração numa temperatura, sem usar o sensor da cerveja como referência.

### Perfil de Fermentação

No visor: `Perfil Ferm.` Na página: **Perfil de Fermentação**.

A temperatura pedida deixa de ser um número fixo. Ela segue as etapas montadas na página. O encoder escolhe esse modo, mas não monta o perfil.

### Desligado

No visor: `Desligado`. Na página: **Desligado**.

O Fermentero continua lendo os sensores e mostrando a página. Refrigeração e aquecimento ficam desligados.

<img class="web" src="images/web/05-modos-cerveja.png" alt="Página modos de fermentação no sensor da cerveja">

*Página **modos de fermentação**, no modo **Sensor da Cerveja**. O spunding fica na mesma página.*

<div class="figuras-oled quatro">
<figure>
<img class="oled" src="images/displays-oled/oled-cerveja-constante.png" alt="Modo cerveja constante">
<figcaption>Cerveja constante. A segunda linha mostra a temperatura lida e a pedida.</figcaption>
</figure>
<figure>
<img class="oled" src="images/displays-oled/oled-refrig-constante.png" alt="Modo refrigeração constante">
<figcaption>Refrigeração constante, com a câmara resfriando.</figcaption>
</figure>
<figure>
<img class="oled" src="images/displays-oled/oled-perfil.png" alt="Modo perfil de fermentação">
<figcaption>Perfil em andamento. <code>Wait to Cool</code> quer dizer que o controle espera para voltar a resfriar.</figcaption>
</figure>
<figure>
<img class="oled" src="images/displays-oled/oled-desligado.png" alt="Controle desligado">
<figcaption>Controle de temperatura desligado.</figcaption>
</figure>
</div>

### O que a última linha diz

| No visor | Significado |
| --- | --- |
| `Aguardando` | A temperatura está na faixa. Nada está ligado |
| `Wait to Cool` | Vai resfriar, mas ainda espera o tempo mínimo |
| `Wait to Heat` | Vai aquecer, mas ainda espera o tempo mínimo |
| `Cooling for` | Está resfriando |
| `Heating for` | Está aquecendo |
| `Temp. control OFF` | O controle está desligado |

<img class="oled" src="images/displays-oled/oled-aquecendo.png" alt="OLED aquecendo">

*Aquecimento em andamento.*

</div>

## 6. Perfil de fermentação

<div class="compacta" markdown="1">

O perfil é uma sequência de temperaturas ao longo da fermentação. Ele se monta na página **modos de fermentação**, não no encoder.

Há dois tipos de etapa:

- **Espera.** A temperatura fica no valor pedido até a condição da etapa se cumprir.
- **Rampa.** A temperatura caminha aos poucos até a etapa seguinte. A rampa entra sozinha entre duas esperas. Nela se informa só o tempo, em dias.

Na espera, o tempo em dias sempre entra. Ele desenha o gráfico e ajuda a estimar a etapa. Além do tempo, a etapa pode terminar por densidade:

| Função na página | A etapa termina quando |
| --- | --- |
| **Tempo** | Passa o número de dias |
| **Tempo E SG** | Passa o tempo e a densidade chega ao valor |
| **Tempo OU SG** | Passa o tempo, ou a densidade chega ao valor |
| **Tempo E Estável** | Passa o tempo e a densidade fica estável |
| **Tempo OU Dens. Estável** | Passa o tempo, ou a densidade fica estável |
| **SG E Estável** | A densidade chega ao valor e fica estável |
| **SG OU Estável** | A densidade chega ao valor, ou fica estável |
| **Todos** | Tempo, densidade e estabilidade, os três |
| **Outro** | Qualquer um dos três |

**SG** é a densidade. Pode ser o valor, como `1.012`, ou a atenuação em porcentagem, como `70%`. Para usar porcentagem, informe antes a densidade original, a **OG**.

**Estável** é o tempo, em horas, em que a densidade quase não muda. O máximo é 72 horas. Também dá para escrever `4@48`: a etapa avança quando a densidade muda 4 pontos ou menos em 48 horas. O limite do que conta como estável fica na página **densidade**, em **Limite da Densidade Estabilizada**.

Não use só a estabilidade. No começo a fermentação ainda não arrancou, e a densidade fica parada por muitas horas. Combine estabilidade com tempo ou com um valor de densidade.

O perfil usa a densidade já filtrada. Se a etapa depende de densidade, ligue o registro local antes de aplicar o perfil.

### Montar, guardar e aplicar

1. Abra **modos de fermentação**.
2. Escolha **Perfil de Fermentação**.
3. Informe a data e a hora de início, ou **Agora**.
4. Em cada etapa, informe a temperatura, o tempo e a função. **Adic.** inclui outra etapa. **Rampa** inclui a passagem gradual.
5. **Salvar** grava o perfil no controlador. **Salvar como** guarda uma cópia com nome, sem espaço e sem caractere especial.
6. **Aplicar** coloca o perfil em uso.

O botão ao lado de **Salvar como** abre a lista dos perfis guardados. Depois de carregar um perfil da lista, salve de novo antes de aplicar.

Ao aplicar, a página pede a OG. **Definir OG e Continuar** grava esse valor. **Ignorar** segue sem ele. Sem OG, não use condição em porcentagem.

<img class="web" src="images/web/06-perfil.png" alt="Perfil de fermentação na página">

*Perfil na página **modos de fermentação**: etapas, curva e botões de salvar e aplicar.*

Para acompanhar, deixe o modo em **Perfil de Fermentação**. O visor mostra `Perfil Ferm.` e a temperatura pedida da etapa atual. O gráfico mostra a curva.

</div>

## 7. Registros e gráficos

O gráfico da página inicial mostra as últimas horas, mesmo sem registro gravado. Para guardar a fermentação inteira, inicie um registro.

1. Abra **registros**.
2. Em **Registro Local**, escreva o nome. Não use espaço nem caractere especial.
3. Toque em **Iniciar registro**.
4. No fim, toque em **Parar registro**.

O Fermentero grava a temperatura a cada minuto. Cabem até 10 registros. Eles não se apagam sozinhos. Se a lista estiver cheia, apague um registro antigo.

**Download** baixa o arquivo. **Apagar** remove. O arquivo abre no computador com o visualizador de registros, numa página salva no computador.

<img class="web" src="images/web/07-registros.png" alt="Página registros do Fermentero">

*Página **registros**: registro local em andamento e arquivos salvos.*

Sem registro iniciado, a densidade lançada à mão some depois de algumas horas. Perfil que depende de densidade precisa do registro ligado.

**Write on Buffer Full** grava só quando a memória intermediária enche. No ESP32 isso poupa a memória. Se faltar energia antes dessa gravação, o trecho ainda não salvo se perde.

## 8. Envio de registros para a nuvem

O envio para a nuvem fica em **registros**, no bloco **Registro Remoto**. Ele manda as leituras para um serviço na internet. O controle da fermentação continua no Fermentero.

1. Marque **Habilitar**.
2. Em **Método**, escolha o serviço.
3. Preencha os dados que o serviço pede.
4. Informe o **Intervalo de registro**, em segundos.
5. Toque em **Atualizar**.

Serviços já preparados na página:

| Método | O que informar |
| --- | --- |
| **Brewfather** | O **ID** que o Brewfather mostra na configuração do BrewPiLess, e o nome do equipamento |
| **ThingSpeak** | A chave de escrita, **Write API Key** |
| **Brewer's Friend** | A chave e o nome da cerveja |
| **Ubidots** | Conta, token e nome do equipamento |
| **Generic HTTP** | O endereço e o formato pedidos pelo seu serviço |

<img class="web" src="images/web/08-nuvem.png" alt="Registro remoto na página registros">

*Bloco **Registro Remoto**. O ID da figura é só ilustração.*

No Brewfather, o intervalo mínimo é 900 segundos. Valor menor é elevado para 900.

O Fermentero envia por HTTP. Serviço que exige HTTPS não recebe esse envio.

A nuvem é opcional. Sem ela, o gráfico e o registro local continuam funcionando na rede da casa.

## 9. CraftBeerPi

O CraftBeerPi, no Raspberry, pode supervisionar o Fermentero. O perfil, as etapas e o registro oficial ficam no CraftBeerPi. O Fermentero continua lendo os sensores e ligando a refrigeração e o aquecimento. O CraftBeerPi manda só os valores pedidos: temperatura, e pressão ou umidade quando o passo tiver esses valores.

Na página **registros** do Fermentero, o bloco **Integração CraftBeerPi (BPL)** liga essa conversa na rede local. Não precisa de internet.

1. Deixe o Raspberry e o Fermentero na mesma rede, com o broker MQTT acessível aos dois.
2. Marque **Integração CBPi ativa**.
3. Informe o **ID do equipamento**. De fábrica: **Fermentero**. Tem de ser o mesmo nome cadastrado no CraftBeerPi.
4. Informe o IP do broker MQTT e a porta. De fábrica, a porta é 1883.
5. Deixe o prefixo **cbpi/bpl**, salvo se o cadastro do CraftBeerPi usar outro.
6. Toque em **Salvar integração CBPi**.

<img class="web" src="images/web/09-cbpi.png" alt="Integração CraftBeerPi na página registros">

*Bloco **Integração CraftBeerPi** na página **registros**. A integração começa desligada.*

Quando o CraftBeerPi assume, o visor mostra `Controle CBPi` e a página indica **Ativa (Controle CBPi)**. O Fermentero passa a obedecer a temperatura pedida pelo CraftBeerPi. Para voltar ao controle local, o CraftBeerPi encerra a supervisão, e o visor volta a mostrar o modo local.

<img class="oled" src="images/displays-oled/oled-controle-cbpi.png" alt="OLED em Controle CBPi">

*Visor sob supervisão do CraftBeerPi.*

Não ligue ao mesmo tempo o **MQTT Controle Remoto** e a integração CraftBeerPi. Os dois mandariam temperatura pedida e um atrapalharia o outro.

No CraftBeerPi, o cadastro do equipamento, os sensores **BPL** e a lógica **BPL Supervisor (MAZZA)** usam o mesmo ID. A página de equipamentos do plugin fica no Raspberry, não no Fermentero.

## 10. Densidade

A densidade aparece no gráfico e pode mandar no perfil e no spunding. A página **densidade** escolhe de onde vem a leitura.

### Lançamento manual

No gráfico, toque no número ao lado de **SG:** e informe a densidade medida e a temperatura da amostra. Para a OG, toque no número ao lado de **OG:**.

A OG serve para calcular atenuação e álcool. Lançar a OG não cria, sozinho, um ponto de SG. Se o registro começou na inoculação, lance a OG e lance também a SG.

Sem registro local, esses lançamentos somem depois de algumas horas.

### iSpindel

1. Na página **densidade**, escolha o iSpindel.
2. No iSpindel, use envio HTTP genérico. O endereço é o IP do Fermentero, ou `192.168.4.1` se o iSpindel entrar na rede própria do Fermentero. O caminho é `/gravity`.
3. Se o Fermentero for calcular a densidade pelo ângulo, ligue **Calculado pelo BrewPiLess** e informe os pontos de calibração: ângulo e densidade medida com densímetro.
4. **compensação de gravidade** soma ou subtrai um ajuste fino, quando o cálculo pelo ângulo está desligado.

<img class="web" src="images/web/10-densidade.png" alt="Página densidade com iSpindel">

*Página **densidade**, com o iSpindel selecionado.*

Para o iSpindel alcançar o Fermentero, a página **rede** pode ficar em **Station + AP**. Assim a rede própria continua no ar perto do fermentador.

<div class="figuras-oled">
<figure>
<img class="oled" src="images/displays-oled/oled-ispindel.png" alt="OLED com dados do densímetro">
<figcaption>Tela do densímetro, com o iSpindel ativo.</figcaption>
</figure>
<figure>
<img class="oled" src="images/displays-oled/oled-densidade-pressao.png" alt="OLED com densidade e pressão">
<figcaption>Tela adicional com densidade, pressão e IP.</figcaption>
</figure>
</div>

### Tilt e RAPT Pill

Na página **densidade**, escolha **Tilt** ou **RAPT Pill**. O Fermentero com ESP32 recebe o sinal Bluetooth, desde que o densímetro esteja perto. Tilt e iSpindel não ficam ativos ao mesmo tempo.

A temperatura do Tilt não deve comandar a fermentação. O sensor da cerveja continua sendo a referência do controle.

## 11. Pressão e spunding

A página **Pressão** liga o transdutor e mostra a leitura em PSI. O visor adicional também mostra `Pressure`, quando a pressão está ativa.

<img class="web" src="images/web/11-pressao.png" alt="Página pressão do Fermentero">

*Página **Pressão**: transdutor, calibração e controle de pressão.*

<img class="oled" src="images/displays-oled/oled-pressao.png" alt="OLED com a pressão">

*Tela adicional com a pressão e o IP.*

### Calibrar

A calibração corrige a leitura do transdutor. Faça com o fermentador despressurizado no primeiro passo.

1. Abra **Pressão** e marque **Ativar Transdutor de Pressão**.
2. Sem pressão, em 0 psi, toque em **Calibrando passo 1**.
3. Aplique uma pressão conhecida, de preferência perto do máximo de uso. Escreva esse valor em psi e toque em **Calibrando passo 2**.
4. Salve.

Depois disso, confira a leitura com um manômetro.

### Spunding

O spunding fecha o fermentador para a pressão subir com o gás da própria fermentação. O controle aparece na página **modos de fermentação** quando a válvula de CO₂ está configurada. O equipamento já sai com essa função preparada pela Brew Systems.

| Opção | O que faz |
| --- | --- |
| **Aberta Manual** | A válvula fica aberta |
| **Fechada Manual** | A válvula fica fechada |
| **Fechar depois de** | Fecha quando passa o tempo informado |
| **Fechar quando a densidade for menor que** | Fecha quando a densidade chega ao valor |

Com **Controle de Pressão** ligado, o Fermentero alivia a válvula se a pressão passar do valor pedido. A pressão pedida fica nessa mesma página.

Não deixe o fermentador fechado sem um caminho seguro de alívio. Acompanhe a pressão no começo do spunding.

## 12. Cuidados no uso

- Use Wi‑Fi 2,4 GHz.
- Troque a senha de fábrica e guarde a senha nova.
- Ligue **Sempre solicitar senha** se outras pessoas usam a mesma rede.
- Inicie o registro local antes de um perfil que depende de densidade.
- O perfil precisa da hora certa. Com internet, o Fermentero acerta a hora sozinho. Sem internet, use o acerto de hora na página quando ela pedir.
- Se faltar energia, o perfil continua, mas a hora pode atrasar o tempo em que o equipamento ficou desligado. Confira a data e a hora ao religar.
- Girar o encoder troca a tela. Pressionar entra no ajuste. O valor em edição pisca.
- Não troque sensores e saídas na página **dispositivos** sem orientação.
- Guarde uma cópia das configurações em **rede**, antes de mudar Wi‑Fi, senha ou densímetro.

## 13. Atualizar o firmware

Quando a Brew Systems enviar uma versão nova:

1. Na página **rede**, use **Setting Backup/Restore** e guarde o arquivo da cópia.
2. Abra **http://Fermentero.local:8008/systemupdate**, ou o IP do Fermentero com a porta **8008**.
3. Entre com o usuário e a senha do equipamento.
4. Envie o arquivo `.bin` indicado para o Fermentero PRO-32 e espere reiniciar.
5. Confira o modo, a temperatura pedida e a conexão Wi‑Fi.

<img class="web" src="images/web/03-rede.png" alt="Página rede com o botão de backup">

*Na página **rede**, **Backup/Restore** guarda e restaura as configurações.*

Não desligue o equipamento durante a gravação. Se a página de atualização não abrir, fale com a Brew Systems antes de tentar outro arquivo.

## 14. Instalação e dados técnicos

Os sensores entram pelos conectores Mike. As saídas e a alimentação saem pelos prensa-cabos de baixo. A figura da página seguinte mostra essas ligações.

### Conectores Mike

Olhe a face de cada conector, com a chaveta para cima.

- **Sensor de pressão**, no lado esquerdo: **GND** no pino de cima à esquerda, **5 V** no pino de cima à direita e **DATA** no pino de baixo.
- **Sensores de temperatura DS18B20**, no lado direito: **GND** no pino de cima à esquerda, **3,3 V** no pino de cima à direita e **DATA** no pino de baixo.

### Saídas e alimentação

- **Saída da válvula de spunding:** 127/220 V, no prensa-cabo da esquerda.
- **Fase da refrigeração:** fio azul.
- **Neutro ou fase:** fio amarelo com listra verde. É o fio comum das duas saídas.
- **Fase do aquecimento:** fio marrom.
- **Alimentação:** 127/220 V, no prensa-cabo da direita.

As saídas usam a mesma tensão da alimentação. Não altere a ligação interna.

<p class="figura-instalacao">
<img class="instalacao" src="images/instalacao/instalacao-eletrica.png" alt="Instalação elétrica do Fermentero PRO-32, com os conectores Mike e as saídas">
<em>Instalação elétrica: conector Mike do sensor de pressão à esquerda, conector Mike dos sensores DS18B20 à direita, saídas e alimentação embaixo.</em>
</p>
