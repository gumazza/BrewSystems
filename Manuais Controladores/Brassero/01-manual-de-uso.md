# Brassero — manual de uso

Rascunho da parte de software. Explica como manusear o controlador pela tela e pela página do celular ou do computador.

Antes da primeira brassagem, faça o Auto-PID. O passo a passo está no capítulo 5.

Ainda não descreve instalação elétrica, ligações nem peças. Esses capítulos entram numa revisão seguinte, depois de aprovados.

O visor do Brassero tem quatro linhas. A linha de baixo muda o tempo todo: ela diz o que cada botão faz naquela tela. Sempre leia essa linha antes de apertar.

```
+--------------------+
|     BRASSERO       |
| IP:192.168.0.15    |
|                    |
| --- MANU AUTO MENU |
+--------------------+
```

O endereço IP do exemplo é só ilustração. O seu aparece no visor depois que o controlador entra na rede da casa.

## 1. As duas formas de comandar

Dá para fazer a brassagem inteira nos quatro botões do painel. Dá também para acompanhar e comandar pela página, no celular ou no computador.

Os quatro botões da página são os mesmos do painel, da esquerda para a direita:

| Posição | No painel | Na página |
| --- | --- | --- |
| 1 | Sobe | Up |
| 2 | Desce | Down |
| 3 | Inicia | Iniciar |
| 4 | Entra | Entrar |

Um toque curto é uma ordem. Segurar cerca de um segundo é outra ordem, quando a tela permitir. Segurar Sobe ou Desce acelera a mudança de um número.

Apertar **Sobe e Desce juntos** abandona o que estiver em andamento, desliga o aquecimento e a bomba e volta para a tela inicial. A brassagem interrompida desse jeito não continua sozinha. Use só quando quiser parar de verdade.

Se as letras do visor embaralharem, aperte **Sobe, Desce e Iniciar juntos**. A tela é redesenhada.

Comandar o aquecimento à distância, longe do equipamento, exige alguém por perto. O fogo e a bomba continuam obedecendo à página.

## 2. Primeiros passos

Ao ligar, o visor mostra que está conectando. Em seguida aparece a tela inicial.

### Entrar na rede do estabelecimento

1. No celular, entre na rede Wi-Fi de nome **brassero**. A senha de fábrica da rede é **brew*brass**.
2. Abra o navegador em **http://192.168.4.1/**
3. Se a página pedir usuário e senha, use o usuário **brassero** e a senha **brew*brass**.
4. Abra a aba **Rede**, toque no nome da rede e escreva o nome e a senha da Wi-Fi da casa.
5. Confirme. Quando o controlador entrar, o visor mostra o endereço IP, no formato `IP:192.168.0.15`.

Se a lista mostrar poucas redes e a da casa não aparecer, escreva o nome e a senha nos campos mesmo assim. A pesquisa do controlador não lista todas as redes do ambiente.

O celular costuma entrar na rede **brassero** com mais facilidade do que alguns computadores. Se o computador não associar, faça o passo da rede pelo celular. Depois que o IP aparecer no visor, o computador abre a página por esse endereço, já na Wi-Fi da casa, sem precisar da rede **brassero**.

A troca de nome, usuário ou senha da página passa a valer depois de desligar e ligar o controlador. Troque a senha de fábrica na aba **Rede** no primeiro uso.

## 3. A tela inicial

```
+--------------------+
|     BRASSERO       |
| IP:192.168.0.15    |
|                    |
| --- MANU AUTO MENU |
+--------------------+
```

| O que está escrito | Botão | O que faz |
| --- | --- | --- |
| --- | Sobe | Nada nesta tela |
| MANU | Desce | Abre o modo manual |
| AUTO | Iniciar | Começa a brassagem automática |
| MENU | Entrar | Abre os ajustes |

O menu tem cinco entradas. Sobe e Desce mudam o item. Entrar abre. Para voltar à tela inicial, aperte Sobe e Desce juntos.

| Item do menu | Para que serve |
| --- | --- |
| PID -- PWM | Valores de P, I e D. O Auto-PID grava os primeiros. O ajuste fino vem com o uso. |
| PARAMETROS | Unidade, fervura, bomba em cada fase e perguntas que o controlador faz no meio da brassagem |
| CONFIG AUTOMATICO | Temperaturas, tempos, lúpulos e fervura da receita |
| Config Controlador | Avisos sonoros, partida da bomba e água de sparge |
| Config. Sensor | Qual sensor mede cada etapa, quando há mais de um |

