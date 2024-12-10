Welcome to the cibersecurity-desafio-phishing wiki!<br>
### Introdução
<p>

***

O phishing é uma das técnicas mais comuns utilizadas por cibercriminosos para capturar informações sensíveis, como senhas e dados pessoais. Este desafio visa simular um ambiente controlado para demonstrar o funcionamento de um ataque de phishing, utilizando a ferramenta Social Engineering Toolkit (SET) no Kali Linux.<br/>
O objetivo principal é aprofundar o conhecimento prático sobre engenharia social e suas aplicações em segurança cibernética, ao mesmo tempo que reforça a importância da ética e boas práticas no uso dessas ferramentas.
Este repositório contém todas as informações necessárias para replicar o desafio, além de insights sobre prevenção e conscientização contra esse tipo de ameaça.
</p>

### Pré-requisitos
***
<p>Antes de iniciar, certifique-se de que possui os seguinte itens</p>
<br/>
<ul>
<li><b>Permissões:</b> Acesso como administrador (root)</li>
<li><b>Conexão de Rede:</b> Se utilizando maquina virtual e desejar testar fora da VM, no hospedeiro, verefique se as configurações estão como bridge</li>
<li><b>Ferramentas:</b> Social Engineering Toolkit (já incluso no Kali Linux)</li>
<li><b>Conhecimentos básicos:</b> Noções de  redes, terminal Linux e fundamentos de engenharia social</li>
</ul>
<br/>
Para configurar o Kali Linux, pode consultar <a href="https://www.kali.org/docs/">esse guia oficial</a>
<br/>

### Passo a Passo Detalhado

***

<p>Nesta seção, detalhamos cada etapa para a configuração e execução do ataque de phishing no ambiente controlado:</p>
<ol>
<li><b>Iniciando o setoolkit</b></li>
<ul><li>Abra o terminal e execute sudo su ou </li>
<li>sudo setoolkit para íniciar a ferramenta com as permissões necessárias<br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/8c7f0207-8437-4853-abc9-ccf666b8895e"></li></ul>
<li><b>Selecione o Tipo de Ataque</b></li>
<ul><li>Escolha a opção 1 para <i>Social-Engineering Attacks</i>.<br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/39049442-68f8-402e-93d8-9a063ffe4d0a"></li>
<li>Selecione 2 para <i>Website Attack Vectors</i>.<br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/5e9ba818-e656-486c-b5c1-9e05168a0916">
</li></ul>
<li><b>Configuração do Credential Harvester</b></li>
<ul><li>Escolha o método <i>Credential Harvester Attack Method</i> na imagem a opção 3<br>
<img width="348" alt="image" src="https://github.com/user-attachments/assets/b455651f-56a8-4da4-bfe2-713ab2e71cd8">
</li>
<li>Opção 2 <i>Site Cloner</i><br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/bf76d7fe-4b28-4e88-975f-38dfa0b2e61c">
</li>
<li>Pressionar enter para manter o IP do Kali</li></ul>
<li><b>Testando a Configuração</b></li>
<ul><li>Acessar o IP do Kali no navegador, como na imagem<br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/6c832516-f705-4c89-b3d4-aefc0dd7f943"></li>
<li>Sera coletado as informações de login e redirecionado para o site correto<br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/7e7dbca0-e284-4324-a3d5-51bf9b4a4828">
</li>
</ul>
</ol>
