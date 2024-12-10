### Resumo Técnico

***
<p>O Credential Harvester é uma funcionalidade do Social Engineering Toolkit (SET) projetada para capturar informações confidenciais, como nomes de usuário e senhas, em tempo real. Ele opera replicando o comportamento de uma página legítima e interceptando os dados que o usuário insere na interface clonada.</p><p>
Neste experimento, ele é configurado para simular um cenário de phishing em um ambiente controlado, permitindo o aprendizado prático sobre ataques baseados em engenharia social.</p>

### Funcionamento Técnico

***
<p>O processo do Credential Harvester envolve as seguintes etapas:</p>
<ol>
<li>Clonagem do Site:</li>
<ul>
<li>O SET copia o conteúdo HTML e os recursos de design do site alvo (ex.: página de login).</li>
<li>Essa clonagem é geralmente superficial, focando em aparência e funcionalidade básica, como campos de entrada e botões de envio.</li>
</ul>
<li>Configuração do Servidor Local:</li>
<ul>
<li>Um servidor HTTP local é iniciado no Kali Linux para hospedar a página clonada.</li>
<li>O IP da máquina atua como o endereço do site falso.</li>
</ul>
<li>Interceptação de Dados:</li>
<ul>
<li>Quando um usuário acessa a página clonada e insere informações nos campos de login, o formulário envia os dados para o servidor local do atacante ao invés do destino legítimo.</li>
<li>Esses dados são registrados em arquivos locais, como logs de texto simples, que podem ser analisados posteriormente.</li>
</ul>
<li>Engenharia Social como Vetor:</li>
<ul>
<li>Para que o ataque funcione, o atacante precisa induzir a vítima a acessar o endereço falso, geralmente através de mensagens convincentes enviadas por e-mail, SMS ou redes sociais.</li>
<li>Entre as técnicas que podem ser utilizadas para induzir o acesso, temos typosquatting e cyberquatting.
</ul>
</ol>

### Limitações

***
<p>Embora o Credential Harvester seja eficaz em demonstrar como ataques de phishing ocorrem, ele possui algumas limitações e desafios reais:</p>
<ol>
<li>Reconhecimento por Navegadores Modernos:</li>
<ul>
<li>Navegadores como Chrome e Firefox possuem sistemas que detectam páginas clonadas e podem exibir alertas para o usuário.</li>
<li>Sites legítimos utilizam HTTPS, e a ausência de um certificado válido na página clonada pode levantar suspeitas.</li>
<li>Podem ser solicitado cookies com informações que o site clonado não consiga carregar.</li>
</ul>
<li>Soluções de Segurança Empresarial:</li>
<ul>
<li>Gateways de segurança de e-mail, firewalls e filtros de URL podem bloquear o acesso a páginas falsas.</li>
<li>Muitos sistemas corporativos treinam funcionários para reconhecer ataques de phishing.</li>
</ul>
<li>Limitações de Autenticidade:</li>
<ul>
<li>Embora a aparência da página seja clonada, elementos dinâmicos, como autenticação multifator (2FA) ou reCAPTCHA, não são replicados, comprometendo a credibilidade do ataque.</li>
</ul>
<li>Dependência de Engenharia Social:</li>
<ul>
<li>A eficácia do ataque depende inteiramente da habilidade do atacante em convencer a vítima a clicar no link e inserir suas informações.</li>
<li>Fatores culturais, educacionais e tecnológicos influenciam a vulnerabilidade das vítimas.</li>
</ul>
<li>Implicações Éticas e Legais:</li>
<ul>
<li>Fora de ambientes controlados e educativos, o uso desta ferramenta pode violar leis de segurança cibernética e privacidade.</li>
</ul>
</ol>

### Conclusão

***
<p>O Credential Harvester é uma ferramenta educacional poderosa para compreender as técnicas utilizadas em ataques de phishing e os métodos para mitigá-los. Suas limitações refletem os avanços nas práticas de segurança digital, destacando a importância de conscientizar usuários e adotar soluções de proteção modernas.</p>