# Portfólio - Eduardo Silva

Site de portfólio responsivo desenvolvido para apresentação profissional como desenvolvedor Front-end.

## 🚀 Tecnologias

- HTML5
- CSS3 (com variáveis CSS e media queries)
- JavaScript (vanilla)
- Google Fonts (Poppins e Space Grotesk)

## 📱 Responsividade

O site é totalmente responsivo e otimizado para:
- **Desktop**: 1024px+
- **Tablet**: 768px - 1023px
- **Celular**: até 767px

### Breakpoints
- `@media (max-width: 900px)`: Ajustes para tablets e dispositivos menores
- `@media (max-width: 768px)`: Menu hamburger, layout de timeline ajustado
- `@media (max-width: 480px)`: Ajustes finos para smartphones

## 📦 Estrutura do Projeto

```
Site Portifolio/
├── index.html          # Arquivo principal HTML
├── styles.css          # Estilos CSS
├── img/                # Imagens do projeto
│   ├── Eduardo Silva.jpg
│   ├── Projeto 1.png
│   ├── Projeto 2.png
│   └── Projeto 3.png
├── .gitignore          # Arquivos ignorados pelo Git
├── netlify.toml        # Configuração Netlify
└── README.md           # Este arquivo
```

## 🛠️ Como Executar Localmente

1. Clone o repositório:
```bash
git clone https://github.com/antigravityapp20-bot/Site-Portif-lio-Eduardo-Silva.git
cd Site-Portif-lio-Eduardo-Silva
```

2. Abra o arquivo `index.html` em seu navegador, ou use um servidor local:
```bash
# Com Python 3
python -m http.server 8000

# Com Node.js (http-server)
npx http-server
```

3. Acesse `http://localhost:8000` no navegador

## 🌐 Deploy no GitHub

1. Crie um repositório no GitHub
2. Inicialize o Git no projeto:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/antigravityapp20-bot/Site-Portif-lio-Eduardo-Silva.git
git push -u origin main
```

## 🚀 Deploy no Netlify

### Opção 1: Via GitHub (Recomendado)

1. Conecte sua conta do GitHub no [Netlify](https://app.netlify.com)
2. Clique em "Add new site" → "Import an existing project"
3. Selecione o repositório do GitHub
4. Configure as build settings (não necessário para sites estáticos):
   - **Build command**: (deixe em branco)
   - **Publish directory**: `/` (raiz do projeto)
5. Clique em "Deploy site"

### Opção 2: Via Drag & Drop

1. Acesse [app.netlify.com/drop](https://app.netlify.com/drop)
2. Arraste a pasta do projeto para a área indicada
3. O Netlify fará o deploy automaticamente

### Opção 3: Via Netlify CLI

1. Instale o Netlify CLI:
```bash
npm install -g netlify-cli
```

2. Faça login:
```bash
netlify login
```

3. Deploy:
```bash
netlify deploy --prod
```

## ⚙️ Configuração Netlify

O arquivo `netlify.toml` contém as configurações de deploy:
- Redirecionamentos
- Headers de segurança
- Configurações de build

## 🎨 Recursos do Site

- **Tema Claro/Escuro**: Alternância de tema com persistência
- **Animações**: Efeitos de fade-in, hover e transições suaves
- **Menu Responsivo**: Menu hamburger para dispositivos móveis
- **Timeline de Experiência**: Layout responsivo para apresentação de experiência
- **Grid de Projetos**: Cards de projetos com efeitos visuais
- **Formulário de Contato**: Interface para contato (Telegram e WhatsApp)
- **Scroll Progress**: Barra de progresso de leitura
- **Botão Voltar ao Topo**: Navegação facilitada

## 📝 Personalização

Para personalizar o site com suas informações:

1. Edite `index.html`:
   - Nome e bio na seção hero
   - Informações na seção "Sobre"
   - Experiência na timeline
   - Projetos na seção de projetos
   - Links de contato

2. Substitua as imagens na pasta `img/`:
   - `Eduardo Silva.jpg`: Sua foto de perfil
   - `Projeto 1.png`, `Projeto 2.png`, `Projeto 3.png`: Capturas dos seus projetos

3. Ajuste as cores em `index.html` (variáveis CSS):
```css
:root {
    --bg-primary: #041428;
    --gold: #e8b94a;
    --teal: #4fd1c5;
    /* ... */
}
```

## 📄 Licença

Este projeto é open source e está disponível sob a licença MIT.

## 👤 Autor

**Eduardo Silva** - Desenvolvedor Front-end

---

Desenvolvido com ❤️ para apresentação profissional
