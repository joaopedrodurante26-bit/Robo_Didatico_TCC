# Robô Didático — TCC

Firmware e documentação de um robô móvel didático desenvolvido como projeto de Trabalho de Conclusão de Curso.

> **Status:** em desenvolvimento. Este repositório documenta a implementação atual; características e resultados ainda precisam ser validados no robô físico.

## Sobre o projeto

O robô é controlado por um ESP32 e seu firmware está organizado em módulos para controle, motores, sensores, comunicação e diagnóstico. O código inclui interface Wi‑Fi com servidor web, console de comandos e leitura de sensores.

O objetivo educacional, o público-alvo e o problema que o projeto pretende resolver serão descritos aqui após a definição do escopo do TCC.

## Funcionalidades implementadas no firmware

- Controle de dois motores com PWM e movimentos diferenciais.
- Leitura de encoders por interrupção.
- Leitura do sensor ultrassônico HC‑SR04, com validação, calibração e filtros.
- Leitura da IMU MPU6050 por I²C.
- Interface Wi‑Fi em modo Access Point e servidor web embarcado.
- Console de comandos pela serial e pela interface web.
- Modos de operação definidos no firmware: ocioso, manual, autônomo e calibração.
- Registro de eventos, diagnóstico e armazenamento em LittleFS.

A existência de um modo no firmware não significa, por si só, que o comportamento correspondente esteja concluído. O comportamento autônomo e o modo de calibração devem ser descritos conforme forem implementados e verificados.

## Hardware

A configuração de pinos do firmware indica conexões para:

| Componente | Interface indicada no código |
|---|---|
| ESP32 | placa configurada como `nodemcu-32s` |
| Driver de motores | sinais PWM e direção para dois motores |
| Encoders | entradas digitais com interrupção |
| HC‑SR04 | pinos TRIG e ECHO |
| MPU6050 | I²C |

**Completar com a montagem física:** modelo exato da placa, driver, motores, alimentação, chassi, rodas, lista de materiais, diagrama de ligações e fotos. A configuração de pinos deve ser conferida com o hardware montado antes de replicar o projeto.

## Organização do código

- `src/main.cpp` — inicialização e ciclo principal do firmware.
- `src/motores/` — acionamento dos motores e funções de movimento.
- `src/controle/` — conversão dos comandos de joystick em velocidades diferenciais.
- `src/sensores/` — encoders, sensor ultrassônico, IMU e processamento de leituras.
- `src/robot/` — modos de operação e atualização central do robô.
- `src/wifi/` — Access Point, servidor web e diagnóstico de rede.
- `src/testes/` — console e comandos de teste e diagnóstico.
- `src/config/` — pinos e parâmetros do firmware.
- `data/` — arquivos da interface web e mensagens de ajuda carregados no sistema de arquivos.

## Requisitos de desenvolvimento

- Visual Studio Code com a extensão PlatformIO, ou PlatformIO Core.
- Placa ESP32 compatível com a configuração `nodemcu-32s`.
- Componentes listados na seção de hardware.
- Cabo USB para gravação e monitoramento serial.

As bibliotecas do projeto estão declaradas em `platformio.ini`.

## Compilar e gravar

Na raiz do projeto, com o PlatformIO instalado:

```sh
pio run
pio run -t upload
pio run -t uploadfs
pio device monitor
```

O monitor serial está configurado para **115200 baud**. A tarefa `uploadfs` grava os arquivos da pasta `data/` no LittleFS; a interface e os comandos que dependem desses arquivos precisam dessa etapa.

## Testes e validação

O repositório contém um teste de integração para os motores. Ele aciona o hardware, mas ainda não comprova automaticamente que o robô se deslocou como esperado.

Adicionar nesta seção os procedimentos e resultados medidos para:

- sentido de rotação e resposta dos motores;
- contagem dos encoders e repetibilidade;
- distância do HC‑SR04 em diferentes condições;
- leituras da IMU;
- comunicação Wi‑Fi e resposta da interface web;
- parada de segurança diante de obstáculo;
- autonomia e duração da bateria.

Registrar condições, instrumentos, quantidade de repetições e limitações dos testes.

## Documentação do TCC

A documentação acadêmica será organizada em `docs/tcc/`, cobrindo:

1. Contexto, problema e justificativa.
2. Objetivo geral e objetivos específicos.
3. Fundamentação teórica.
4. Requisitos e metodologia.
5. Projeto eletrônico, mecânico e de software.
6. Implementação.
7. Procedimentos de teste.
8. Resultados e discussão.
9. Conclusão e trabalhos futuros.
10. Referências e apêndices.

## Segurança

Teste movimentos com o robô apoiado ou em uma área livre, mantenha acesso à alimentação e valide a parada antes de operar perto de pessoas ou objetos. Confirme a tensão compatível do HC‑SR04 e do ESP32 conforme os módulos utilizados na montagem.

## Licença

A licença do projeto ainda precisa ser definida.