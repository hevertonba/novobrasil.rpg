<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerador de Atos - Padrão Planalto</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap" rel="stylesheet">
    <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>

    <style>
        :root { --azul-governo: #000080; --borda: #ced4da; }
        body { font-family: 'Roboto', sans-serif; background-color: #f0f2f5; margin: 0; padding: 0; display: flex; height: 100vh; overflow: hidden; }
        
        /* --- MODO TELA DIVIDIDA --- */
        .painel-editor { width: 40%; background: #ffffff; padding: 30px; overflow-y: auto; box-shadow: 2px 0 10px rgba(0,0,0,0.1); z-index: 10; border-right: 1px solid var(--borda); }
        .painel-preview { width: 60%; padding: 40px; overflow-y: auto; background-color: #e2e8f0; display: flex; justify-content: center; align-items: flex-start; }

        /* --- ESTILOS DO FORMULÁRIO (EDITOR) --- */
        .painel-editor h1 { font-size: 1.5rem; color: #333; margin-top: 0; display: flex; align-items: center; gap: 10px; }
        .grupo-input { margin-bottom: 20px; }
        .grupo-input label { display: block; font-weight: 500; margin-bottom: 8px; font-size: 0.9rem; color: #444; }
        .input-padrao { width: 100%; padding: 12px; border: 1px solid var(--borda); border-radius: 6px; font-size: 1rem; box-sizing: border-box; font-family: 'Roboto'; }
        textarea.input-padrao { resize: vertical; min-height: 80px; }
        textarea#inTexto { min-height: 250px; font-family: 'Arial', sans-serif; line-height: 1.5; }
        textarea#inAnexos { min-height: 150px; font-family: monospace; font-size: 0.85rem; }
        
        .linha-dupla { display: flex; gap: 15px; }
        .linha-dupla > div { flex: 1; }

        .btn-acao { background: var(--azul-governo); color: white; border: none; padding: 12px 20px; border-radius: 6px; cursor: pointer; font-size: 1rem; font-weight: 500; display: inline-flex; align-items: center; gap: 8px; width: 100%; justify-content: center; margin-bottom: 10px; }
        .btn-secundario { background: #e2e8f0; color: #333; margin-top: 10px; }

        /* =======================================================
           ESTILO CLONE DO PLANALTO.GOV.BR (NA TELA E NO PDF) 
           ======================================================= */
        .folha-oficial { 
            background-color: #ffffff; 
            width: 100%; max-width: 800px; /* Largura padrão de folha A4 */
            padding: 80px; 
            box-shadow: 0 10px 30px rgba(0,0,0,0.15); 
            min-height: 1100px;
            box-sizing: border-box;
            color: black;
        }

        .tabela-cabecalho { width: 70%; margin: 0 auto; border-collapse: collapse; }
        .tabela-cabecalho td { padding: 0; vertical-align: middle; }
        .td-brasao { width: 14%; text-align: left; }
        .td-brasao img { width: 74px; height: 82px; }
        .td-texto-cab { width: 86%; text-align: center; font-family: 'Arial', sans-serif; color: #808000; font-weight: bold; line-height: 1.2; }
        
        .titulo-ato { text-align: center; margin-top: 26px; margin-bottom: 26px; font-family: 'Arial', sans-serif; font-size: small; font-weight: bold; }
        .titulo-ato a { color: #000080; text-decoration: none; }

        /* Tabela da Ementa e Notas Marginais */
        .tabela-ementa { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
        .tabela-ementa td { vertical-align: top; }
        .td-ementa-esq { font-family: 'Arial', sans-serif; font-size: 10pt; color: #000080; text-align: left; padding-right: 20px; }
        .td-ementa-esq a { color: #000080; text-decoration: underline; cursor: pointer; }
        .td-ementa-texto { font-family: 'Arial', sans-serif; font-size: 10pt; color: #800000; text-align: justify; }

        /* Corpo do Texto */
        .corpo-texto { font-family: 'Arial', sans-serif; font-size: 10pt; color: black; }
        .corpo-texto p { text-align: justify; text-indent: 38px; line-height: normal; margin-top: 15px; margin-bottom: 15px; }
        .corpo-texto p.centralizado { text-align: center; text-indent: 0; font-weight: bold; margin-top: 20px; }
        
        /* Assinaturas */
        .fecho-data { font-family: 'Arial', sans-serif; font-size: 10pt; text-align: justify; text-indent: 38px; margin-top: 15px; margin-bottom: 15px; }
        .area-assinaturas { margin-top: 20px; font-family: 'Arial', sans-serif; font-size: 10pt; text-align: justify; }
        .ass-presidente { text-transform: uppercase; margin-top: 0; margin-bottom: 0; }
        .ass-ministro { font-style: italic; margin-top: 0; margin-bottom: 0; }

        /* Anexos */
        .area-anexos { margin-top: 50px; font-family: 'Arial', sans-serif; font-size: 10pt; color: black; }
        .area-anexos table { width: 100%; border-collapse: collapse; margin-top: 15px; }
        .area-anexos table, .area-anexos th, .area-anexos td { border: 1px solid black; }
        .area-anexos th, .area-anexos td { padding: 5px; text-align: left; }

        /* --- MODO DE IMPRESSÃO (PDF) --- */
        @media print {
            body { height: auto; overflow: visible; display: block; background: white; }
            .painel-editor { display: none !important; }
            .painel-preview { width: 100%; padding: 0; display: block; }
            .folha-oficial { box-shadow: none; padding: 2cm; max-width: 100%; min-height: auto; }
        }
    </style>
</head>
<body>

    <aside class="painel-editor">
        <h1>Gerador de Atos - Padrão Planalto</h1>

        <div class="grupo-input">
            <label>Cabeçalho (Órgão)</label>
            <textarea id="inCabecalho" class="input-padrao" style="min-height: 80px;" oninput="atualizarDoc()">Presidência da República
Casa Civil
Secretaria Especial para Assuntos Jurídicos</textarea>
        </div>

        <div class="grupo-input">
            <label>Título do Ato</label>
            <input type="text" id="inTipoAto" class="input-padrao" value="DECRETO Nº 12.797, DE 23 DE DEZEMBRO DE 2025" oninput="atualizarDoc()">
        </div>

        <div class="linha-dupla">
            <div class="grupo-input">
                <label>Anotação Marginal (Lado Esquerdo)</label>
                <input type="text" id="inNotas" class="input-padrao" placeholder="Ex: Vigência, Revogação..." value="Vigência" oninput="atualizarDoc()">
            </div>
            <div class="grupo-input">
                <label>Ementa (Cor Vinho)</label>
                <textarea id="inEmenta" class="input-padrao" style="min-height: 60px;" oninput="atualizarDoc()">Dispõe sobre o valor do salário mínimo a vigorar a partir de 1º de janeiro de 2026.</textarea>
            </div>
        </div>

        <div class="grupo-input">
            <label>Texto Completo da Lei</label>
            <p style="font-size: 0.8rem; color: #666; margin-top: -5px;">Pule linhas normalmente. O sistema aplica o recuo de 38px automaticamente.</p>
            <textarea id="inTexto" class="input-padrao" oninput="atualizarDoc()">O PRESIDENTE DA REPÚBLICA, no uso da atribuição que lhe confere o art. 84, caput, inciso IV, da Constituição, e tendo em vista o disposto na Lei nº 14.663, de 28 de agosto de 2023, e na Lei nº 15.077, de 27 de dezembro de 2024,

DECRETA:

Art. 1º  A partir de 1º de janeiro de 2026, o valor do salário mínimo será de R$ 1.621,00 (mil seiscentos e vinte e um reais).
Parágrafo único.  Em decorrência do disposto no caput, o valor diário do salário mínimo corresponderá a R$ 54,04 (cinquenta e quatro reais e quatro centavos) e o valor horário, a R$ 7,37 (sete reais e trinta e sete centavos).

Art. 2º  Este Decreto entra em vigor em 1º de janeiro de 2026.</textarea>
        </div>

        <div class="linha-dupla">
            <div class="grupo-input">
                <label>Local de Assinatura</label>
                <input type="text" id="inLocal" class="input-padrao" value="Brasília" oninput="atualizarDoc()">
            </div>
            <div class="grupo-input">
                <label>Data do Documento</label>
                <input type="date" id="inData" class="input-padrao" value="2025-12-23" onchange="atualizarDoc()">
            </div>
        </div>

        <div id="container-assinaturas">
            <div class="grupo-input">
                <label>Assinatura Principal (MAIÚSCULO)</label>
                <input type="text" class="input-padrao inAssPres" value="Luiz Inácio Lula da Silva" oninput="atualizarDoc()">
            </div>
            <div id="div-ministros">
                <div class="grupo-input">
                    <label>Assinatura Secundária (Itálico)</label>
                    <input type="text" class="input-padrao inAssMin" value="Dario Carnevalli Durigan" oninput="atualizarDoc()">
                </div>
            </div>
        </div>
        <button class="btn-acao btn-secundario" onclick="adicionarMinistro()"><i class='bx bx-plus'></i> Adicionar Ministro</button>

        <hr style="border: 0; border-top: 1px solid var(--borda); margin: 30px 0;">

        <div class="grupo-input">
            <label>Anexos (Texto ou Tabelas em HTML)</label>
            <p style="font-size: 0.8rem; color: #666; margin-top: -5px;">Aparecerá no fim do documento. Suporta tags HTML como &lt;table&gt; para atos complexos.</p>
            <textarea id="inAnexos" class="input-padrao" placeholder="Ex: ANEXO I&#10;Tabela de Vencimentos..." oninput="atualizarDoc()"></textarea>
        </div>

        <button class="btn-acao" onclick="gerarPDF()" style="margin-top: 20px;"><i class='bx bxs-file-pdf'></i> Imprimir Documento Oficial (PDF)</button>
    </aside>

    <main class="painel-preview">
        <div class="folha-oficial" id="documento-final">
            
            <div align="center">
                <table class="tabela-cabecalho">
                    <tr>
                        <td class="td-brasao">
                            <img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Coat_of_arms_of_Brazil.svg" alt="Brasão da República">
                        </td>
                        <td class="td-texto-cab" id="docCabecalho">
                            <big><big>Presidência da República</big></big><br>
                            <big>Casa Civil</big><br>
                            Secretaria Especial para Assuntos Jurídicos
                        </td>
                    </tr>
                </table>
            </div>

            <p class="titulo-ato">
                <a href="#" id="docTipoAto">DECRETO Nº 12.797, DE 23 DE DEZEMBRO DE 2025</a>
            </p>

            <table class="tabela-ementa">
                <tr>
                    <td width="50%" class="td-ementa-esq">
                        <a id="docNotas">Vigência</a>
                    </td>
                    <td width="50%" class="td-ementa-texto" id="docEmenta">
                        Dispõe sobre o valor do salário mínimo a vigorar a partir de 1º de janeiro de 2026.
                    </td>
                </tr>
            </table>

            <div class="corpo-texto" id="docTexto">
                </div>

            <p class="fecho-data" id="docData">
                Brasília, 23 de dezembro de 2025; 204º da Independência e 137º da República.
            </p>

            <div class="area-assinaturas" id="docAssinaturas">
                </div>

            <div class="area-anexos" id="docAnexos">
                </div>

        </div>
    </main>

    <script>
        function formatarCorpoPlanalto(textoBruto) {
            const linhas = textoBruto.split('\n');
            let htmlFormatado = '';

            linhas.forEach(linha => {
                let txt = linha.trim();
                if (txt === '') return; 

                if (txt === "DECRETA:" || txt === "RESOLVE:" || txt === "FAÇO SABER:") {
                    htmlFormatado += `<p class="centralizado">${txt}</p>`;
                } 
                else if (txt.startsWith("O PRESIDENTE DA REPÚBLICA") || txt.startsWith("O MINISTRO")) {
                    let parteNegrito = txt.split(',')[0];
                    let resto = txt.substring(parteNegrito.length);
                    htmlFormatado += `<p><b>${parteNegrito}</b>${resto}</p>`;
                }
                else {
                    htmlFormatado += `<p>${txt}</p>`;
                }
            });

            return htmlFormatado;
        }

        function formatarAnexos(textoAnexo) {
            if (!textoAnexo.trim()) return '';
            
            // Se o usuário digitou HTML (como uma tabela), renderiza puro
            if (textoAnexo.includes('<table') || textoAnexo.includes('<div')) {
                return textoAnexo;
            }
            
            // Se for só texto, quebra as linhas mantendo a formatação
            return textoAnexo.replace(/\n/g, '<br>');
        }

        function atualizarDoc() {
            // Cabeçalho
            let cabTexto = document.getElementById('inCabecalho').value.split('\n');
            let cabHtml = '';
            if(cabTexto[0]) cabHtml += `<big><big>${cabTexto[0]}</big></big><br>`;
            if(cabTexto[1]) cabHtml += `<big>${cabTexto[1]}</big><br>`;
            if(cabTexto.length > 2) cabHtml += cabTexto.slice(2).join('<br>');
            document.getElementById('docCabecalho').innerHTML = cabHtml;

            // Textos Simples
            document.getElementById('docTipoAto').innerText = document.getElementById('inTipoAto').value;
            document.getElementById('docNotas').innerText = document.getElementById('inNotas').value;
            document.getElementById('docEmenta').innerText = document.getElementById('inEmenta').value;

            // Formatação do Corpo do Ato e Anexos
            document.getElementById('docTexto').innerHTML = formatarCorpoPlanalto(document.getElementById('inTexto').value);
            document.getElementById('docAnexos').innerHTML = formatarAnexos(document.getElementById('inAnexos').value);

            // Cálculo da Data
            const local = document.getElementById('inLocal').value || "Brasília";
            const dataInput = document.getElementById('inData').value;
            
            if (dataInput) {
                const [ano, mes, dia] = dataInput.split('-');
                const mesesNome = ["janeiro", "fevereiro", "março", "abril", "maio", "junho", "julho", "agosto", "setembro", "outubro", "novembro", "dezembro"];
                
                const anoInt = parseInt(ano);
                const indep = anoInt - 1822;
                const repub = anoInt - 1889;
                
                const dataExtenso = `${dia} de ${mesesNome[parseInt(mes)-1]} de ${ano}`;
                document.getElementById('docData').innerText = `${local}, ${dataExtenso}; ${indep}º da Independência e ${repub}º da República.`;
            }

            // Gerenciador de Assinaturas
            const pres = document.querySelector('.inAssPres').value;
            const mins = document.querySelectorAll('.inAssMin');
            
            let htmlAssinaturas = '';
            if(pres) htmlAssinaturas += `<p class="ass-presidente">${pres}</p>`;
            
            mins.forEach(m => {
                if(m.value.trim() !== "") {
                    htmlAssinaturas += `<p class="ass-ministro">${m.value}</p>`;
                }
            });
            
            document.getElementById('docAssinaturas').innerHTML = htmlAssinaturas;
        }

        // Adicionar Ministros dinamicamente
        function adicionarMinistro() {
            const div = document.createElement('div');
            div.className = 'grupo-input';
            div.innerHTML = `
                <label>Assinatura Secundária (Itálico)</label>
                <input type="text" class="input-padrao inAssMin" placeholder="Nome do Ministro" oninput="atualizarDoc()">
            `;
            document.getElementById('div-ministros').appendChild(div);
        }

        // Gerador de PDF
        function gerarPDF() {
            atualizarDoc(); 
            window.print();
        }

        atualizarDoc();
    </script>
</body>
</html>
