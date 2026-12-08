ARQUITETURA.md
Escala Serviço CBMCE
Versão: 2.5.1
Autor: Hermano Rodrigues ©
Licença: Proprietária - Todos os direitos reservados
Hospedagem: GitHub Pages
Tecnologia: HTML5, CSS3 e JavaScript Vanilla
Modelo de Execução: Client-Side SPA (Single Page Application)

1. Visão Geral
A aplicação Escala Serviço CBMCE foi desenvolvida com o objetivo de auxiliar militares do Corpo de Bombeiros Militar do Ceará (CBMCE) no gerenciamento de suas escalas operacionais, controle de serviços extraordinários (DSRO), horas-aula, permutas e previsão de recebimentos.

O sistema opera integralmente no navegador do usuário, sem dependência de servidor, banco de dados externo ou APIs proprietárias.

Todos os dados são armazenados localmente utilizando o mecanismo de armazenamento persistente do navegador (LocalStorage).

2. Objetivos do Sistema
A aplicação tem como finalidade:

Gerenciar escalas operacionais.
Calcular automaticamente ciclos de serviço.
Permitir ajustes individuais por meio de permutas.
Registrar DSRO.
Registrar horas-aula.
Agrupar recebimentos por competência.
Gerar relatórios visuais.
Compartilhar escalas.
Exportar eventos para aplicativos de calendário.
Disponibilizar funcionamento offline parcial.
3. Arquitetura Geral
Diagrama de Alto Nível
┌─────────────────────────────┐
│           Usuário           │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Interface Web SPA      │
│       HTML + CSS + JS       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Camada de Negócio      │
│                             │
│ • Escalas                   │
│ • Permutas                  │
│ • DSRO                      │
│ • Horas Aula                │
│ • Financeiro                │
│ • Exportações               │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        LocalStorage         │
│   Persistência de Dados     │
└─────────────────────────────┘
4. Estrutura da Aplicação
A aplicação está organizada em uma única página HTML contendo:

HTML
│
├── Interface do Calendário
├── Dashboard de Horas
├── Modal de Edição
├── Sistema de Temas
├── Exportações
└── Controle Financeiro
Todo o comportamento da aplicação é controlado por JavaScript Vanilla encapsulado em:

(function() {
   // aplicação
})();
Essa abordagem reduz a poluição do escopo global.

5. Camadas da Aplicação
5.1 Camada de Apresentação
Responsável pela interface com o usuário.

Tecnologias
HTML5
CSS3
Flexbox
CSS Grid
Componentes
Header
Navegação por abas
Calendário mensal
Dashboard de indicadores
Gráfico financeiro
Modal de edição
Rodapé
5.2 Camada de Negócio
Responsável pelas regras operacionais.

Principais responsabilidades
Cálculo das escalas.
Controle de permutas.
Controle de DSRO.
Controle de horas-aula.
Agrupamento financeiro.
Compartilhamento.
Exportação de eventos.
5.3 Camada de Persistência
Responsável pelo armazenamento dos dados.

Tecnologia
localStorage
Características
Persistência local.
Independência de rede.
Baixa latência.
Sem dependência de backend.
6. Estruturas de Dados
Data Base
escala_baseDate
Exemplo:

2026-12-01
Padrão Inicial
escala_basePattern
Valores:

1x3
2x6
Permutas
escala_permutas
Estrutura:

{
  "2026-12-08": true
}
Notas
escala_notes
Estrutura:

{
  "2026-12-08": "🚒 Viatura / ABT"
}
DSRO
escala_dsro
Estrutura:

{
  "2026-12-08": {
    "hours": 24,
    "payMonth": "2027-01"
  }
}
Horas Aula
escala_aula
Estrutura:

{
  "2026-12-10": {
    "hours": 4,
    "payMonth": "2027-01"
  }
}
Reinícios de Ciclo
escala_reinicios
Estrutura:

[
  {
    "date": "2026-12-10",
    "pattern": "2x6"
  }
]
7. Regras de Negócio
Ciclo 1x3
Representa:

24h de serviço
72h de folga
Implementação:

Dia 0 = Serviço
Dia 1 = Folga
Dia 2 = Folga
Dia 3 = Folga
Ciclo 2x6
Representa:

48h de serviço
6 dias de folga
Implementação:

