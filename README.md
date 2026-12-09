<div align="center">

<!-- Header Banner Animado -->
<img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/header.svg" width="100%" alt="Rafael Header Banner" />

<br/><br/>

<!-- Efeito de Digitação Animado -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1000&color=25D366&center=true&vCenter=true&width=580&lines=Full-Stack+Developer+(React+%2B+Node+%2B+TS);%F0%9F%9A%80+Criador+do+Regz+App+(SaaS+24%2F7);%F0%9F%90%B8+Criador+do+Rogue+Frog+(Android);%E2%98%81%EF%B8%8F+Sistemas+Cloud%2C+APIs+%26+Multi-Banco" alt="Typing SVG" />
</a>

<br/><br/>

[![GitHub followers](https://img.shields.io/github/followers/RROliSil?label=Followers&style=for-the-badge&color=25D366&logo=github)](https://github.com/RROliSil)
[![Regz Live](https://img.shields.io/badge/Regz_App-Online_24%2F7-6366F1?style=for-the-badge&logo=render&logoColor=white)](https://regz-app.onrender.com/Regz)
[![Google Play](https://img.shields.io/badge/Google_Play-Developer-34A853?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.flappyfrog.game)

</div>

---

### 🚀 Projetos em Destaque *(clique em cada card para abrir a descrição detalhada)*

<br/>

<!-- ========================================================= -->
<!-- CARD 1 (DESTAQUE PRINCIPAL): REGZ APP                     -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/regz/main/frontend/public/logo.png" width="32" align="absmiddle" alt="Regz App Logo" />
          &nbsp;<strong>Regz App — Plataforma SaaS de Gestão de Pessoas & Portal de Colaboradores</strong>
          <br/><br/>
          Sistema Full-Stack Multi-Tenant e Multi-Banco em produção 24/7 na nuvem (Render + Supabase PostgreSQL SSL).
          <br/><br/>
          <img src="https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18" />
          <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
          <img src="https://img.shields.io/badge/Node.js_%2B_Express-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
          <img src="https://img.shields.io/badge/PostgreSQL_SSL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
          <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
          <img src="https://img.shields.io/badge/Online_24%2F7-10b981?style=flat-square" alt="Online 24/7" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>Regz</b> é uma plataforma corporativa completa para Gestão de Pessoas, governança de acessos e emissão de relatórios executivos — projetada de ponta a ponta com arquitetura <b>Cloud-Native 24/7</b> (Render + Supabase PostgreSQL SSL em São Paulo <code>sa-east-1</code>).
        </p>
        <h4>💻 Engenharia de Frontend (<code>React 18 + Vite + TypeScript</code>)</h4>
        <ul>
          <li><b>Portal de Colaboradores:</b> CRUD com Soft Delete, validação de CPF, preenchimento automático de endereço via <b>ViaCEP</b>, geocodificação GPS (<b>OpenStreetMap Nominatim + Google Maps</b>), compressão de fotos no navegador (~25KB Base64) + Lightbox e <b>Crachá Digital com QR Code 2D</b> (download PNG e impressão).</li>
          <li><b>Validação Oficial CBO (MTE / eSocial):</b> catálogo oficial com busca por código, título ou sinônimos de mercado e normalização automática.</li>
          <li><b>Campos Dinâmicos Sem Alterar Schema (EAV):</b> criação de campos customizados (Numérico, Texto, Seleção e Sim/Não) com regras min/max e preservação de histórico.</li>
          <li><b>Relatórios & PDF Vetorial Nativo:</b> construtor livre por chips, 3 modos analíticos (Construtor, Geográfico e RBAC), modelos salvos, exportação <b>Excel CSV UTF-8 (BOM)</b> e pré-visualização de <b>PDF vetorial (<code>jsPDF</code>)</b> com alternância Retrato/Paisagem.</li>
          <li><b>UX, Acessibilidade & PWA:</b> 3 temas sincronizados (Deep Indigo, Claro e Escuro), colunas redimensionáveis persistidas em <code>localStorage</code>, Central de Acessibilidade Visual (<code>Alt + A</code>) com <b>Síntese de Voz (TTS pt-BR)</b>, Service Worker e Open Graph dinâmico.</li>
        </ul>
        <h4>⚙️ Engenharia de Backend & Multi-Banco (<code>Node.js + Express + PostgreSQL</code>)</h4>
        <ul>
          <li><b>50+ Endpoints REST & Segurança:</b> autenticação <b>JWT</b>, criptografia <b>bcrypt</b>, middleware granular <b>RBAC</b> (Leitura/Escrita/Sem Acesso), proteção contra força bruta (<code>HTTP 429</code> após 5 falhas) e trilha completa de <b>Logs de Auditoria</b> em <code>JSONB</code>.</li>
          <li><b>Multi-Tenancy & Roteamento Multi-Banco Online:</b> isolamento por <code>empresa_id</code>, cache dinâmico de pools por cliente (<code>getPoolForEmpresa</code>) e testador/provisionador para <b>PostgreSQL, MySQL/MariaDB, MongoDB Atlas e SQL Server</b> via Connection String (URI) com SSL/TLS automático.</li>
          <li><b>Resiliência 24/7:</b> build Docker multi-stage unificado, inicialização com retry (<code>initDbWithRetry</code>) e <code>UNNEST</code> batching em 10 tabelas relacionais.</li>
        </ul>
        <p>
          <a href="https://regz-app.onrender.com/Regz">
            <img src="https://img.shields.io/badge/Acessar_Sistema_Online-24%2F7-10b981?style=for-the-badge&logo=render&logoColor=white" alt="Acessar Online" />
          </a>
          <a href="https://github.com/RROliSil/regz">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2Fregz-6366F1?style=for-the-badge&logo=github&logoColor=white" alt="Repositório Regz" />
          </a>
          <a href="https://github.com/RROliSil/regz/blob/main/README.en.md">
            <img src="https://img.shields.io/badge/Docs-English-0EA5E9?style=for-the-badge" alt="English Docs" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 2: NATALBONECOS                                      -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/NatalBonecos/main/assets/icon.png" width="32" align="absmiddle" alt="NatalBonecos Logo" />
          &nbsp;<strong>NatalBonecos — Montador Frente e Verso de Bonecos de Natal (Desktop)</strong>
          <br/><br/>
          Ferramenta desktop criada para facilitar muito o dia a dia dos colaboradores: arraste fotos e gere PDFs 300 DPI frente e verso alinhados sem precisar de softwares de design.
          <br/><br/>
          <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
          <img src="https://img.shields.io/badge/CustomTkinter-1F6AA5?style=flat-square" alt="CustomTkinter" />
          <img src="https://img.shields.io/badge/Pillow-0EA5E9?style=flat-square" alt="Pillow" />
          <img src="https://img.shields.io/badge/ReportLab_PDF_300_DPI-EF4444?style=flat-square" alt="ReportLab PDF 300 DPI" />
          <img src="https://img.shields.io/badge/PyInstaller_.EXE-10b981?style=flat-square" alt="PyInstaller" />
          <img src="https://img.shields.io/badge/Facilita_o_Dia_a_Dia-16A34A?style=flat-square" alt="Produtividade" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>NatalBonecos</b> é uma ferramenta criada para <b>facilitar muito o dia a dia dos colaboradores</b> em ações de RH, endomarketing e confraternizações — eliminando horas de edição manual em programas gráficos (como Affinity ou Photoshop) e permitindo que qualquer pessoa monte e imprima bonecos personalizados frente e verso em poucos segundos.
        </p>
        <h4>🎨 Experiência Prática &amp; Produtividade (<code>CustomTkinter + TkinterDnD2</code>)</h4>
        <ul>
          <li><b>Grade 2x2 com Drag &amp; Drop:</b> 4 slots independentes com arrastar e soltar fotos ou seleção por clique, permitindo repetir ou combinar personagens livremente.</li>
          <li><b>12 Opções de Templates Combináveis:</b> 4 personagens base (<b>Papai Noel, Duende, Grinch e Árvore de Natal</b>), incluindo versões prontas com mensagens festivas (<i>"Boas festas !"</i> e <i>"Feliz Natal !"</i>) cujo texto permanece legível mesmo no verso espelhado.</li>
          <li><b>Ajuste Interativo Duplo (Foto &amp; Molde):</b> controle fino de posição, zoom, rotação (<code>-30°</code> a <code>+30°</code>), espelhamento horizontal, correção automática de orientação <b>EXIF</b> de fotos de celular e edição ao vivo da máscara oval do rosto.</li>
        </ul>
        <h4>🖨️ Motor Gráfico &amp; Impressão Duplex Perfeita (<code>Pillow + ReportLab</code>)</h4>
        <ul>
          <li><b>Alinhamento Frente &amp; Verso Automático (300 DPI):</b> gera PDF A4 com 4 bonecos por folha (trocando colunas e espelhando a Página 2 automaticamente para encaixe exato na impressão frente e verso) ou 1 por folha (8 páginas).</li>
          <li><b>Guias Vetoriais de Corte (~3 mm):</b> contorno pontilhado decorativo ao redor de todo o boneco (chapéu, rosto e corpo) para facilitar o recorte manual e disfarçar microdesvios da impressora.</li>
          <li><b>100% Offline &amp; Portátil:</b> empacotável em executável único (<code>.exe</code> via PyInstaller), pronto para qualquer colaborador usar sem instalações complexas.</li>
        </ul>
        <p>
          <a href="https://github.com/RROliSil/NatalBonecos">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2FNatalBonecos-DC2626?style=for-the-badge&logo=github&logoColor=white" alt="Repositório NatalBonecos" />
          </a>
          <a href="https://github.com/RROliSil/NatalBonecos/blob/main/ESTRUTURA_E_REGRAS_DE_NEGOCIO.txt">
            <img src="https://img.shields.io/badge/Documentação-Regras_de_Negócio-0EA5E9?style=for-the-badge" alt="Documentação NatalBonecos" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 3: EXINTEGRAKAO                                      -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/ExIntegrakao/main/assets/icon.png" width="32" align="absmiddle" alt="ExIntegrakao Logo" />
          &nbsp;<strong>ExIntegrakao — Central Automatizada de Avaliações de Excel (Desktop .NET)</strong>
          <br/><br/>
          Ferramenta construída para facilitar muito o dia a dia das equipes de RH e recrutamento, automatizando provas práticas de Excel com proteção total dos templates e salvamento automático via COM.
          <br/><br/>
          <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
          <img src="https://img.shields.io/badge/.NET_10_WinForms-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10 WinForms" />
          <img src="https://img.shields.io/badge/Excel_COM_Automation-107C41?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel COM" />
          <img src="https://img.shields.io/badge/SHA--256-0F766E?style=flat-square" alt="SHA-256" />
          <img src="https://img.shields.io/badge/Dark_Mode-334155?style=flat-square" alt="Dark Mode" />
          <img src="https://img.shields.io/badge/Facilita_o_Dia_a_Dia-16A34A?style=flat-square" alt="Produtividade" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>ExIntegrakao</b> é uma solução desktop autônoma (<b>Launcher + Instalador de 1 Clique</b>) desenvolvida para <b>facilitar muito o dia a dia dos colaboradores de RH, recrutamento e TI</b> — eliminando de vez provas perdidas, modelos sobrescritos por engano e trabalho manual de organização a cada nova entrevista ou integração.
        </p>
        <h4>⚙️ Automação Nativa do Microsoft Excel (<code>COM AppEvents + Win32</code>)</h4>
        <ul>
          <li><b>Proteção Total dos Modelos Originais:</b> templates em <code>Templates/</code> permanecem <code>ReadOnly</code> e nunca são abertos diretamente; o sistema gera automaticamente uma cópia nomeada com o candidato em <code>Provas Feitas/</code> com prevenção contra sobrescrita.</li>
          <li><b>Salvamento Automático à Prova de Falhas:</b> intercepta <code>WorkbookSheetDeactivate</code> (salva silenciosamente a cada troca de aba) e <code>WorkbookBeforeClose</code> (força <code>Save()</code> mesmo se o candidato clicar direto no <b>"X"</b> sem salvar), usando <code>IsWindow</code> Win32 para nunca conflitar com digitação em célula.</li>
          <li><b>Padronização Instantânea:</b> posiciona automaticamente a planilha na <b>1ª aba visível e célula <code>A1</code></b>, acompanhada de cronômetro ao vivo e botão de finalização segura.</li>
        </ul>
        <h4>🔐 Segurança, Auditoria &amp; Experiência Desktop (<code>.NET 10 Self-Contained</code>)</h4>
        <ul>
          <li><b>Área Administrativa Protegida (<code>🔒</code> SHA-256):</b> acesso restrito às pastas de avaliações concluídas e templates, com gerenciamento e redefinição de senha integrados.</li>
          <li><b>Auditoria Automática (JSON &amp; CSV):</b> grava ID, candidato, avaliação, arquivo salvo, horários e duração em segundos em <code>banco_provas.json</code> e <code>historico_provas.csv</code>.</li>
          <li><b>Modo Claro/Noturno &amp; Instalação em 1 Clique:</b> barra de título própria (<code>ThemedTitleBar</code>) e diálogos temáticos compatíveis com <b>Windows 10 IoT, 10 e 11</b>, além de instalador único com modo silencioso (<code>--silent-install</code>) e autoteste (<code>--self-test</code>).</li>
        </ul>
        <p>
          <a href="https://github.com/RROliSil/ExIntegrakao">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2FExIntegrakao-107C41?style=for-the-badge&logo=github&logoColor=white" alt="Repositório ExIntegrakao" />
          </a>
          <a href="https://github.com/RROliSil/ExIntegrakao/blob/main/DOCUMENTACAO_SISTEMA.txt">
            <img src="https://img.shields.io/badge/Documentação-Regras_de_Negócio-0EA5E9?style=for-the-badge" alt="Documentação ExIntegrakao" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 4: SCANNER                                           -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/Scanner/main/assets/icon.png" width="32" align="absmiddle" alt="Scanner OCR Logo" />
          &nbsp;<strong>Scanner — Robô OCR de Classificação &amp; Organização de Termos de TI</strong>
          <br/><br/>
          Serviço autônomo que facilita drasticamente a rotina dos colaboradores: basta digitalizar no scanner para o robô girar, converter em PDF pesquisável (Ctrl+F), renomear e arquivar automaticamente.
          <br/><br/>
          <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
          <img src="https://img.shields.io/badge/Tesseract_OCR_v5-0EA5E9?style=flat-square" alt="Tesseract OCR" />
          <img src="https://img.shields.io/badge/Watchdog-10B981?style=flat-square" alt="Watchdog" />
          <img src="https://img.shields.io/badge/PDF_Pesquisável-6366F1?style=flat-square" alt="PDF Pesquisável" />
          <img src="https://img.shields.io/badge/Unittest-22C55E?style=flat-square" alt="Unittest" />
          <img src="https://img.shields.io/badge/Facilita_o_Dia_a_Dia-16A34A?style=flat-square" alt="Produtividade" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>Scanner</b> é um robô de automação documental em segundo plano projetado para <b>facilitar muito o dia a dia dos colaboradores de TI e Administrativo</b> — eliminando a tarefa repetitiva de abrir, rotacionar, ler, renomear manualmente e organizar dezenas de termos de responsabilidade e devolução digitalizados toda semana.
        </p>
        <h4>🧠 Inteligência Documental &amp; OCR (<code>Tesseract v5 + Poppler + pypdf</code>)</h4>
        <ul>
          <li><b>Leitura Híbrida, Auto-Rotação &amp; PDF Pesquisável:</b> lê texto nativo quando presente ou aplica OCR (<code>por + osd</code>), corrige automaticamente páginas viradas (<code>90° / 180° / 270°</code>) e embute camada de texto pesquisável (<code>Ctrl+F</code>) no arquivo final.</li>
          <li><b>Validação Rigorosa de Escopo:</b> diferencia com precisão <b>Termos de Entrega</b> e <b>Termos de Devolução</b>, isolando automaticamente documentos fora do escopo (Ordens de Serviço, Evidências de Dano, Boas-Vindas) na pasta de quarentena (<code>NAO_TERMO_</code>, <code>ILEGIVEL_</code>, <code>REVISAR_</code>).</li>
          <li><b>Identificação de Ativos &amp; Higienização de Nomes:</b> detecta automaticamente o equipamento (<b>Notebook, Celular, Coletor, Tablet, Desktop, Monitor</b>), limpa ruídos de OCR, normaliza capitalização em português e gera nomes padronizados anti-colisão com data extraída do documento.</li>
        </ul>
        <h4>🛡️ Arquitetura Resiliente em Segundo Plano (<code>Watchdog + Windows Mutex</code>)</h4>
        <ul>
          <li><b>Execução Silenciosa &amp; Instância Única:</b> roda invisível na inicialização do Windows (<code>pythonw.exe</code> via VBS) com <b>Windows Named Mutex</b> impedindo duplicidade, fila assíncrona (<code>queue.Queue</code>), debounce e varredura periódica de contingência a cada 5 minutos.</li>
          <li><b>Qualidade, Configurabilidade &amp; Testes:</b> 100% parametrizável via <code>config.json</code> (incluindo lista de nomes corporativos ignorados), logs rotativos em UTF-8, CLI de reprocessamento (<code>--reprocessar-revisao</code>) e <b>19 testes unitários automatizados</b> (<code>unittest</code>).</li>
        </ul>
        <p>
          <a href="https://github.com/RROliSil/Scanner">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2FScanner-0284C7?style=for-the-badge&logo=github&logoColor=white" alt="Repositório Scanner" />
          </a>
          <a href="https://github.com/RROliSil/Scanner/blob/main/REGRAS_NEGOCIO_ARQUITETURA.txt">
            <img src="https://img.shields.io/badge/Documentação-Regras_de_Negócio-0EA5E9?style=for-the-badge" alt="Documentação Scanner" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 5: ROGUE FROG                                        -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/PrintBanner2.png" width="52" align="absmiddle" alt="Rogue Frog Logo" />
          &nbsp;<strong>Rogue Frog — Roguelike Arcade Mobile (Android)</strong>
          <br/><br/>
          Jogo arcade dinâmico publicado na Google Play Store que une precisão clássica de desvio com mecânicas de Roguelike, biomas e chefes.
          <br/><br/>
          <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
          <img src="https://img.shields.io/badge/Capacitor_7-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor 7" />
          <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
          <img src="https://img.shields.io/badge/Google_Play-Publicado-34A853?style=flat-square&logo=google-play&logoColor=white" alt="Google Play" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          Um jogo arcade desafiador para Android que une a precisão clássica de desvio com mecânicas modernas de <b>Roguelike</b>, evolução de habilidades, biomas dinâmicos e batalhas épicas contra chefes!
        </p>
        <ul>
          <li>⚡ <b>Progressão Roguelike:</b> melhorias temporárias e permanentes a cada corrida.</li>
          <li>👹 <b>Batalhas de Chefes:</b> padrões de ataque únicos e desafiadores.</li>
          <li>🌍 <b>Tradução Global:</b> suporte nativo para Português, Inglês e Espanhol.</li>
          <li>🏆 <b>Integração Google Play Games:</b> placares mundiais e conquistas sincronizadas.</li>
          <li>📳 <b>Imersão Háptica:</b> resposta tátil para pulos, acertos e impactos.</li>
        </ul>
        <p align="center">
          <a href="https://play.google.com/store/apps/details?id=com.flappyfrog.game">
            <img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/PrintBanner2.png" width="420" alt="Rogue Frog Screenshot" />
          </a>
        </p>
        <p>
          <a href="https://play.google.com/store/apps/details?id=com.flappyfrog.game">
            <img src="https://img.shields.io/badge/Baixar_no-Google_Play-green?style=for-the-badge&logo=google-play&logoColor=white" alt="Play Store" />
          </a>
          <a href="https://github.com/RROliSil/rrolisil.github.io">
            <img src="https://img.shields.io/badge/Website_Oficial-GitHub_Pages-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="Site Oficial" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

---

### 💻 Minha Tech Stack & Ferramentas

<div align="center">

| Categoria | Tecnologias |
| :--- | :--- |
| **Frontend & Web** | ![React](https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Backend & Bancos** | ![NodeJS](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) |
| **Cloud & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Mobile & Publicação** | ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor_7-119EFF?style=flat-square&logo=capacitor&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white) ![Google Play Console](https://img.shields.io/badge/Play_Console-414141?style=flat-square&logo=google-play&logoColor=white) ![AdMob](https://img.shields.io/badge/Google_AdMob-EA4335?style=flat-square&logo=google-admob&logoColor=white) |

</div>

---

### 📊 Estatísticas do GitHub

<div align="center">
  <img height="175em" src="https://github-stats-extended.vercel.app/api?username=RROliSil&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&bg_color=0D1117" alt="GitHub Stats" />
  <img height="175em" src="https://github-readme-streak-stats.herokuapp.com/?user=RROliSil&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub Streak" />
</div>

<div align="center" style="margin-top: 10px;">
  <img height="165em" src="https://github-stats-extended.vercel.app/api/top-langs/?username=RROliSil&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="Top Languages" />
</div>

---

<div align="center">

<!-- Footer Wave Animado -->
<img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/footer.svg" width="100%" alt="Footer Wave" />

<p><i>"Grandes sistemas e grandes jogos nascem da mesma disciplina: um salto bem construído de cada vez." 🚀🐸</i></p>

</div>
