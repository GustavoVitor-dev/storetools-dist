# StoreTools

**Suíte de ferramentas internas da Rede Store Supermercados** — balanços de
Açougue e HFG (Hortifrúti, Frios e Fatiados) e geração de pedidos de carne para o
WinThor, tudo num único programa.

> Uso interno. Requer chave de licença para ativação.

---

## 📥 Instalação

1. Baixe o **`StoreToolsSetup.exe`** na seção **[Releases](../../releases/latest)**.
2. Execute o instalador.
   - Se o Windows mostrar *"O Windows protegeu seu PC"* (SmartScreen), clique em
     **Mais informações → Executar assim mesmo**. É esperado e seguro.
3. A instalação é por-usuário (**não pede senha de administrador**) e cria atalhos
   no **Menu Iniciar** e na **Área de Trabalho**.

**Requisitos:** Windows 10 ou 11 (64 bits).

---

## 🔑 Primeira abertura — Ativação

Na primeira vez, o StoreTools pede a **chave de licença**:

1. Digite a chave fornecida e clique em **Ativar**.
2. A licença é vinculada a este computador.
3. Pronto — nas próximas vezes abre direto, sem pedir a chave novamente.

> Problemas com a licença? Use o botão **💬 Suporte/Dúvida** no canto superior do
> programa.

---

## 🔄 Atualizações automáticas

Ao abrir, o StoreTools verifica se há uma versão mais nova. Havendo, ele oferece
**Baixar e instalar** — basta confirmar que ele baixa, atualiza e reabre sozinho.

---

## 🧰 As ferramentas

No menu principal, clique no card da ferramenta desejada.

### 🥩 Balanço Açougue
Balanço semanal de carnes bovinas, suínas e diversos.

1. **Importar Arquivos:** selecione os extratos do WinThor:
   - Extrato Açougue (PDF — Rotina 1118)
   - Extrato Frios (PDF — Rotina 1118)
   - Relatório de Entrada/Saída (XLS) — **obrigatório**
   - Clique em **Processar Arquivos**.
2. **Contagem de Balanço:** digite a contagem física de cada produto (use **Enter**
   para pular ao próximo campo). Pode **Salvar Rascunho** a qualquer momento.
3. **Gerar Relatório:** confira o período e a loja e gere a planilha `.xlsx`.

### 🥬 Balanço HFG
Balanço semanal de Hortifrúti, Frios e Fatiados.

1. Selecione os arquivos: **Relatório 8070** e **Planilha Depósito**.
2. Clique em **Preencher Contagem** e informe a contagem física dos produtos
   (navegação por **Enter**, com rolagem automática).
3. Informe a **data do balanço** (o dia da semana é preenchido automaticamente) e o
   **número da loja**. Ajuste os **limites de alerta** se necessário (botão ⚙ Alertas).
4. Clique em **Gerar Balanço**. A planilha traz três abas: *Resumo Executivo*,
   *Planilha CPD* e *Controle de Perdas*.

### 🐖 Pedido de Carne
Gera planilhas de importação de carcaças para o WinThor.

1. Escolha o **tipo** (Suíno, Dianteiro, Traseiro ou Vaca Casada).
2. Preencha **Nº da NF**, **Valor da NF** e **Peso Bruto**.
3. (Opcional) Ajuste os percentuais em **⚙ Cortes**.
4. Selecione a pasta de destino e clique em **Gerar Importação**.
   - Para gerar Dianteiro/Traseiro/Vaca Casada de uma vez, use **Gerar múltiplos tipos**.

---

## ❓ Suporte

Dúvidas ou problemas: use o botão **💬 Suporte/Dúvida** dentro do programa, ou fale
com o responsável pelo TI/CPD da rede.

---

*StoreTools — Rede Store Supermercados.*
