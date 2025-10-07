```markdown
# 🧠 Análise do Incidente — Charles Darwin School (Ransomware)

**Autor:** Pauloygor Feitosa Martins  
**Publicação:** GitHub Pages  
**Licença:** MIT  
**Status:** ✅ Projeto pronto para publicação

---

## 📖 Sobre o projeto

Este repositório contém uma **página web estática** que apresenta uma **análise detalhada do ataque de ransomware** sofrido pela **Charles Darwin School**, uma instituição de ensino localizada no sul de Londres.

O projeto foi desenvolvido com base em:
- O relatório técnico **“Instituição e Resumo das Fases do Ataque.pdf”**, fornecido como material de apoio.  
- A estrutura visual e o estilo original do arquivo `index.html`.  
- Fontes jornalísticas públicas que documentam o incidente.  

> 🧩 **Finalidade:**  
> Material **educacional e de conscientização** em cibersegurança, abordando como ataques ransomware ocorrem, quais impactos causam e como preveni-los.

---

## 🧱 Estrutura do repositório

```
/
├─ index.html     # Página principal do site (SPA)
├─ README.md      # Documentação do projeto
└─ LICENSE        # Licença MIT
```

> O site é 100% estático e pode ser aberto diretamente no navegador.

---

## 🧩 Conteúdo do site

O site contém as seguintes seções principais:

1. **Resumo do incidente**  
   Contexto do ataque, período, e número de alunos afetados (~1.300).

2. **Fases do ataque**  
   - Acesso inicial (phishing, RDP, vulnerabilidade)  
   - Movimentação lateral e exfiltração (>200 GB de dados)  
   - Execução do ransomware  
   - Extorsão e divulgação  

3. **Impacto operacional**  
   Fechamento temporário da escola, bloqueio de contas Microsoft 365 e interrupção de aulas.

4. **Controles recomendados**  
   Backups imutáveis, autenticação multifator, EDR, monitoramento e plano de resposta.

5. **Resposta e recuperação**  
   Etapas imediatas para conter o ataque e restaurar sistemas de forma segura.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Descrição |
|-------------|------------|
| **HTML5** | Estrutura semântica da página |
| **Tailwind CSS (CDN)** | Estilização moderna e responsiva |
| **JavaScript (Vanilla)** | Interatividade e animações simples |
| **Chart.js (CDN)** | Gráficos e visualização de dados |
| **Google Fonts (Poppins)** | Tipografia principal |

---

## 💻 Como visualizar localmente

1. Faça o download ou clone do repositório:
   ```bash
   git clone https://github.com/<seu-usuario>/<seu-repo>.git
   cd <seu-repo>
   ```
2. Abra o arquivo `index.html` no navegador (duplo clique ou `Ctrl + O`).  
3. Pronto! O site carrega diretamente sem precisar de instalação.

---

## 🌐 Como publicar no GitHub Pages

### 🔹 1. Subir os arquivos

- Crie um repositório no [GitHub](https://github.com) e envie os arquivos:
  - `index.html`
  - `README.md`
  - `LICENSE`

### 🔹 2. Ativar o GitHub Pages

1. Vá em **Settings → Pages**.  
2. Em **Source**, selecione:
   - **Branch:** `main`  
   - **Folder:** `/ (root)`  
3. Clique em **Save**.

Após alguns minutos, o site estará disponível em:

```
https://<seu-usuario>.github.io/<seu-repo>/
```

---

## 🧰 Personalização

Você pode editar o conteúdo diretamente no `index.html`.  
Algumas ideias de melhoria:

- Adicionar uma pasta `assets/` para imagens, PDFs ou ícones.  
- Inserir metadados no `<head>` para SEO e compartilhamento:
  ```html
  <meta name="description" content="Análise do ataque de ransomware à Charles Darwin School, em Londres.">
  <meta property="og:title" content="Ataque de Ransomware — Charles Darwin School">
  <meta property="og:locale" content="pt_BR">
  ```
- Incluir favicon e logotipo da instituição (caso aplicável).  
- Criar uma versão traduzida (`index-en.html`) para público internacional.

---

## 🔒 Boas práticas de segurança

- 🚫 **Nunca publique dados pessoais ou informações sensíveis reais.**  
- 📘 Use o conteúdo apenas para **propósitos educacionais, acadêmicos e de conscientização.**  
- 🧩 Anonimize qualquer dado técnico ou log real usado para ilustração.  

---

## 📚 Fontes e referências

- 📄 Relatório técnico: *Instituição e Resumo das Fases do Ataque.pdf* (documento base).  
- 🧱 Estrutura e estilo: baseados no arquivo `index.html` original.  
- 📰 Notícia de apoio: *The Record* — “Ransomware attack forces London high school to close”.  
- 🔐 Boas práticas: *National Cyber Security Centre (UK)* — diretrizes contra ransomware.

---

## ⚖️ Licença

Este projeto é distribuído sob a **MIT License**.  
Você é livre para copiar, modificar e redistribuir, desde que mantenha os créditos originais.

📜 Consulte o arquivo [`LICENSE`](LICENSE) para o texto completo.

---

## 👤 Autor

**Pauloygor Feitosa Martins**  
💻 Desenvolvedor e criador do projeto educacional sobre segurança digital  
📍 Brasil  
🌐 GitHub: [github.com/Pauloygor](https://github.com/Pauloygor)

---

## 🚀 Dica final

Após o deploy no GitHub Pages, o site estará ativo em:

👉 `https://<seu-usuario>.github.io/<seu-repo>/`

O `README.md` será exibido no repositório, servindo como **documentação completa**, enquanto o `index.html` será o **site acessível publicamente**.

---

> 📘 *Projeto criado com fins educacionais para promover a conscientização sobre segurança cibernética e resposta a incidentes.*
```

---

Pronto ✅  
Você só precisa colar esse conteúdo no seu `README.md`, substituir `<seu-usuario>` e `<seu-repo>` pelo nome do seu perfil e repositório no GitHub — e seu projeto estará pronto para ser publicado no **GitHub Pages**.