## 4. Modo manual

Serve para esquentar água na mão, experimentar a bomba ou segurar uma temperatura sem seguir uma receita.

```
+--------------------+
|    MODO MANUAL     |
|                    |
|                    |
| +  -   Aquec Bomba |
+--------------------+
```

- **+** e **-** mudam a temperatura desejada. Segurar acelera.
- **Aquec** liga e desliga o aquecimento.
- **Bomba** liga e desliga a bomba.
- O tempo começa a contar quando a temperatura chega no valor pedido. Se você mudar a temperatura em cerca de um grau, a contagem recomeça.
- **Aquec** junto com **Bomba** abre um tempo regressivo. Ajuste com Sobe e Desce e confirme apertando os dois de novo. A contagem regressiva começa quando a temperatura é atingida. No fim, o controlador apita e o tempo passa a contar para a frente.
- **Desce** junto com **Aquec** liga ou desliga o aquecimento da água de sparge, se essa função estiver ativa no menu.

Para sair, aperte Sobe e Desce juntos. O aquecimento e a bomba desligam.

## 5. Auto-PID, antes da primeira brassagem

O Auto-PID encontra os primeiros valores de P, I e D para a panela deste equipamento. Sem esse passo, o aquecimento da mostura ainda não está calibrado para o volume de água que você usa.

Faça isso uma vez, antes de iniciar uma brassagem. Repita se trocar a panela, a resistência ou o volume habitual de água.

1. Conecte o cabo da resistência, ou os cabos, se houver mais de uma. Coloque cada sensor no poço térmico correspondente.
2. Encha a panela de mostura até o nível de água das suas brassagens.
3. Ligue o equipamento e abra o **Modo Manual** (botão **MANU** na tela inicial).
4. Com **+** e **-**, deixe o setpoint em cerca de **65°C**.
5. Aperte **Aquec** e **Bomba**. Os dois precisam estar ligados.
6. Quando a temperatura chegar a cerca de **60°C**, segure o botão **Aquec** por alguns segundos.

O visor pergunta:

```
Tune PID? Nao  Sim
```

**Nao** volta ao modo manual. **Sim** entra no Auto-PID. O título da tela passa a ser **PID Auto Tune**.

Nesse instante o aquecimento e a bomba desligam só para a pergunta. Ao confirmar **Sim**, o aquecimento volta sozinho e a bomba continua desligada. Se a circulação deve ficar como numa mostura, aperte **Bomba** uma vez. A linha de baixo mostra **Sair** e **Bomba**. Depois disso, não mexa em mais nada até o processo terminar. O controlador apita e volta ao modo manual, já com os valores gravados.

Se der erro, repita desde o enchimento da panela até concluir.

Com o tempo, vale estudar o que P, I e D fazem num controle de temperatura. O ajuste fino desses números fica no menu **PID -- PWM** e na aba **Configurações** da página.

## 6. Montar a receita no controlador

A receita automática fica gravada. Se a próxima brassagem for igual, não é preciso digitar de novo. Também dá para carregar uma receita pela página, no capítulo 9.

No painel: tela inicial, **MENU**, item **CONFIG AUTOMATICO**.

A linha de baixo guia a digitação. Em geral:

- **SOBE** e **DESCE** mudam o número
- **Feito** encerra aquela lista
- **Prox** ou **>>** inclui mais uma etapa

A ordem é esta:

1. Temperatura da água de início, a água em que o malte vai entrar. No visor, **Mash In**.
2. Temperatura do primeiro descanso de mostura e, em seguida, o tempo em minutos.
3. **Feito** se esse for o último descanso. **Prox** se houver outro. Dá para ter até seis descansos.
4. Temperatura e tempo do **Mash Out**, o descanso final antes de tirar o malte.
5. Quantidade de adições de lúpulo, o tempo de **Fervura** e o minuto de cada **Lupulo**.
6. Sessões de **HopStand**, se quiser avisar lúpulo depois que a fervura acabar. Cada sessão tem uma temperatura para avisar, uma temperatura para segurar e o tempo. Dá para ter até cinco sessões. Se não quiser aquecer nessa fase, deixe a temperatura de segurar bem baixa. Para segurar um valor certo, use o mesmo número nas duas temperaturas.

Nomes que podem aparecer nos descansos: Fitase, Glucanase, Protease, Amilase, Mash Out, Fervura, HopStand, Resfriamento, Whirlpool.

