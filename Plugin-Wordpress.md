O Plugin do wordpress, permite criar um ambiente propicio para comunicar com os equipamentos.

<img src="https://github.com/marcelomaurin/GIESER/blob/main/imgs/plugin.jpg">

Ele deve ser instalado na versão 6.2 ou superior do WORDPRESS.

Ao instalar o plugin o mesmo cria duas tabelas em banco de dados.
geiser_log e geiser_leitores.

São funcionalidades que são suportadas.

# Funcionalidades

## Registro dos devices validos
Permite registrar os devices que tem acesso ao WS.

## Visualização dos logs
Permite visualizar as entradas de registro, processados pelo WS.

## Dados gráficos, espaço criado para visualização de dados estatísticos.
Foi utilizado um plugin complementar, My SQL Charts.
https://br.wordpress.org/plugins/sql-chart-builder/

Ao criar um chart, a função geiser_analise_page deve ser ajustado no index.php do plugin.




