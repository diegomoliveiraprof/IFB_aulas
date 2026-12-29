### Roteiro da Prática 03 (Aula3) — Laboratório de Cabeamento Estruturado e Crimpagem UTP

### **Objetivo**

Reconhecer os elementos passivos de uma infraestrutura de cabeamento estruturado, confeccionar um *patch cord* UTP funcional no padrão **T568B**, diagnosticar falhas de pinagem no testador e validar a conectividade física em um switch.   

> **Importante:** Antes de liberar a senha do questionário no Moodle nos 40 minutos finais, apresente ao docente o cabo etiquetado e validado no testador eletrônico (LEDs 1 a 8 em sequência) junto à **Tabela de Coleta** preenchida.

#### Etapa 1 — Reconhecimento da Infraestrutura Física

1. Observe o rack/patch panel demonstrativo (ou as peças disponibilizadas na bancada) e identifique:
   - As marcações impressas na capa externa do cabo UTP (categoria `CAT.5e ` ou `CAT.6`, tipo de condutor e metragem);
   - As três funções do **alicate de crimpar**: lâmina de corte, lâmina de decapagem e matriz de prensagem do conector RJ-45.   

#### Etapa 2 — Preparação e Alinhamento dos Pares no Padrão T568B

1. Corte um segmento de aproximadamente **1,5 metro** de cabo UTP (deixando margem caso precise refazer uma das pontas).   
2. Utilize o decapador para remover cerca de **2,5 a 3,0 cm** da capa plástica externa em uma das extremidades, tomando cuidado para **não ferir o isolamento colorido** dos condutores internos de cobre.   
3. Separe os 4 pares trançados e desfaça o trançamento apenas na ponta exposta (**máximo permitido por norma: 13 mm** dentro do conector, para evitar diafonia/*crosstalk*).   
4. Alinhe os 8 condutores lado a lado, bem esticados e planos, na sequência exata do padrão **ANSI/TIA-568B** (da esquerda para a direita, observando o conector RJ-45 com os contatos dourados voltados para você e a trava plástica para baixo):
   - **Pino 1:** Branco / Laranja
   - **Pino 2:** Laranja
   - **Pino 3:** Branco / Verde
   - **Pino 4:** Azul
   - **Pino 5:** Branco / Azul
   - **Pino 6:** Verde
   - **Pino 7:** Branco / Marrom
   - **Pino 8:** Marrom
5. Com o alicate, apare as pontas dos 8 fios em linha reta, deixando cerca de **1,3 cm** de comprimento uniforme para fora da capa externa.   

#### Etapa 3 — Crimpagem e Inspeção Mecânica

1. Segurando firmemente os fios alinhados na ordem T568B, deslize-os para dentro do conector RJ-45 até que todos toquem a parede frontal interna.
2. **Inspeção visual obrigatória antes de crimpar:**
   - Olhando pela frente transparente do conector, confirme se as **8 pontas de cobre** encostaram no fundo;
   - Verifique se a **capa externa do cabo** entrou além da trava plástica interna do conector (garantindo o alívio de tensão mecânica);
   - Confira novamente a sequência de cores da esquerda para a direita (Pinos 1 a 8).
3. Insira o conector na cavidade do alicate de crimpar e aperte com firmeza até o fim do curso para cravar os contatos metálicos e prender a trava da capa.
4. Repita todo o processo na outra extremidade do cabo utilizando o **mesmo padrão T568B**, formando um **cabo direto (\*straight-through\*)**.   

#### Etapa 4 — Teste de Continuidade, Link Real e Visto Docente 

1. **Teste no Testador Eletrônico:**
   - Conecte uma ponta do seu *patch cord* na unidade principal (`Master`) e a outra na unidade remota (`Remote`) do testador;
   - Ligue o equipamento e observe a sequência de acendimento dos LEDs: os indicadores **1, 2, 3, 4, 5, 6, 7 e 8** devem acender em ordem idêntica e simultânea em ambas as unidades.
   - *Caso algum LED não acenda (circuito aberto) ou acenda fora de ordem (par invertido), corte o conector defeituoso e refaça a terminação.*
2. **Teste Funcional na Bancada:**
   - Desconecte temporariamente o cabo de rede da sua estação, conecte-a ao switch da bancada usando o **cabo recém-crimpado** e verifique o acendimento do LED de link na porta do switch;
   - Abra o terminal e execute `ping -c 4 <IP_DO_GATEWAY>` (ou `ping -n 4` no Windows) para comprovar a transmissão real de dados.   
3. **Validação:** Etiquete seu cabo com seu nome, apresente o funcionamento ao professor na bancada para obter a senha de acesso e responda individualmente ao questionário no Moodle.

#### Tabela de Coleta de Bancada (Preencher antes de abrir o Moodle)

| **Etapa / Verificação**                                      | **Resultado Obtido**                             |
| ------------------------------------------------------------ | ------------------------------------------------ |
| Categoria impressa na capa do cabo utilizado (`Cat5e` / `Cat6`) |                                                  |
| Padrão de pinagem aplicado nas duas pontas (`T568B` / `T568B`) | Cabo tipo: ______________________                |
| Capa externa presa sob a trava plástica nas duas pontas? (`Sim` / `Não`) |                                                  |
| Sequência de LEDs exibida no testador eletrônico             | `1 - 2 - 3 - 4 - 5 - 6 - 7 - 8` (`OK` / `Falha`) |
| LED da porta do switch acendeu e o `ping` respondeu com 0% de perda? |                                                  |