## 7. Conduzir a brassagem automática

Na tela inicial, aperte **AUTO**.

O controlador segue a receita e apita quando precisa de você. A linha de baixo mostra a resposta. **SIM**, **NAO**, **Sair** e **Ir** estão escritos nessa linha.

### Antes de aquecer

Pode aparecer uma destas perguntas, nesta ordem, conforme os ajustes:

1. **Retomar Processo?** — só se uma brassagem anterior foi interrompida por falta de energia e ficou gravada. **Sim** continua de onde parou. **Nao** começa outra.
2. **Aguardando Litrero** — só se a opção de iniciar pelo Litrero estiver ligada. O capítulo 8 explica.
3. **Atrasar Inicio?** — **SIM** deixa marcar um atraso, de 15 em 15 minutos. **Ir** começa na hora. **Sair** desiste. Se o atraso estiver desativado nos parâmetros, essa pergunta não aparece.
4. **Adicionou Agua?** — confirme só com a água já na panela.

### Água de início e malte

O controlador aquece até a temperatura de Mash In. Enquanto essa água esquenta, a linha de baixo é:

```
+  -   Pausa Bomba
```

**+** e **-** corrigem a temperatura. **Pausa** interrompe. **Bomba** liga ou desliga a circulação.

Ao chegar, o controlador apita e pergunta se pode seguir.

Se a pergunta de malte estiver ativa, o visor mostra **Adicionou Malte**. Confirme quando o malte estiver na panela. Nessa tela, o outro botão liga e desliga a bomba, para circular enquanto você mexe.

### Mostura

As três linhas de cima mostram a etapa, a temperatura e o tempo. A de baixo, nos descansos, fica assim:

```
+  -  Bomba Avanca
```

- **+** e **-** corrigem a temperatura da etapa.
- Um toque em **Bomba** liga ou desliga a circulação.
- Segurar **Bomba** pausa. O tempo, o aquecimento e a bomba param. O visor indica **Pausa**. Aperte de novo o botão indicado para continuar.
- Segurar **Avanca** abre **Avancar/Pular?**. **MAIS** deixa a etapa passar do tempo e continuar contando. **Pula** vai para a próxima. **Volta** volta para a mostura sem mudar nada.
- Quando a etapa está em tempo extra, aparece um sinal de mais. Segurar **Avanca** e escolher pular encerra esse tempo extra.

O tempo do descanso só começa a descer depois que a temperatura chega. Perto do fim, o controlador apita.

### Teste de iodo

Se não estiver marcado para pular, ao terminar o último descanso e antes do mash out o visor mostra **TESTE IODO**.

- **M.Out** segue para o mash out, quando a conversão já acabou.
- **Ext** volta ao último descanso para dar mais tempo.

### Tirar o malte e ferver

Depois do mash out, o visor pede **Removeu Malte**. Confirme com o cesto já fora.

Na fervura, **+** e **-** ajustam a temperatura ou a força do aquecimento, conforme o momento. O controlador apita na hora de cada lúpulo. **Iniciar** junto com **Entrar** permite corrigir o tempo de fervura: o número pisca, e qualquer botão confirma.

### Depois da fervura

Se houver HopStand, o controlador avisa o lúpulo e conta o tempo daquela sessão.

Em seguida pode pedir o resfriamento (**INICIO RESFRI.**) e, se estiver configurado, o **WHIRLPOOL**.

No fim, o visor mostra **Processo Brassagem** e **Finalizado**.

## 8. Iniciar pelo Litrero

O Litrero é o controlador de volume. Com a opção ligada, o Brassero espera o enchimento terminar antes de aquecer.

Na página, em **Configurações**, procure **Iniciar pelo Litrero** e deixe em sim.

Ao apertar **AUTO**, o visor fica assim, com aquecimento e bomba desligados:

```
+--------------------+
|  MODO AUTOMATICO   |
| Aguardando Litrero |
|                    |
| ---  ---  Pular ---|
+--------------------+
```

Quando o Litrero conclui o volume, a brassagem entra na água de início e a bomba liga.

**Pular** não espera o Litrero e segue a brassagem mesmo assim.

Sobe e Desce juntos saem dessa espera e voltam à tela inicial. Se faltar energia durante a espera, o controlador também volta à tela inicial e não retoma sozinho.

## 9. A página

