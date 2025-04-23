<html>
<body>
<!--StartFragment--><h2 data-start="389" data-end="425" class="">📄 Documentação Técnica — BugBank</h2>
<h3 data-start="427" data-end="449" class="">1. <strong data-start="434" data-end="449">Visão Geral</strong></h3>
<p data-start="450" data-end="704" class="">O <strong data-start="452" data-end="463">BugBank</strong> é um sistema de internet banking fictício, utilizado principalmente para testes de automação, segurança e usabilidade. Ele simula funcionalidades bancárias reais, permitindo ações como login, criação de contas, transferências, entre outros.</p>
<hr data-start="706" data-end="709" class="">
<h3 data-start="711" data-end="741" class="">2. <strong data-start="718" data-end="741">Objetivo do Projeto</strong></h3>
<ul data-start="742" data-end="956">
<li data-start="742" data-end="797" class="">
<p data-start="744" data-end="797" class="">Fornecer um ambiente seguro e controlado para testes.</p>
</li>
<li data-start="798" data-end="851" class="">
<p data-start="800" data-end="851" class="">Simular a experiência de um banco digital completo.</p>
</li>
<li data-start="852" data-end="956" class="">
<p data-start="854" data-end="956" class="">Ajudar desenvolvedores e QAs a praticarem testes funcionais, de segurança, de performance e automação.</p>
</li>
</ul>
<hr data-start="958" data-end="961" class="">
<h3 data-start="963" data-end="1000" class="">3. <strong data-start="970" data-end="1000">Funcionalidades Principais</strong></h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Funcionalidade | Descrição
-- | --
Criar Conta | Cadastro de um novo usuário com conta bancária.
Login | Acesso com CPF e senha cadastrados.
Depósito | Permite depositar um valor na conta.
Transferência | Realiza uma transferência entre contas cadastradas.
Logout | Finaliza a sessão do usuário.

</div></div>
<hr data-start="1345" data-end="1348" class="">
<h3 data-start="1350" data-end="1383" class="">4. <strong data-start="1357" data-end="1383">Tecnologias Utilizadas</strong></h3>
<ul data-start="1384" data-end="1606">
<li data-start="1384" data-end="1408" class="">
<p data-start="1386" data-end="1408" class=""><strong data-start="1386" data-end="1399">Frontend:</strong> React.js</p>
</li>
<li data-start="1409" data-end="1455" class="">
<p data-start="1411" data-end="1455" class=""><strong data-start="1411" data-end="1423">Backend:</strong> Node.js / Express (ou simulado)</p>
</li>
<li data-start="1456" data-end="1529" class="">
<p data-start="1458" data-end="1529" class=""><strong data-start="1458" data-end="1477">Banco de Dados:</strong> (Pode ser simulado ou real, dependendo do ambiente)</p>
</li>
<li data-start="1530" data-end="1606" class="">
<p data-start="1532" data-end="1606" class=""><strong data-start="1532" data-end="1555">Ambiente de Testes:</strong> Cypress, Playwright, Selenium, Postman (para APIs)</p>
</li>
</ul>
<hr data-start="1608" data-end="1611" class="">
<h3 data-start="1613" data-end="1642" class="">5. <strong data-start="1620" data-end="1642">Mercado de Atuação</strong></h3>
<p data-start="1643" data-end="1686" class="">Embora fictício, o BugBank é utilizado por:</p>
<ul data-start="1687" data-end="1821">
<li data-start="1687" data-end="1729" class="">
<p data-start="1689" data-end="1729" class="">Escolas e bootcamps de programação e QA.</p>
</li>
<li data-start="1730" data-end="1766" class="">
<p data-start="1732" data-end="1766" class="">Empresas em treinamentos internos.</p>
</li>
<li data-start="1767" data-end="1821" class="">
<p data-start="1769" data-end="1821" class="">Desenvolvedores e QAs para portfólios e entrevistas.</p>
</li>
</ul>
<hr data-start="1823" data-end="1826" class="">
<h3 data-start="1828" data-end="1863" class="">6. <strong data-start="1835" data-end="1863">Casos de Teste Possíveis</strong></h3>
<h4 data-start="1865" data-end="1889" class="">✅ Testes Funcionais</h4>
<ul class="contains-task-list" data-start="1890" data-end="2195">
<li data-start="1890" data-end="1947" class="">
<p data-start="1896" data-end="1947" class=""><input disabled="" type="checkbox"> Criar uma conta com CPF válido e verificar criação.</p>
</li>
<li data-start="1948" data-end="2005" class="">
<p data-start="1954" data-end="2005" class=""><input disabled="" type="checkbox"> Fazer login com dados corretos e acessar dashboard.</p>
</li>
<li data-start="2006" data-end="2073" class="">
<p data-start="2012" data-end="2073" class=""><input disabled="" type="checkbox"> Fazer login com dados inválidos e verificar mensagem de erro.</p>
</li>
<li data-start="2074" data-end="2127" class="">
<p data-start="2080" data-end="2127" class=""><input disabled="" type="checkbox"> Realizar depósito e verificar saldo atualizado.</p>
</li>
<li data-start="2128" data-end="2195" class="">
<p data-start="2134" data-end="2195" class=""><input disabled="" type="checkbox"> Realizar transferência entre contas e validar saldo de ambas.</p>
</li>
</ul>
<h4 data-start="2197" data-end="2224" class="">🔐 Testes de Segurança</h4>
<ul class="contains-task-list" data-start="2225" data-end="2370">
<li data-start="2225" data-end="2270" class="">
<p data-start="2231" data-end="2270" class=""><input disabled="" type="checkbox"> Tentar SQL Injection no campo de login.</p>
</li>
<li data-start="2271" data-end="2321" class="">
<p data-start="2277" data-end="2321" class=""><input disabled="" type="checkbox"> Verificar se a sessão expira após X minutos.</p>
</li>
<li data-start="2322" data-end="2370" class="">
<p data-start="2328" data-end="2370" class=""><input disabled="" type="checkbox"> Acessar rotas protegidas sem autenticação.</p>
</li>
</ul>
<h4 data-start="2372" data-end="2401" class="">🧪 Testes de Usabilidade</h4>
<ul class="contains-task-list" data-start="2402" data-end="2536">
<li data-start="2402" data-end="2467" class="">
<p data-start="2408" data-end="2467" class=""><input disabled="" type="checkbox"> Validar mensagens de erro claras para CPF/senha incorretos.</p>
</li>
<li data-start="2468" data-end="2536" class="">
<p data-start="2474" data-end="2536" class=""><input disabled="" type="checkbox"> Verificar se o layout é responsivo em diferentes dispositivos.</p>
</li>
</ul>
<h4 data-start="2538" data-end="2587" class="">⚙️ Testes de Integração/API (se disponíveis)</h4>
<ul class="contains-task-list" data-start="2588" data-end="2676">
<li data-start="2588" data-end="2639" class="">
<p data-start="2594" data-end="2639" class=""><input disabled="" type="checkbox"> Testar endpoints de criação de conta e login.</p>
</li>
<li data-start="2640" data-end="2676" class="">
<p data-start="2646" data-end="2676" class=""><input disabled="" type="checkbox"> Validar token de autenticação.</p></li></ul><!--EndFragment-->
</body>
</html>