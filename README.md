Kethelyn Rocha RM:574016 Anna Luiza Carvalhaes RM:573330

O código gerencia o monitoramento de uma missão espacial utilizando uma estrutura (struct) para agrupar os dados de temperatura, energia e comunicação, salvando cada registro de forma sequencial em um vetor com capacidade para até 50 leituras. O fluxo principal é controlado por um menu interativo baseado no laço do-while e na estrutura switch, que direciona o usuário para as funções específicas de cadastro, listagem ou análise, garantindo que o programa rode continuamente até que a opção de encerramento seja digitada.

A inteligência do sistema reside nas validações lógicas executadas antes e durante o processamento dos dados. Na inserção, o programa impede o estouro de memória ao checar se o limite do vetor foi atingido, enquanto nas funções de exibição e diagnóstico, laços for fazem a varredura automática apenas nas posições efetivamente preenchidas.

Por fim, uma série de condicionais if/else analisa os parâmetros operacionais, disparando alertas visuais baseados em limiares críticos:

Temperatura: Dispara alertas de emergência caso a temperatura ultrapasse 80°C ou seja menor que -20°C. O sistema de alerta também é ativado se a temperatura estiver maior que 40°C ou abaixo de 0°C, indicando instabilidade térmica.

Energia: Caso o nível caia abaixo de 50%, o sistema avisa que a energia está baixa/instável; se cair abaixo de 20%, o alerta é intensificado para indicar modo de economia de energia, tornando-se crítico abaixo de 10%.

Comunicação: O sistema identifica instantaneamente a ausência de sinal (valor 0) e aciona o alerta de falha de conectividade.
