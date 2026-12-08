# A.B Técnico de Informática — Site

Site institucional estático da **A.B Técnico de Informática** (Adriano Bonifácio), otimizado para SEO e com **GitHub Actions** configurado para publicação automática.

## Conteúdo do site

- Página inicial com apresentação
- Serviços
- Tabela de preços
- Dicas rápidas
- FAQ
- Contato (WhatsApp)

## SEO já implementado

- Title e meta description otimizados com palavras-chave locais
- Open Graph + Twitter Card
- Schema.org (LocalBusiness + ProfessionalService)
- robots.txt e sitemap.xml
- Hierarquia de headings correta
- Textos alternativos nas imagens

---

## Como publicar (com GitHub Actions)

### 1. Criar o repositório
Crie um repositório no GitHub (exemplo: `ab-tecnico`).

### 2. Enviar os arquivos
Faça upload de **todos** os arquivos desta pasta (incluindo a pasta `.github`).

### 3. Ativar GitHub Pages + Actions

1. Vá em **Settings → Pages**
2. Em **Build and deployment**:
   - Source: selecione **GitHub Actions**
3. Salve

### 4. Fazer o primeiro push
Assim que você enviar os arquivos para a branch `main`, o workflow vai rodar automaticamente e publicar o site.

Você pode acompanhar o progresso na aba **Actions** do repositório.

### 5. Atualizar as URLs (importante)

Depois que o site estiver online, substitua em todos os arquivos a URL placeholder:

```
https://seu-usuario.github.io/ab-tecnico/
```

Pela URL real (exemplo: `https://adriano-bonifacio.github.io/ab-tecnico/`).

Arquivos que precisam da troca:
- `index.html`
- `robots.txt`
- `sitemap.xml`

### 6. (Opcional) Google Search Console
Cadastre o site e envie o `sitemap.xml`.

---

## Estrutura de arquivos

```
ab-site/
├── .github/
│   └── workflows/
│       └── deploy.yml      ← GitHub Actions
├── index.html
├── robots.txt
├── sitemap.xml
├── README.md
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
    └── hero.jpg
```

## Personalização rápida

- **WhatsApp**: altere o número em `index.html` (procure por `554196712957`)
- **Cores**: edite as variáveis em `css/style.css` (`:root`)
- **Preços e textos**: edite diretamente no `index.html`

---

© A.B Técnico de Informática · Curitiba – PR
