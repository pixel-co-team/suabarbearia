# 📝 INSTRUÇÕES PARA PREENCHER OS DADOS DA LANDING PAGE

## ⚠️ IMPORTANTE
Esta landing page foi criada SEM dados fictícios. Todos os campos estão marcados como **[INSERIR ...]** para que você preencha com informações **REAIS** do seu negócio.

## 📋 CHECKLIST DE DADOS PARA PREENCHER

### 1. DADOS DE CONTATO
Procure e substitua no arquivo `index.html`:

- **[INSERIR_NUMERO_WHATSAPP]** → Número do WhatsApp no formato internacional
  - Formato: `5511999999999` (sem espaços, parênteses ou hífens)
  - Exemplo: `5511987654321`
  - Aparece em: Menu, Botão Hero, Seção Contato, Footer

- **[INSERIR TELEFONE]** → Número de telefone formatado
  - Formato: `(11) 3333-3333`
  - Aparece em: Seção Contato, Footer
  - Para o link `href`, use: `tel:+551133333333` (sem espaços)

- **[INSERIR EMAIL]** → E-mail de contato
  - Formato: `contato@seunegocio.com.br`
  - Aparece em: Seção Contato, Footer

- **[INSERIR_EMAIL]** (no href) → Mesmo e-mail sem espaços
  - Para o link `href`, use: `mailto:seuemail@dominio.com`

- **[INSERIR ENDEREÇO COMPLETO]** → Endereço físico
  - Formato: `Rua Exemplo, 123 - Bairro - Cidade, UF`
  - Aparece em: Seção Contato

### 2. ESTATÍSTICAS DO HERO
Procure e substitua:

- **[INSERIR NÚMERO]** → Número de clientes atendidos
  - Exemplos: `5000+`, `1200+`, `500+`
  
- **[INSERIR ANOS]** → Anos de experiência
  - Exemplos: `10+`, `5+`, `15+`
  
- **[INSERIR NOTA]** → Avaliação média
  - Formato: `4.9`, `5.0`, `4.8`

### 3. PREÇOS DOS SERVIÇOS
Procure e substitua as 3 ocorrências de **[INSERIR PREÇO]**:

- Corte Clássico: `A partir de R$ XX`
- Barba & Corte: `A partir de R$ XX`
- Tratamento Capilar: `A partir de R$ XX`

### 4. DEPOIMENTOS (3 clientes)
Para cada depoimento, preencha:

#### Depoimento 1:
- **[INSERIR DEPOIMENTO DO CLIENTE 1]** → Texto do depoimento
- **[INICIAIS]** → Iniciais do nome (ex: `RC`)
- **[NOME DO CLIENTE]** → Nome completo ou primeiro nome
- **[TEMPO COMO CLIENTE]** → Tempo (ex: `Cliente há 2 anos`)

#### Depoimento 2:
- **[INSERIR DEPOIMENTO DO CLIENTE 2]**
- **[INICIAIS]**
- **[NOME DO CLIENTE]**
- **[TEMPO COMO CLIENTE]**

#### Depoimento 3:
- **[INSERIR DEPOIMENTO DO CLIENTE 3]**
- **[INICIAIS]**
- **[NOME DO CLIENTE]**
- **[TEMPO COMO CLIENTE]**

---

## 🔍 COMO FAZER AS SUBSTITUIÇÕES

### Opção 1: Editor de Código (VS Code, Sublime, etc.)
1. Abra o arquivo `index.html`
2. Use `Ctrl + H` (ou `Cmd + H` no Mac)
3. Procure por: `[INSERIR TELEFONE]` (exemplo)
4. Substitua por: `(11) 3333-3333` (seu dado real)
5. Clique em "Substituir Tudo"
6. Repita para cada placeholder

### Opção 2: Buscar e Substituir Manual
1. Use `Ctrl + F` para procurar cada `[INSERIR`
2. Substitua manualmente cada ocorrência

---

## ✅ CHECKLIST FINAL

Antes de publicar, verifique:

- [ ] Todos os placeholders `[INSERIR ...]` foram substituídos
- [ ] Números de telefone estão corretos e funcionando
- [ ] Links do WhatsApp abrem corretamente no celular
- [ ] E-mail está correto
- [ ] Endereço está atualizado
- [ ] Preços estão atualizados
- [ ] Depoimentos são reais (ou remova a seção se não tiver)
- [ ] Testou todos os links

---

## 🎨 PERSONALIZAÇÕES ADICIONAIS (OPCIONAIS)

### Imagens
Substitua as imagens placeholder:
- `hero-image.jpg` → Foto principal da barbearia
- `sobre-image.jpg` → Foto da equipe ou ambiente

### Redes Sociais
Na seção de contato, atualize os links:
- Instagram: Linha ~453
- Facebook: Linha ~460
- YouTube: Linha ~468

### Cores (se quiser mudar)
Edite o arquivo `style.css`, linhas 2-7:
```css
:root {
    --black: #1a1a1a;
    --gold: #D4AF37;  /* Cor principal */
    --white: #FFFFFF;
}
```

---

## ❓ DÚVIDAS?

Se algum placeholder não foi encontrado ou você precisa de ajuda, procure no arquivo `index.html` por:
- `[INSERIR` (com colchetes)
- Todos os placeholders começam com `[` e terminam com `]`

**Boa sorte com sua Landing Page! 🚀**
