<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfólio e Relatório Final - Feira Agroecológica e Cultural da UNILA</title>
    
    <!-- Meta Tags para Redes Sociais (O que falta para um link profissional) -->
    <meta name="description" content="Relatório de Gestão e Impacto Territorial da Feira Agroecológica e Cultural da UNILA - Trajetória de Segurança Alimentar e Integração Regional.">
    <meta property="og:title" content="Portfólio Feira Agroecológica e Cultural da UNILA">
    <meta property="og:description" content="Trajetória sob a ótica da Segurança Alimentar, Economia Solidária e Integração na Tríplice Fronteira.">
    <meta property="og:type" content="website">
    
    <!-- Tailwind CSS para um design limpo e académico -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Biblioteca de ícones Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <style>
        .custom-scrollbar::-webkit-scrollbar { width: 6px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #059669; border-radius: 10px; }
        html { scroll-behavior: smooth; }
        @media print {
            .no-print { display: none; }
            body { background: white; }
            .print-container { border: none !important; box-shadow: none !important; }
        }
    </style>
</head>
<body class="bg-white text-stone-800 font-sans leading-relaxed text-balance">

    <div id="app-root"></div>

    <script>
        /* ===========================================================
           ✍️ DADOS DO RELATÓRIO (CARGO E IDENTIFICAÇÃO AJUSTADOS)
           ===========================================================
        */
        const DADOS = {
            nomeProjeto: "Feira Agroecológica e Cultural da UNILA",
            
            identificacao: "Portfólio e Relatório Final de Atividades - Projeto de Extensão: Feira Agroecológica e Cultural da UNILA",
            
            tituloPrincipal: "Saberes, Cultura, Sabores e Resistencia",
            subtituloPrincipal: "A trajetória da Feira Agroecológica da UNILA sob a ótica da Segurança Alimentar, Agricultura Familiar, Economia Solidária, Cultura viva e Integração na região fronteiriça.",
            
            missao: "Fomentar a Soberania e Segurança Alimentar e Nutricional (SSAN), a Economia Solidária e a Cultura da América Latina e Caribe, servindo como ponto de articulação transfronteiriça entre a produção agroecológica local, saberes tradicionais e a comunidade universitária.",

            coordenadora: {
                nome: "Aline Pio Novo Mattos",
                bio: "Mestranda em Políticas Públicas pela UNILA (PPGPPD), com foco na integração regional e no desenvolvimento transfronteiriço. Atuou como bolsista de coordenação e gestão da Feira UNILA, desempenhando papel estratégico na articulação entre sociedade civil, produtores e a gestão pública universitária.",
                lattes: "https://lattes.cnpq.br/1180479327807494",
                instagram: "https://www.instagram.com/feiraunila/",
                cargo: "Ex-Bolsista (Coordenação e Gestão) • PPGPPD/UNILA"
            },

            estatisticas: [
                { valor: "R$ 10", rotulo: "Fundo Solidário" },
                { valor: "Gratuito", rotulo: "Para Estudantes" },
                { valor: "Trinacional", rotulo: "Abrangência" },
                { valor: "RDC 216", rotulo: "Normas Sanitárias" }
            ],

            recortesImprensa: [
                { 
                    titulo: "Reportagem em Live - Destaque (Início aos 39min)", 
                    url: "https://www.youtube.com/live/-pl_R5DUU8s?si=EhBWZTPeWGRSf8QY&t=2340", 
                    fonte: "YouTube Live"
                },
                { 
                    titulo: "Cobertura de Eventos - Destaque (Início aos 27min)", 
                    url: "https://www.youtube.com/watch?v=rqFMlg4npzM&t=1620s", 
                    fonte: "YouTube"
                },
                { 
                    titulo: "Saberes e Resistência: Laboratório Vivo de Integração", 
                    url: "https://fronteiralivre.com.br/fronteira/saberes-feira-agroecologia-unila-vivo-de-integracao", 
                    fonte: "Fronteira Livre"
                },
                { 
                    titulo: "Formulário de Participação e Cadastro", 
                    url: "https://forms.gle/RiNVTKng4skTF3ex8", 
                    fonte: "Gestão da Feira"
                }
            ],

            gestao: [
                { 
                    tema: "Segurança Alimentar", 
                    texto: "Implementação das normas da vigilância sanitária (RDC 216/2004 e RDC 275/2002), com foco na renovação obrigatória do curso de boas práticas para feirantes, disponível em plataformas online ou presencialmente nas universidades." 
                },
                { 
                    tema: "Autogestão e Fundo", 
                    texto: "Criação do fundo solidário (contribuição de R$ 10,00 semanais apenas para feirantes externos). O recurso é reinvestido na identidade visual: banners, faixas, botons, camisetas e bonés." 
                },
                { 
                    tema: "Estrutura", 
                    texto: "Disponibilizamos mesas e cadeiras para as atividades. As mesas são destinadas preferencialmente aos estudantes e as cadeiras para todos. Seguimos em busca de mais infraestrutura junto à universidade." 
                },
                { 
                    tema: "Integração e Cultura", 
                    texto: "Garantia de gratuidade total para estudantes. Realizamos oficinas de SSAN, projetos culturais, shows e eventos de integração, valorizando as expressões da América Latina e Caribe." 
                }
            ]
        };

        function renderApp() {
            const root = document.getElementById('app-root');
            root.innerHTML = `
                <!-- NAVEGAÇÃO -->
                <nav class="no-print border-b border-stone-100 px-8 py-6 flex justify-between items-center sticky top-0 bg-white/95 backdrop-blur-sm z-50">
                    <div class="flex items-center gap-2 font-bold text-emerald-800 uppercase tracking-tighter text-sm">
                        <i data-lucide="leaf"></i> <span>Relatório Digital</span>
                    </div>
                    <button onclick="window.print()" class="text-[10px] font-black uppercase bg-stone-900 text-white px-6 py-2 rounded-full hover:bg-black transition-all flex items-center gap-2 shadow-lg">
                        <i data-lucide="printer" size="14"></i> Gerar PDF / Imprimir
                    </button>
                </nav>

                <!-- CABEÇALHO -->
                <header class="py-20 px-8 max-w-5xl mx-auto text-center">
                    <p class="text-sm md:text-base font-black uppercase tracking-[0.3em] text-emerald-600 mb-10 leading-relaxed border-b-2 border-emerald-50 pb-4 italic">
                        ${DADOS.identificacao}
                    </p>
                    
                    <h1 class="text-5xl md:text-7xl font-black text-stone-900 mb-8 leading-tight tracking-tight">${DADOS.tituloPrincipal}</h1>
                    <h2 class="text-xl md:text-2xl font-bold text-stone-400 italic mb-12 leading-relaxed px-4">
                        ${DADOS.subtituloPrincipal}
                    </h2>
                    
                    <div id="missao" class="bg-stone-50 p-12 rounded-[3.5rem] text-left border border-stone-100 shadow-sm relative overflow-hidden">
                        <div class="absolute -right-8 -bottom-8 opacity-10 text-emerald-900">
                             <i data-lucide="globe" size="160"></i>
                        </div>
                        <h3 class="text-emerald-800 font-black uppercase text-xs tracking-[0.2em] mb-4 flex items-center gap-2">
                             <i data-lucide="target" size="16"></i> Missão do Projeto
                        </h3>
                        <p class="text-emerald-900 text-2xl font-medium leading-relaxed italic relative z-10">
                            "${DADOS.missao}"
                        </p>
                    </div>
                </header>

                <!-- ESTATÍSTICAS -->
                <section class="max-w-5xl mx-auto px-8 py-12 grid grid-cols-2 md:grid-cols-4 gap-12 border-y border-stone-50">
                    ${DADOS.estatisticas.map(s => `
                        <div>
                            <p class="text-3xl font-black text-stone-900">${s.valor}</p>
                            <p class="text-[10px] font-bold text-emerald-600 uppercase tracking-widest mt-1">${s.rotulo}</p>
                        </div>
                    `).join('')}
                </section>

                <!-- GESTÃO -->
                <section id="gestao" class="py-24 px-8 max-w-5xl mx-auto text-left">
                    <h2 class="text-3xl font-black text-stone-900 mb-16 flex items-center gap-4 italic">
                        <span class="w-16 h-1 bg-emerald-600"></span> Sistematização de Atividades
                    </h2>
                    <div class="grid md:grid-cols-2 gap-x-16 gap-y-12 text-balance">
                        ${DADOS.gestao.map(g => `
                            <div class="space-y-4">
                                <h4 class="text-emerald-800 font-black uppercase text-[11px] tracking-[0.2em] flex items-center gap-2">
                                    <i data-lucide="arrow-right-circle" size="16"></i> ${g.tema}
                                </h4>
                                <p class="text-stone-600 text-lg leading-relaxed font-light">
                                    ${g.texto}
                                </p>
                            </div>
                        `).join('')}
                    </div>
                </section>

                <!-- CONVITE INSTAGRAM -->
                <section class="max-w-5xl mx-auto px-8 pb-24 no-print">
                    <div class="bg-stone-900 text-white p-12 rounded-[4rem] text-center relative overflow-hidden group border border-stone-800 shadow-2xl">
                        <div class="absolute -top-12 -right-12 w-48 h-48 bg-emerald-600/20 rounded-full blur-3xl"></div>
                        <div class="relative z-10">
                            <h3 class="text-2xl md:text-3xl font-black mb-6 italic">Acompanhe a Programação Cultural!</h3>
                            <p class="text-stone-400 text-lg mb-10 max-w-2xl mx-auto leading-relaxed">
                                Adicione o nosso Instagram para não perder as oficinas de SSAN, projetos culturais, shows e eventos que pulsam na nossa feira e integram a universidade.
                            </p>
                            <a href="${DADOS.coordenadora.instagram}" target="_blank" class="inline-flex items-center gap-3 bg-white text-stone-900 px-10 py-4 rounded-2xl font-black uppercase text-xs tracking-widest hover:bg-emerald-50 transition-all shadow-xl">
                                <i data-lucide="instagram"></i> Seguir @feiraunila
                            </a>
                        </div>
                    </div>
                </section>

                <!-- RECORTES DE IMPRENSA -->
                <section id="imprensa" class="py-24 bg-stone-50 px-8 border-t border-stone-100">
                    <div class="max-w-5xl mx-auto text-center">
                        <h2 class="text-3xl font-black text-stone-900 mb-12 italic text-balance text-center">Sala de Imprensa e Recortes</h2>
                        <div class="grid md:grid-cols-1 gap-4 max-w-3xl mx-auto text-left">
                            ${DADOS.recortesImprensa.map(l => `
                                <a href="${l.url}" target="_blank" class="bg-white p-6 rounded-3xl border border-stone-200 hover:border-emerald-500 transition-all flex justify-between items-center group shadow-sm hover:shadow-md">
                                    <div class="flex items-center gap-4">
                                        <div class="bg-stone-50 p-3 rounded-2xl text-stone-400 group-hover:text-emerald-600 group-hover:bg-emerald-50 transition-colors">
                                            <i data-lucide="external-link" size="20"></i>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-stone-800 text-base group-hover:text-emerald-900 leading-tight">${l.titulo}</h4>
                                            <p class="text-[10px] font-black text-stone-400 uppercase tracking-widest mt-1">${l.fonte}</p>
                                        </div>
                                    </div>
                                    <i data-lucide="chevron-right" size="18" class="text-stone-300 group-hover:text-emerald-500 transition-transform group-hover:translate-x-1"></i>
                                </a>
                            `).join('')}
                        </div>
                    </div>
                </section>

                <!-- ASSINATURA -->
                <section id="coordenadora" class="py-32 px-8 max-w-4xl mx-auto text-center border-t border-stone-50">
                    <div class="inline-flex p-5 bg-emerald-50 text-emerald-700 rounded-3xl mb-10 no-print">
                        <i data-lucide="award" size="36"></i>
                    </div>
                    <h2 class="text-3xl md:text-4xl font-black text-stone-900 mb-4 tracking-tighter">${DADOS.coordenadora.nome}</h2>
                    <p class="text-[11px] font-black text-emerald-600 uppercase tracking-[0.2em] mb-10">
                        ${DADOS.coordenadora.cargo}
                    </p>
                    <p class="text-xl text-stone-500 leading-relaxed italic mb-16 px-6 font-light">
                        "${DADOS.coordenadora.bio}"
                    </p>
                    <div class="no-print flex flex-wrap justify-center gap-8">
                        <a href="${DADOS.coordenadora.lattes}" target="_blank" class="text-sm font-black uppercase tracking-widest text-stone-400 hover:text-emerald-600 transition-colors border-b-2 border-stone-100 pb-1 hover:border-emerald-600">Lattes</a>
                        <a href="${DADOS.coordenadora.instagram}" target="_blank" class="text-sm font-black uppercase tracking-widest text-stone-400 hover:text-pink-600 transition-colors border-b-2 border-stone-100 pb-1 hover:border-pink-600">Instagram</a>
                    </div>
                </section>

                <!-- FOOTER -->
                <footer class="py-16 text-center bg-stone-50 border-t border-stone-100">
                    <p class="text-[10px] font-black text-stone-400 uppercase tracking-[0.6em]">PROEX • UNILA • 2026</p>
                </footer>
            `;
            lucide.createIcons();
        }

        renderApp();
    </script>
</body>
</html>
