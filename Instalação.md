Como o iVProg é desenvolvido em HTML5, isso permite que este seja utilizado diretamente em páginas HTML. Contudo, a utilização do iVProgH no Moodle permite que o professor disponibilize e reutilize atividades, visualize as soluções enviadas, notas da correção automática, comunicação com os usuários e todos os recursos que o ambiente de aprendizagem oferece.

Para realizar a instalação do iVProgH no ambiente Moodle, realize os passos abaixo:

1. O iVProgH é integrado ao Moodle por meio de um plugin, chamado iAssign (Interactive Assignment), que pode ser [baixado diretamente do repositório do Moodle](https://moodle.org/plugins/mod_iassign).

2. Ao ser instalado no Moodle, o plugin iAssign disponibiliza uma série de módulos para o desenvolvimento de atividades interativas, entre eles o iVProg.

3. Agora, para que o professor disponibilize atividades de programação no iVProg, basta acessar o curso e adicionar um recurso iAssign. Este servirá de repositório de atividades interativas.

4. Ao criar o recurso iAssign, as atividades podem finalmente ser criadas!

Para incluir o iVProg em páginas Web, proceda os passos abaixo:

1. Faça o download do iVProg deste repositório git.

2. Inclua-o em seu diretório Web e em seguida, insira o seguinte código HTML em sua página:

`<iframe frameborder="0" name="iLM"`
  `src="main.html?lang=pt_br&iLM_PARAM_Assignment=[./exerc/exerc_ivprogh5_somar2inteiros_digitados.ivph]&iLM_PARAM_SendAnswer=true"`
  `style="width: 800px; height: 600px;"  id="iLM">`
 `</iframe>`

O parâmetro `iLM_PARAM_Assignment` deve ser informado, passando o endereço do arquivo atividade.