Abra o endereço IP que está no visor, ou **http://brassero.local** no celular e no computador que encontrem esse nome. Use Chrome ou Safari.

Usuário de fábrica: **brassero**. Senha de fábrica: **brew*brass**.

### Controle

É a tela de trabalho. Mostra um espelho do visor, os quatro botões, o aquecimento, a bomba, a temperatura, o valor pedido e o tempo.

O gráfico desenha a temperatura. A área do gráfico é cinza clara. Os números fora do gráfico ficam claros, por causa do fundo escuro da página.

Durante a brassagem o gráfico é atualizado cerca de uma vez por minuto. Fora dela, a leitura na tela se move mais rápido.

### Configurações

Os mesmos ajustes do menu do painel, em lista. Dá para exportar uma cópia e importar de novo. Faça isso antes de mudar muita coisa, para ter como voltar.

Itens que o cervejeiro costuma mudar em **PARAMETROS**:

| Ajuste | Efeito |
| --- | --- |
| Unidade de temperatura | Graus Celsius ou Fahrenheit |
| Temp. Fervura | Temperatura que o controlador trata como fervura |
| Atrasar início | Liga ou tira a pergunta de atraso |
| Bomba na mostura, no mash out e na fervura | Circula ou não em cada fase |
| Bomba antes do mash in | Liga a bomba enquanto a água de início esquenta |
| Desligar bomba | Temperatura em que a bomba para |
| Pular adicionar malte | Segue para o descanso sem perguntar |
| Pular remover malte | Segue para a fervura sem perguntar |
| Pular teste de iodo | Não pede o teste |
| Tempo do iodo | Quanto tempo espera o teste |
| Whirlpool | Desligado, antes de resfriar ou depois de resfriar |
| Aquecimento só com bomba | Desliga o fogo se a bomba não estiver girando |
| Iniciar pelo Litrero | Espera o enchimento do Litrero antes de aquecer |

Em **Config Controlador** ficam o som ao apertar botão, os pulsos para escorvar a bomba e o aquecimento da água de sparge. O sparge esquenta a água de lavagem do malte. A temperatura desejada e a folga em torno dela também ficam nesse grupo, quando o controle de temperatura do sparge está ligado.

Em **Config. Sensor**, cada sensor ganha um número. Depois se escolhe qual sensor manda na temperatura e qual só aparece no visor, em cada fase. A leitura que manda no controle é a de cima, ou a da esquerda.

Os números de **PID -- PWM** seguram a temperatura na mostura. Na fervura o aquecimento fica ligado até ferver e, depois disso, segue a força marcada em **PWM Fervura**. Os primeiros valores saem do Auto-PID, no capítulo 5. O ajuste fino de P, I e D é feito aqui, depois de entender o que cada um faz.

### Processos

Mostra e edita a receita automática: tempos, temperaturas e lúpulos, o mesmo conteúdo de **CONFIG AUTOMATICO**.

### Receitas

Importa um arquivo BeerXML. Para virar brassagem, o arquivo precisa ter o tempo de fervura e o perfil de mostura. As adições de lúpulo viram os horários de lúpulo. Se houver mais de uma receita no arquivo, escolha qual usar.

**Brew** carrega essa receita no processo automático. **Save** guarda no controlador. O nome gravado não leva espaço nem caractere especial e tem no máximo 28 letras. Gravar com um nome que já existe substitui a receita antiga.

Dá para brassar sem gravar. A temperatura de mash in mostrada depende das opções da página no momento em que a receita é aberta.

### Registros

Lista as brassagens gravadas, para consultar o gráfico e os eventos depois.

### Rede

Nome da rede do controlador, usuário, senha e a Wi-Fi da casa. Também mostra o sinal.

## 10. Cuidados no uso

- Leia a linha de baixo do visor. O mesmo botão muda de função a cada tela.
- Sobe e Desce juntos cancelam a brassagem e desligam aquecimento e bomba.
- Confirme **Adicionou Agua?** e **Adicionou Malte** só quando a panela estiver pronta.
- Na pausa, o aquecimento fica desligado até você continuar.
- Guarde uma cópia das configurações antes de experimentar ajustes.
- Faça o Auto-PID antes da primeira brassagem, com a panela no nível de água habitual.

## 11. O que este manual ainda não cobre

Ficam para uma parte seguinte, com a sua aprovação:

- instalação do equipamento
- ligações elétricas
- sensores, bomba e aquecedores como hardware
- atualização do programa do controlador
