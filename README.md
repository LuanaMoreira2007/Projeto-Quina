<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projeto Quina - Acessibilidade e Inclusão</title>
    <!-- Fontes: Oswald (títulos grossos) e Inter (textos limpos) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Oswald:wght@500;700&display=swap" rel="stylesheet">
    
    <style>
        /* =========================================
           VARIÁVEIS DE CORES E IDENTIDADE (Baseado nas imagens)
           ========================================= */
        :root {
            --cor-escuro: #262423; /* Fundo escuro dos slides */
            --cor-claro: #EAE3D9;  /* Fundo creme/claro dos slides */
            --cor-laranja: #E45E2B; /* Laranja terracota da marca */
            --cor-texto-escuro: #111111;
            --cor-texto-claro: #F4F0EB;
            --fonte-titulo: 'Oswald', sans-serif;
            --fonte-texto: 'Inter', sans-serif;
        }

        /* =========================================
           RESET E CONFIGURAÇÕES GERAIS
           ========================================= */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--fonte-texto);
            background-color: var(--cor-escuro);
            color: var(--cor-texto-claro);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Classes Utilitárias */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 5%;
        }

        .titulo-secao {
            font-family: var(--fonte-titulo);
            font-size: clamp(3rem, 8vw, 6rem);
            line-height: 0.9;
            text-transform: uppercase;
            margin-bottom: 2rem;
            letter-spacing: -1px;
        }

        .tag-laranja {
            color: var(--cor-laranja);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 0.9rem;
            display: block;
            margin-bottom: 1rem;
        }

        .texto-destaque {
            font-size: clamp(1.2rem, 3vw, 1.8rem);
            font-weight: 300;
            max-width: 800px;
        }

        /* =========================================
           NAVEGAÇÃO
           ========================================= */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(38, 36, 35, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .logo {
            font-family: var(--fonte-titulo);
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: 2px;
            color: var(--cor-claro);
        }

        .logo span {
            color: var(--cor-laranja);
        }

        nav {
            display: none; /* Escondido no mobile por padrão */
        }

        @media (min-width: 768px) {
            nav { display: flex; gap: 2rem; }
            nav a {
                color: var(--cor-claro);
                text-decoration: none;
                font-size: 0.85rem;
                text-transform: uppercase;
                letter-spacing: 1px;
                transition: color 0.3s;
            }
            nav a:hover { color: var(--cor-laranja); }
        }

        /* =========================================
           SEÇÃO 1: HERO (O que é / Quem Somos)
           ========================================= */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            padding-top: 100px;
            background: linear-gradient(135deg, var(--cor-escuro) 0%, #1a1817 100%);
            overflow: hidden;
        }

        /* Elemento gráfico imitando as ondas laranjas do slide */
        .onda-fundo {
            position: absolute;
            right: -15vw;
            top: 20vh;
            width: 60vw;
            height: 60vw;
            border: 4vw solid var(--cor-laranja);
            border-radius: 50%;
            opacity: 0.15;
            border-top-color: transparent;
            border-left-color: transparent;
            transform: rotate(-30deg);
            z-index: 0;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
        }

        .hero h1 {
            font-family: var(--fonte-titulo);
            font-size: clamp(5rem, 15vw, 11rem);
            line-height: 0.85;
            text-transform: uppercase;
            margin-bottom: 2rem;
            color: var(--cor-claro);
        }

        .hero h1 span {
            color: var(--cor-laranja);
        }

        .hero p {
            font-size: clamp(1.1rem, 2vw, 1.4rem);
            max-width: 600px;
            color: #b3b0ad;
            margin-bottom: 2rem;
        }

        /* =========================================
           SEÇÃO 2: O PROBLEMA (Fundo Escuro)
           ========================================= */
        .problema {
            background-color: var(--cor-escuro);
            padding: 8rem 0;
            border-top: 1px solid rgba(255,255,255,0.05);
        }

        .grid-problema {
            display: grid;
            grid-template-columns: 1fr;
            gap: 2rem;
            margin-top: 4rem;
        }

        @media (min-width: 768px) {
            .grid-problema { grid-template-columns: repeat(3, 1fr); }
        }

        .card-problema {
            background: rgba(255,255,255,0.03);
            padding: 2.5rem;
            border-left: 3px solid var(--cor-laranja);
            transition: transform 0.3s;
        }

        .card-problema:hover {
            transform: translateY(-5px);
            background: rgba(255,255,255,0.06);
        }

        .card-problema h3 {
            color: var(--cor-laranja);
            font-family: var(--fonte-titulo);
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        .card-problema p {
            font-size: 0.95rem;
            color: #b3b0ad;
        }

        .citacao-problema {
            text-align: center;
            font-family: var(--fonte-titulo);
            font-size: clamp(1.8rem, 4vw, 3rem);
            color: var(--cor-laranja);
            margin-top: 5rem;
            line-height: 1.2;
        }

        /* =========================================
           SEÇÃO 3: NOSSA SOLUÇÃO (Fundo Claro)
           ========================================= */
        .solucao {
            background-color: var(--cor-claro);
            color: var(--cor-texto-escuro);
            padding: 8rem 0;
            position: relative;
        }

        /* Onda de fundo sutil para a seção clara */
        .solucao::after {
            content: '';
            position: absolute;
            right: -10%;
            bottom: -10%;
            width: 40vw;
            height: 40vw;
            border: 3vw solid var(--cor-laranja);
            border-radius: 50%;
            opacity: 0.1;
            z-index: 0;
            border-bottom-color: transparent;
            border-right-color: transparent;
        }

        .solucao .container { position: relative; z-index: 1; }

        .grid-solucao {
            display: grid;
            grid-template-columns: 1fr;
            gap: 3rem;
            margin-top: 4rem;
        }

        @media (min-width: 768px) {
            .grid-solucao { grid-template-columns: repeat(3, 1fr); }
        }

        .passo-solucao .numero {
            font-family: var(--fonte-titulo);
            font-size: 4rem;
            font-weight: 700;
            color: var(--cor-laranja);
            line-height: 1;
            margin-bottom: 1rem;
            display: block;
        }

        .passo-solucao h3 {
            font-family: var(--fonte-titulo);
            font-size: 1.8rem;
            margin-bottom: 1rem;
            text-transform: uppercase;
        }

        .passo-solucao p {
            font-size: 1rem;
            color: #444;
        }

        /* =========================================
           SEÇÃO 4: INVESTIMENTO (Fundo Escuro)
           ========================================= */
        .investimento {
            background-color: var(--cor-escuro);
            padding: 8rem 0;
        }

        .tabela-box {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,255,255,0.1);
            padding: 3rem;
            margin-top: 3rem;
            border-radius: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 2rem;
        }

        th {
            text-align: left;
            padding: 1.5rem 1rem;
            font-family: var(--fonte-titulo);
            color: var(--cor-laranja);
            font-size: 1.2rem;
            border-bottom: 2px solid var(--cor-laranja);
        }

        td {
            padding: 1.2rem 1rem;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            font-size: 0.95rem;
            color: #d1cecc;
        }

        .total-destaque {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--cor-laranja);
            color: var(--cor-escuro);
            padding: 2rem;
            border-radius: 4px;
            font-family: var(--fonte-titulo);
        }

        .total-destaque h3 {
            font-size: 3rem;
            line-height: 1;
        }

        /* =========================================
           SEÇÃO 5: IMPACTO E RODAPÉ
           ========================================= */
        .impacto {
            background: linear-gradient(to bottom, var(--cor-escuro), #111);
            padding: 8rem 0 4rem;
            text-align: center;
        }

        .impacto h2 {
            font-family: var(--fonte-titulo);
            font-size: clamp(2.5rem, 6vw, 4rem);
            color: var(--cor-laranja);
            margin-bottom: 1rem;
            text-transform: uppercase;
        }

        .impacto p {
            font-size: 1.2rem;
            color: var(--cor-claro);
            margin-bottom: 3rem;
            max-width: 600px;
            margin-inline: auto;
        }

        .footer-bottom {
            margin-top: 4rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.8rem;
            color: #666;
        }
    </style>
</head>
<body>

    <!-- Cabeçalho / Navegação -->
    <header>
        <div class="logo">QUINA<span>.</span></div>
        <nav>
            <a href="#problema">O Problema</a>
            <a href="#solucao">Nossa Solução</a>
            <a href="#investimento">Investimento</a>
        </nav>
    </header>

    <!-- Seção 1: Hero / O que é -->
    <section class="hero">
        <div class="onda-fundo"></div>
        <div class="container">
            <div class="hero-content">
                <span class="tag-laranja">Acessibilidade Cultural e Territorial</span>
                <h1>QUEM<br><span>SOMOS?</span></h1>
                <p>Um projeto que nasce da escuta e ganha forma no território. Buscamos soluções participativas de inclusão para pessoas com deficiência na cultura e nos espaços.</p>
            </div>
        </div>
    </section>

    <!-- Seção 2: O Problema -->
    <section id="problema" class="problema">
        <div class="container">
            <span class="tag-laranja">As barreiras também estão na informação e na experiência</span>
            <h2 class="titulo-secao">O PROBLEMA</h2>
            
            <div class="grid-problema">
                <div class="card-problema">
                    <h3>01 COMUNICAÇÃO</h3>
                    <p>Falta de Libras, audiodescrição, legendas e informações em formatos acessíveis para todos.</p>
                </div>
                <div class="card-problema">
                    <h3>02 SOCIAIS</h3>
                    <p>Equipes despreparadas e situações onde a autonomia da pessoa com deficiência não é respeitada.</p>
                </div>
                <div class="card-problema">
                    <h3>03 FÍSICAS</h3>
                    <p>Escadas sem alternativas, banheiros inadequados e dificuldade de circulação nos espaços.</p>
                </div>
            </div>

            <p class="citacao-problema">"Ter acesso não significa,<br>necessariamente, conseguir participar."</p>
        </div>
    </section>

    <!-- Seção 3: Nossa Solução -->
    <section id="solucao" class="solucao">
        <div class="container">
            <span class="tag-laranja">Recursos conforme o escopo</span>
            <h2 class="titulo-secao">NOSSA SOLUÇÃO</h2>
            
            <div class="grid-solucao">
                <div class="passo-solucao">
                    <span class="numero">01</span>
                    <h3>Escutar</h3>
                    <p><strong>Diagnóstico:</strong> Identificar necessidades e barreiras de participação no evento e no território.</p>
                </div>
                <div class="passo-solucao">
                    <span class="numero">02</span>
                    <h3>Planejar</h3>
                    <p><strong>Consultoria e capacitação:</strong> Definir recursos, preparar equipes e estabelecer responsabilidades.</p>
                </div>
                <div class="passo-solucao">
                    <span class="numero">03</span>
                    <h3>Acompanhar</h3>
                    <p><strong>Operação e experiência:</strong> Operar o atendimento, aplicar experiências educativas e avaliar resultados.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção 4: Investimento -->
    <section id="investimento" class="investimento">
        <div class="container">
            <span class="tag-laranja">Validação do funcionamento prático</span>
            <h2 class="titulo-secao">PRIMEIRO<br>INVESTIMENTO</h2>
            
            <div class="tabela-box">
                <table>
                    <thead>
                        <tr>
                            <th>Destino</th>
                            <th>Valor em R$</th>
                            <th>Etapa</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Profissionais (Intérpretes, audiodescritores)</td>
                            <td>R$ 2.700,00</td>
                            <td>Validação dos serviços</td>
                        </tr>
                        <tr>
                            <td>Equipamentos</td>
                            <td>R$ 900,00</td>
                            <td>Estrutura mínima</td>
                        </tr>
                        <tr>
                            <td>Deslocamentos</td>
                            <td>R$ 600,00</td>
                            <td>Prospecção e execução</td>
                        </tr>
                        <tr>
                            <td>Materiais e ferramentas</td>
                            <td>R$ 900,00</td>
                            <td>Marketing e Operação</td>
                        </tr>
                        <tr>
                            <td>Administração / reserva</td>
                            <td>R$ 900,00</td>
                            <td>Segurança financeira</td>
                        </tr>
                    </tbody>
                </table>
                
                <div class="total-destaque">
                    <span>PROJEÇÃO DE USO DO PRÊMIO</span>
                    <h3>R$ 6.000</h3>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção 5: Impacto / Rodapé -->
    <footer class="impacto">
        <div class="container">
            <h2>IMPACTO E CONTINUIDADE</h2>
            <p>Vamos contribuir para que mais iniciativas sejam acessíveis, participativas e adaptáveis para que todos transitem no mesmo ecossistema.</p>
            <p><strong>Mais acesso. Mais participação no território.</strong></p>
            
            <div class="footer-bottom">
                <p>Projeto Quina &copy; 2024 - Um projeto que nasce da escuta e ganha forma no território.</p>
            </div>
        </div>
    </footer>

</body>
</html>
