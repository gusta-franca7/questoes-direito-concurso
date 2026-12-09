# Questões de Direito para Concursos

Banco de 315 questões de Direito para concursos policiais, de tribunal e do legislativo (PC-SP, PC-MG, PC-PE, PC-DF, PM-SP, PM-BA, TJ-SP, Câmara dos Deputados, SEJUSP-MG, SEJUS-CE e Guarda Municipal):

- **282 questões de provas reais** (FGV, Cebraspe, Vunesp, IBFC, Instituto AOCP e CPCON/UEPB), com gabarito oficial;
- **33 questões inéditas geradas por IA**, marcadas como "Inédita · gerada por IA".

Cada questão traz a lei seca do dispositivo cobrado, observação de alteração legislativa quando existe e comentário.

## Disciplinas

Direito Constitucional, Direito Administrativo, Direito Penal, Direito Processual Penal, Direitos Humanos e Legislação Especial.

## Recursos

- Filtros por disciplina, artigo/tema, banca, órgão, ano, tipo (múltipla escolha ou Certo/Errado), origem e situação
- Tesoura para riscar alternativas, caderno de erros e botão Refazer
- Simulado com cronômetro e resultado no final
- **Exportar** (dentro do Simulado): baixa um caderno `.html` (imprimir ou salvar em PDF, com folha de respostas e gabarito comentado opcional) ou um `.json`, só com as questões dos filtros escolhidos
- Desempenho por disciplina
- Anotações por questão (apenas no computador)
- **Caderno** por matéria ao lado das questões (no celular, abre pelo botão com ícone de caderno): 100 páginas pautadas, salvas no navegador, com botão "Baixar PDF para imprimir"
- Modo claro e escuro

Progresso e anotações ficam salvos no `localStorage` do navegador.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `index.html` | O site inteiro (HTML, CSS e JavaScript, sem build) |
| `questoes.json` | As 315 questões usadas pelo site |

## Formato de cada questão

```json
{
  "id": "SEJUSPMG22-32",
  "banca": "FGV", "orgao": "SEJUSP-MG", "cargo": "Agente de Segurança Penitenciário", "ano": 2022,
  "disc": "Direito Constitucional", "art": "CF, art. 5º, XXXIV",
  "lei": "texto da lei", "alt": "alteração legislativa ou vazio",
  "enun": "enunciado", "alts": ["A", "B", "C", "D", "E"], "gab": 0,
  "com": "comentário", "fonte": "prova e gabarito usados", "tipo": "real | gerada"
}
```

Certo/Errado: `alts` = `["Certo","Errado"]`, `gab` 0 = Certo, 1 = Errado.

## GitHub Pages

Em **Settings › Pages**: *Deploy from a branch*, branch `main`, pasta `/ (root)`. O site fica em `https://gusta-franca7.github.io/questoes-direito-concurso/`.

Para testar localmente: `python -m http.server 8000` na pasta e abrir `http://localhost:8000`.

Site irmão: [Questões de Informática](https://gusta-franca7.github.io/questoes-informatica-concurso/).