Dia 0 = Serviço
Dia 1 = Serviço
Dias 2-7 = Folga
Permutas
Uma permuta altera somente a data selecionada.

Características:

Não modifica o ciclo principal.
Não altera dias subsequentes.
Pode ser revertida.
DSRO
Permite lançamento de:

8h
12h
24h
Campos obrigatórios:

Horas
Mês de pagamento
Horas Aula
Permite lançamento de:

00:30
01:00
01:30
02:00
02:30
03:00
04:00
05:00
06:00
Campos obrigatórios:

Horas
Mês de pagamento
8. Fluxos do Sistema
Fluxo de Escala
Usuário
  ↓
Seleciona data inicial
  ↓
Seleciona padrão
  ↓
Sistema calcula ciclo
  ↓
Calendário é renderizado
Fluxo de DSRO
Usuário
  ↓
Seleciona dia
  ↓
Abre modal
  ↓
Seleciona DSRO
  ↓
Seleciona mês de pagamento
  ↓
Confirma
  ↓
Sistema salva em LocalStorage
Fluxo de Hora Aula
Usuário
  ↓
Seleciona dia
  ↓
Seleciona carga horária
  ↓
Seleciona mês de pagamento
  ↓
Confirma
  ↓
Sistema salva dados
Fluxo Financeiro
DSRO
     \
      \ 
       → Agrupamento por competência
      /
Hora Aula
Resultado:

Horas por mês
Previsão de recebimento
Gráfico consolidado
9. Integrações Externas
html2canvas
Biblioteca utilizada:

html2canvas 1.4.1
Responsável por:

Captura da escala
Geração de imagem PNG
Compartilhamento
Google Calendar
Responsável por:

Exportação de eventos
Eventos gerados:

Serviço
DSRO
Hora Aula
Arquivo ICS
Permite importação em:

Google Agenda
Outlook
Apple Calendar
Thunderbird
10. Funções Principais
render()
Responsável por:

Renderizar o calendário.
Atualizar indicadores.
Atualizar informações visuais.
renderFinanceiro()
Responsável por:

Agrupar lançamentos.
Construir gráficos.
Gerar previsão financeira.
openDayOptions()
Responsável por:

Abrir modal da data selecionada.
applyCycleFromSelected()
Responsável por:

Aplicar novo ciclo a partir da data.
getEffectiveRule()
Responsável por:

Descobrir qual regra está vigente em uma data.
11. Segurança
A aplicação não armazena:

Senhas
Dados bancários
Dados governamentais
Informações sigilosas
Características:

Sem backend
Sem autenticação
Sem transmissão de dados
Armazenamento exclusivamente local
12. Requisitos Não Funcionais
Compatibilidade
Safari
Chrome
Edge
Firefox
Responsividade
Suporte para:

Smartphones
Tablets
Desktop
Disponibilidade
Hospedagem:

GitHub Pages
HTTPS
Performance
Características:

Client-Side
Sem banco remoto
Sem APIs obrigatórias
Baixo tráfego de rede
13. Evolução Planejada
Curto Prazo
Rodapé institucional.
Backup JSON.
Importação de backup.
PWA.
Médio Prazo
Notificações Push.
Relatórios PDF.
Exportação Excel.
Estatísticas anuais.
Longo Prazo
Firebase.
Sincronização em nuvem.
Multiusuário.
Perfis por militar.
Gestão por guarnição.
14. Direitos Autorais
© 2026 Hermano Rodrigues.

Todos os direitos reservados.

Esta aplicação, incluindo seu código-fonte, arquitetura, interface gráfica, identidade visual, lógica de negócio, documentação técnica, fluxos operacionais e demais componentes, é protegida pela Lei nº 9.610/1998 (Lei de Direitos Autorais).

É proibida a reprodução, distribuição, modificação, engenharia reversa, comercialização ou utilização total ou parcial sem autorização prévia e expressa do autor.

O uso não autorizado poderá sujeitar o infrator às medidas administrativas, civis e penais cabíveis.

Informações do Projeto
Item	Valor
Nome	Escala Serviço CBMCE
Versão	2.5.1
Autor	Hermano Rodrigues
Plataforma	Web SPA
Hospedagem	GitHub Pages
Persistência	LocalStorage
Linguagem	JavaScript Vanilla
Framework	Nenhum
Banco de Dados	Não utilizado
Licenciamento	Proprietário
