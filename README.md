Projeto Prático: Interruptor (Toggle) para LED

Este projeto demonstra como usar um botão para ligar e desligar um LED, fazendo com que ele se comporte como um interruptor de luz convencional.

Esquema de Circuito: 

O circuito implementa um sistema de controle de um Diodo Emissor de Luz (LED) por meio de um botão tátil (pushbutton) utilizando o microcontrolador Arduino. A montagem explora o resistor de pull-up interno do Arduino para o tratamento do sinal do botão, simplificando a fiação ao eliminar a necessidade de um resistor externo.

Entrada Digital (Botão Tátil): 

O aspecto mais notável é o uso do resistor de pull-up interno do Arduino.

Conexão: O pino digital D5 do Arduino é conectado a um terminal do botão. O terminal oposto é ligado diretamente ao GND (Terra).

Função do Pull-Up: Ao configurar o pino D5 com o pull-up interno ativado, o próprio Arduino garante que o pino esteja em estado lógico ALTO (HIGH) quando o botão está solto (estado de repouso). Isso elimina a necessidade de um resistor físico externo.

Ação: Quando o botão é pressionado, ele conecta o pino D5 diretamente ao GND, forçando o estado lógico para BAIXO (LOW).

Resultado: O código do Arduino lê um estado HIGH (solto) ou LOW (pressionado) no pino D5.

Saída Digital (LED):

A seção de saída controla o LED com segurança

Conexão: O pino digital D6 do Arduino se conecta a um resistor de 220 Ω. Este resistor se conecta ao ânodo (perna longa) do LED. O cátodo (perna curta) do LED é conectado ao GND.

Função do Resistor: O resistor de 220 Ω é essencial para limitar a corrente que flui através do LED. Isso protege tanto o LED de queimar por excesso de corrente quanto o pino D6 do Arduino de ser danificado.

Controle: O Arduino define o pino D6 como, HIGH (Tensão Alta): O LED acende e LOW (Tensão Baixa/GND): O LED apaga.

Conclusão:

O esquema é uma configuração padrão de E/S digital, otimizada pela utilização do recurso interno de pull-up do Arduino para o botão, o que simplifica a fiação e economiza um componente externo. O resistor de 220 Ω permanece obrigatório para proteger o LED na saída.


