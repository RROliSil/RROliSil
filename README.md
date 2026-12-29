<div align="center">

<!-- Header Banner Animado -->
<img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/header.svg" width="100%" alt="Rafael Header Banner" />

<br/><br/>

<!-- Efeito de Digitação Animado -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1000&color=25D366&center=true&vCenter=true&width=640&lines=Full-Stack+Developer+(React+%2B+Node+%2B+TS);%F0%9F%A4%96+Automa%C3%A7%C3%A3o+de+ERP+%26+RPA+(Python+%2B+OpenCV+%2B+OCR);%F0%9F%9A%80+Criador+do+Regz+App+(SaaS+24%2F7);%F0%9F%90%B8+Criador+do+Rogue+Frog+(Android);%E2%98%81%EF%B8%8F+Sistemas+Cloud%2C+APIs+%26+Multi-Banco" alt="Typing SVG" />
</a>

<br/><br/>

[![GitHub followers](https://img.shields.io/github/followers/RROliSil?label=Followers&style=for-the-badge&color=25D366&logo=github)](https://github.com/RROliSil)
[![Regz Live](https://img.shields.io/badge/Regz_App-Online_24%2F7-6366F1?style=for-the-badge&logo=vercel&logoColor=white)](https://regz-app.vercel.app/Regz)
[![Google Play](https://img.shields.io/badge/Google_Play-Developer-34A853?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.flappyfrog.game)

</div>

---

### 🚀 Projetos em Destaque *(clique em cada card para abrir a descrição detalhada)*

<br/>

<!-- ========================================================= -->
<!-- CARD 1 (DESTAQUE PRINCIPAL): ERP RPA — CT-e AVULSO        -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/erp-rpa-cte.png" width="32" align="absmiddle" alt="ERP RPA CT-e Logo" />
          &nbsp;<strong>ERP RPA — Automação de Lançamento de CT-e Avulso (RemoteApp / RDP)</strong>
          <br/><br/>
          Robô RPA em Python para automação fiscal de lançamento de CT-e Avulso em ERP legado via Windows RemoteApp/RDP — com Visão Computacional (OpenCV), OCR nativo Windows, Excel COM e modo autônomo/assistido.
          <br/><br/>
          <img src="https://img.shields.io/badge/Python_3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3" />
          <img src="https://img.shields.io/badge/OpenCV_%2B_mss-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
          <img src="https://img.shields.io/badge/WinRT_OCR-0078D6?style=flat-square&logo=windows&logoColor=white" alt="WinRT OCR" />
          <img src="https://img.shields.io/badge/Excel_COM_%2B_OpenPyXL-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel COM" />
          <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
          <img src="https://img.shields.io/badge/PyInstaller_.exe-10b981?style=flat-square" alt="PyInstaller" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>ERP RPA CT-e Automation</b> automatiza de ponta a ponta o lançamento fiscal de <b>CT-e Avulso</b> em um ERP desktop legado hospedado em <b>Windows RemoteApp / RDP</b> (onde ferramentas tradicionais de UI Automation não enxergam os controles internos), eliminando horas de digitação manual repetitiva com múltiplas camadas de segurança.
        </p>
        <h4>🤖 Engenharia de RPA &amp; Visão Computacional (<code>Python + OpenCV + WinRT OCR</code>)</h4>
        <ul>
          <li><b>Calibração por Coordenadas Normalizadas:</b> calibração rápida de 2 pontos da janela do formulário (<code>FIRFOREG</code>), adaptando todos os 30+ campos automaticamente a qualquer posição, resolução ou escala DPI.</li>
          <li><b>OCR Nativo Windows (<code>Windows.Media.Ocr</code>):</b> pré-processamento <code>4x + binarização Otsu</code> e execução silenciosa (<code>CREATE_NO_WINDOW</code>), sem instalar Tesseract e sem piscar janelas CMD.</li>
          <li><b>Modo Assistido &amp; Modo Autônomo:</b> preenche integralmente as 3 abas (nota única ou múltiplas notas), cria e reutiliza automaticamente a Viagem do dia, clica no Disquete (com duplo clique e reforço inteligente), confirma <code>OK</code> e avança para o próximo pedido.</li>
          <li><b>Segurança Operacional:</b> <b>guarda de movimento manual do mouse</b> (aborta instantaneamente se o operador mexer o mouse <code>&gt; 10 px</code>), parada global por <code>ESC</code>, trava de sequência anti-erro de OCR e screenshots automáticos de diagnóstico.</li>
        </ul>
        <h4>📊 Engenharia de Dados, Excel &amp; Governança (<code>Excel COM + SQLite + GitHub Actions</code>)</h4>
        <ul>
          <li><b>Agrupamento Multi-NF &amp; Regras Fiscais:</b> agrupa automaticamente múltiplas NFs por <code>Pedido de Frete</code>, ignora linhas concluídas/irregulares, trunca <code>M3</code> em 3 casas decimais (<code>Decimal ROUND_DOWN</code>, piso <code>0,001</code>) e preserva pesos exatos.</li>
          <li><b>Escrita Segura no Excel Aberto (COM) + Pintura Automática:</b> grava o nº do CT-e direto na instância ativa do Excel preservando 100% das fórmulas matriciais dinâmicas (<code>CHOOSECOLS/FILTER</code>) e pinta as linhas <code>A:K</code> em ciclo de 3 cores por CT-e.</li>
          <li><b>Auditoria, Empacotamento &amp; CI:</b> histórico completo e viagem diária em <b>SQLite</b> (<code>state.db</code>), executável standalone (<code>PyInstaller</code> com ícone próprio), base de conhecimento em <b>Obsidian</b> (<code>brain/</code>) e suíte de testes unitários no <b>GitHub Actions</b>.</li>
        </ul>
        <p>
          <a href="https://github.com/RROliSil/erp-rpa-cte-automation">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2Ferp--rpa--cte--automation-6366F1?style=for-the-badge&logo=github&logoColor=white" alt="Repositório ERP RPA" />
          </a>
          <a href="https://github.com/RROliSil/erp-rpa-cte-automation/blob/main/brain/INDEX.md">
            <img src="https://img.shields.io/badge/Documentação-Cérebro_Obsidian-0EA5E9?style=for-the-badge" alt="Documentação ERP RPA" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 2: REGZ APP                                          -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/regz/main/frontend/public/logo.png" width="32" align="absmiddle" alt="Regz App Logo" />
          &nbsp;<strong>Regz App — Plataforma SaaS de Gestão de Pessoas & Portal de Colaboradores</strong>
          <br/><br/>
          Sistema Full-Stack Multi-Tenant e Multi-Banco em produção 24/7 na nuvem (Vercel + Supabase PostgreSQL SSL).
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
          O <b>Regz</b> é uma plataforma corporativa completa para Gestão de Pessoas, governança de acessos e emissão de relatórios executivos — projetada de ponta a ponta com arquitetura <b>Cloud-Native 24/7</b> (Vercel + Supabase PostgreSQL SSL em São Paulo <code>sa-east-1</code>).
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
          <a href="https://regz-app.vercel.app/Regz">
            <img src="https://img.shields.io/badge/Acessar_Sistema_Online-24%2F7-10b981?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar Online" />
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
<!-- CARD 2: HELPDESK TI (JAVA + ANGULAR)                      -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/helpdesk-ti.svg" width="32" align="absmiddle" alt="HelpDesk TI Logo" />
          &nbsp;<strong>HelpDesk TI — Central de Chamados de T.I. &amp; Portal Multi-Tenant (Java + Angular)</strong>
          <br/><br/>
          Sistema Full-Stack de Service Desk para abertura e atendimento de chamados de T.I. com SLA automático, governança de acessos, licenciamento Master e auditoria.
          <br/><br/>
          <img src="https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17" />
          <img src="https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4" />
          <img src="https://img.shields.io/badge/Angular_21-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 21" />
          <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
          <img src="https://img.shields.io/badge/JWT_%2B_Multi--Tenant-6366F1?style=flat-square" alt="JWT Multi-Tenant" />
          <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>HelpDesk TI</b> é uma plataforma corporativa de Service Desk desenvolvida em monorepo <b>Java Spring Boot + Angular</b> para centralizar solicitações de suporte de T.I., controlar prazos de <b>SLA</b> por prioridade e oferecer governança completa com <b>Administração</b> e <b>Portal Super Admin Master</b>.
        </p>
        <h4>💻 Engenharia de Frontend (<code>Angular 21 + Standalone Components + Signals</code>)</h4>
        <ul>
          <li><b>Central de Chamados &amp; Atendimento:</b> abertura de chamados por solicitantes, filtros por status/prioridade/protocolo, ação rápida para técnicos assumirem tickets, tela de detalhe com timeline de comentários públicos e <b>notas internas de T.I.</b> e controle de categorias.</li>
          <li><b>Administração &amp; Portal Super Admin Master:</b> módulo <code>/administracao</code> (gestão de perfis, validade de senha de 30 dias com renovação e logs de auditoria) e portal isolado <code>/superadmin</code> com grid de empresas clientes (exclusão protegida digitando <code>SIM</code>), emissão/renovação/desvínculo de licenças Master e cadastro de usuários por empresa.</li>
          <li><b>Design System Multi-Tema &amp; Responsivo:</b> 3 temas sincronizados (<b>Deep Indigo Glassmorphism, Claro e Escuro</b>), sidebar recolhível com Drawer mobile e proxy reverso via Nginx em produção.</li>
        </ul>
        <h4>⚙️ Engenharia de Backend &amp; Governança (<code>Java 17 + Spring Boot 4 + PostgreSQL</code>)</h4>
        <ul>
          <li><b>Autenticação JWT &amp; 4 Perfis de Acesso:</b> segurança stateless com <b>Spring Security + BCrypt</b> separando permissões de <code>SOLICITANTE</code>, <code>TECNICO</code>, <code>ADMIN</code> e <code>SUPER_ADMIN</code> (com validação dupla no frontend e backend).</li>
          <li><b>Motor de SLA, Licenciamento &amp; Auditoria:</b> protocolo único (<code>TI-AAAA-NNNN</code>), cálculo automático de <b>SLA limite</b> (<code>Crítica 4h</code>, <code>Alta 8h</code>, <code>Média 24h</code>, <code>Baixa 48h</code>), gestão de chaves de licença por empresa, trilha de <b>Logs de Auditoria</b>, documentação <b>Swagger/OpenAPI</b> e base de conhecimento estruturada em <b>Obsidian</b> (<code>cerebro/</code>).</li>
          <li><b>Docker &amp; Dev Instantâneo:</b> <code>docker-compose.yml</code> pronto para <b>Portainer.io</b> (PostgreSQL 16 + Backend + Frontend Nginx) e perfil local <code>dev</code> com banco H2 e contas de teste pré-carregadas.</li>
        </ul>
        <p>
          <a href="https://github.com/RROliSil/JAVAANG">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2FJAVAANG-6366F1?style=for-the-badge&logo=github&logoColor=white" alt="Repositório HelpDesk TI" />
          </a>
          <a href="https://github.com/RROliSil/JAVAANG/blob/main/cerebro/00%20-%20Home.md">
            <img src="https://img.shields.io/badge/Documentação-Cérebro_Obsidian-0EA5E9?style=for-the-badge" alt="Documentação HelpDesk TI" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 3: IZIEDIT                                           -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/iziedit.png" width="32" align="absmiddle" alt="IZIEdit Logo" />
          &nbsp;<strong>IZIEdit — Editor Visual Multi-Módulo para RH &amp; Endomarketing (Desktop)</strong>
          <br/><br/>
          Ferramenta desktop multi-módulo criada para facilitar muito o dia a dia dos colaboradores: monte bonecos frente e verso 300 DPI e cartões comemorativos de aniversário sem precisar de softwares de design.
          <br/><br/>
          <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
          <img src="https://img.shields.io/badge/CustomTkinter-1F6AA5?style=flat-square" alt="CustomTkinter" />
          <img src="https://img.shields.io/badge/Pillow_%2B_NumPy-0EA5E9?style=flat-square" alt="Pillow e NumPy" />
          <img src="https://img.shields.io/badge/ReportLab_PDF_300_DPI-EF4444?style=flat-square" alt="ReportLab PDF 300 DPI" />
          <img src="https://img.shields.io/badge/PyInstaller_%2B_Inno_Setup-10b981?style=flat-square" alt="PyInstaller e Inno Setup" />
          <img src="https://img.shields.io/badge/Facilita_o_Dia_a_Dia-16A34A?style=flat-square" alt="Produtividade" />
          <img src="https://img.shields.io/badge/%F0%9F%94%BD_Ver_detalhes_completos-1E293B?style=flat-square" alt="Ver detalhes" />
        </summary>
        <br/>
        <hr/>
        <p>
          O <b>IZIEdit</b> é uma suíte desktop offline e modular criada para <b>facilitar muito o dia a dia dos colaboradores</b> em ações de RH, endomarketing e confraternizações — eliminando horas de edição manual em programas gráficos (como Affinity ou Photoshop) e permitindo que qualquer pessoa crie artes prontas para impressão ou redes sociais em poucos segundos.
        </p>
        <h4>🧩 Arquitetura Multi-Módulo &amp; Tela Home (<code>CustomTkinter + TkinterDnD2</code>)</h4>
        <ul>
          <li><b>Navegação Unificada:</b> tela inicial (<code>Home</code>) com miniaturas clicáveis de cada módulo sincronizadas com um seletor dropdown na barra superior, adaptando automaticamente os controles da interface ao módulo ativo.</li>
          <li><b>Módulo Bonecos de Natal (Duplex 300 DPI):</b> grade 2x2 com Drag &amp; Drop em 4 slots independentes, 12 opções combináveis de templates (4 personagens base + versões com mensagens festivas legíveis no verso), ajuste duplo (Foto e Molde oval), correção automática de orientação <b>EXIF</b>, alinhamento Frente &amp; Verso automático (4 ou 1 por folha A4) e guias vetoriais de corte (<code>~3 mm</code>).</li>
          <li><b>Módulo Aniversário (Cartões Comemorativos):</b> preview interativo <code>9:16</code> em tempo real otimizado com cache (<code>&lt; 1 ms/quadro</code>), moldura dourada arredondada com anti-aliasing 2x e sombra projetada, edição ao vivo de <b>Nome</b> (com auto-redimensionamento de fonte) e <b>Data</b> (máscara automática flexível <code>DD/MM/AA</code> a <code>DD/MM/AAAA</code>).</li>
        </ul>
        <h4>🖨️ Motor Gráfico, Exportação &amp; Distribuição Offline (<code>Pillow + NumPy + ReportLab</code>)</h4>
        <ul>
          <li><b>Exportação em Alta Resolução &amp; Copiar com 1 Clique:</b> gera <b>PNG e PDF 300 DPI (<code>1536×2752 px</code>)</b> sem margens brancas para compartilhamento digital ou impressão, além do botão <b>Copiar Imagem</b> (<code>CF_DIB</code> nativo do Windows para colar direto com <code>Ctrl+V</code> no WhatsApp, Teams ou e-mail).</li>
          <li><b>100% Offline, Portátil &amp; Instalador Windows:</b> empacotado em executável único (<code>.exe</code> via <b>PyInstaller</b>) e instalador próprio (<b>Inno Setup 6</b>) sem exigir permissão de administrador, com atalhos automáticos e desinstalador nativo.</li>
        </ul>
        <p>
          <a href="https://github.com/RROliSil/IZIEdit">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2FIZIEdit-DC2626?style=for-the-badge&logo=github&logoColor=white" alt="Repositório IZIEdit" />
          </a>
          <a href="https://github.com/RROliSil/IZIEdit/blob/main/ESTRUTURA_E_REGRAS_DE_NEGOCIO.txt">
            <img src="https://img.shields.io/badge/Documentação-Regras_de_Negócio-0EA5E9?style=for-the-badge" alt="Documentação IZIEdit" />
          </a>
        </p>
      </details>
    </td>
  </tr>
</table>

<br/>

<!-- ========================================================= -->
<!-- CARD 3: TESTCENTER                                        -->
<!-- ========================================================= -->
<table width="100%">
  <tr>
    <td>
      <details>
        <summary>
          <img src="https://raw.githubusercontent.com/RROliSil/TestCenter/main/assets/icon.png" width="32" align="absmiddle" alt="TestCenter Logo" />
          &nbsp;<strong>TestCenter — Central Automatizada de Avaliações de Excel (Desktop .NET)</strong>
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
          O <b>TestCenter</b> é uma solução desktop autônoma (<b>Launcher + Instalador de 1 Clique</b>) desenvolvida para <b>facilitar muito o dia a dia dos colaboradores de RH, recrutamento e TI</b> — eliminando de vez provas perdidas, modelos sobrescritos por engano e trabalho manual de organização a cada nova entrevista ou integração.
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
          <a href="https://github.com/RROliSil/TestCenter">
            <img src="https://img.shields.io/badge/Ver_Repositório-RROliSil%2FTestCenter-107C41?style=for-the-badge&logo=github&logoColor=white" alt="Repositório TestCenter" />
          </a>
          <a href="https://github.com/RROliSil/TestCenter/blob/main/DOCUMENTACAO_SISTEMA.txt">
            <img src="https://img.shields.io/badge/Documentação-Regras_de_Negócio-0EA5E9?style=for-the-badge" alt="Documentação TestCenter" />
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
| **Frontend & Web** | ![React](https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black) ![Angular](https://img.shields.io/badge/Angular_21-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Backend & Bancos** | ![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![NodeJS](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) |
| **Cloud & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Mobile & Publicação** | ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor_7-119EFF?style=flat-square&logo=capacitor&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white) ![Google Play Console](https://img.shields.io/badge/Play_Console-414141?style=flat-square&logo=google-play&logoColor=white) ![AdMob](https://img.shields.io/badge/Google_AdMob-EA4335?style=flat-square&logo=google-admob&logoColor=white) |

</div>

---

### 📊 Estatísticas do GitHub

<div align="center">
  <img height="165em" src="https://github-stats-extended.vercel.app/api/top-langs/?username=RROliSil&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="Top Languages" />
</div>

---

<div align="center">

<!-- Footer Wave Animado -->
<img src="https://raw.githubusercontent.com/RROliSil/RROliSil/main/assets/footer.svg" width="100%" alt="Footer Wave" />

<p><i>"Grandes sistemas e grandes jogos nascem da mesma disciplina: um salto bem construído de cada vez." 🚀🐸</i></p>

</div>
