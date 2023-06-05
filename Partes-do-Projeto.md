
Abordaremos a visão das partes do projeto, apresentando o que cada parte faz

# Leitor Desktop
Leitor permite conectar diretamente o equipamento a um PC, realizando o monitoramento do ambiente, passando as informações coletadas para o serviço na nuvem (Plugin Wordpress)

## Lista de componentes
* Arduino nano
* DHT 22
* Display 16x2 I2C
* Leitor Geiser mythtiger/CN V1.1

## PinOUT
* DHT22  4
* GEIGER_COUNTER_PIN  3
* LCD I2C pinos

## Status do Projeto
O Status deste projeto é de concluído, podendo ser baixado e instalado em qualquer PC/Windows.

## Requerimento
Windows 7 ou superior, 4Gb de Ram e HD com no minimo 10 Gb livres.

# Leitor Ethernet
Leitor autônomo conecta-se diretamente via ethernet da instituição, passando os dados lidos através para o software de Gestão.

## Lista de componentes
* Arduino UNO
* Display 16x2
* Ethernet Shield
* Leitor Geiser mythtiger/CN V1.1

## PinOUT
GEIGER_COUNTER_PIN  3
LCD I2C pinos
Ethernet Fixado em Shield


## Status do Projeto
O Status deste projeto é de concluído.



# Software de Gestão de Monitoramento (plugin wordpres)
Conecta todos os equipamentos, permitindo registrar os valores coletados e obter informações estatísticas do ambiente.


## Status do Projeto
O Status deste projeto é de concluído. Pode ser instalado em Wordpress, foi testado e homologado na versão 6.2 do wordpress, porem é possível haver compatibilidade em versões anteriores. Porem sem garantia.

# Dosímetro Individual
Tem o intuito de aferir leituras de radiação individual.

## Status do Projeto
Foram feitos estudos de FTLab Smart Geiger (FSG-001), porem o mesmo foi invalidado.
Leitor somente seria eficiente se apresentado em ângulo reto, leituras em ângulo não seriam possíveis. Invalidando a funcionalidade deste como dosimetro.
Outra dificuldade foi no tocante a documentação, o fabricante apenas forneceria o software APP, não havido fornecido biblioteca de desenvolvimento ou maiores informações técnicas.


## Status do Projeto
O Projeto foi descontinuado, devido a não ser encontrado leitores que atendessem as especificações previstas na apresentação inicial. 
Foi realizado um estudo de vários leitores candidatos, mas ao final identificado que nenhum deles atenderia o previsto.


# App de Monitoramento
Conecta no software, permitindo ao Gestor o acompanhamento real dos níveis, bem como alarmando possíveis exposições

## Status do Projeto
O projeto foi descontinuado devido ao fato de ser redundante ao próprio site, quanto a leitura das informações gerenciais. 
E tambem como o leitor individual que seria conectado ao celular, foi analisado foi invalidado, o APP perdeu sentido. 
Tendo perdido o sentido durante o ciclo do projeto.