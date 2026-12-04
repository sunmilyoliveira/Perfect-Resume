# Perfect Resume

**Seu currículo, melhor direcionado.**

O Perfect Resume é um MVP web que compara o texto de um currículo com a descrição de uma vaga, identifica palavras-chave presentes e não identificadas e organiza uma cópia do currículo para revisão e exportação.

## Problema

Pessoas qualificadas podem ter dificuldade para demonstrar a aderência de seus currículos aos requisitos descritos em uma oportunidade. Sistemas ATS (*Applicant Tracking Systems*) podem apoiar a triagem de candidaturas, e currículos pouco claros ou que não apresentam termos relevantes podem dificultar a leitura automatizada.

## Solução

O Perfect Resume oferece um fluxo simples:
1. A pessoa cola a descrição da vaga.
2. Cola o texto do próprio currículo.
3. Recebe uma estimativa de correspondência textual, com termos encontrados e não identificados.
4. Obtém uma cópia organizada para revisar, copiar, imprimir ou salvar em PDF.

## Regra de integridade

A aplicação não deve inventar experiências, cargos, resultados, datas, competências, certificações ou qualificações. Termos ausentes são apresentados como pontos para conferência — nunca como habilidades que o candidato deve declarar sem possuir. A pessoa deve revisar o conteúdo antes de utilizá-lo.

## Como a análise funciona nesta versão

O MVP atual executa a análise localmente no navegador:
- normaliza acentos e caixa do texto;
- identifica um conjunto de termos relevantes e palavras recorrentes na descrição da vaga;
- verifica se esses termos aparecem no currículo;
- calcula uma estimativa simples: termos encontrados divididos pelo total de termos considerados;
- apresenta as correspondências e ausências separadamente.

**Importante:** esse percentual é uma heurística de correspondência textual criada para o protótipo. Não é uma pontuação oficial de ATS, não avalia semântica, senioridade, contexto ou qualidade da experiência e não prevê aprovação em processos seletivos.

A versão inicial não usa IA generativa nem envia os textos para um servidor. O currículo organizado preserva o texto fornecido e acrescenta uma nota de revisão; não reescreve automaticamente experiências. Isso é intencional para evitar atribuir ao candidato informações que ele não forneceu.

## Mega prompt

O prompt de construção e a direção de produto estão em [docs/mega-prompt.md](docs/mega-prompt.md).

## Tecnologias

- HTML, CSS e JavaScript nativos no MVP inicial;
- interface responsiva e acessível;
- GitHub Actions e GitHub Pages para publicação;
- direção visual inspirada no shadcn/ui para a futura evolução em React + Tailwind.

## Executar localmente

Como a primeira versão é estática, basta abrir `index.html` em um navegador. Para uma experiência mais próxima de hospedagem, use qualquer servidor estático local.

## Publicação

URL prevista no GitHub Pages: https://sunmilyoliveira.github.io/Perfect-Resume/

O deploy é automatizado pelo workflow em `.github/workflows/pages.yml`, após a configuração do GitHub Pages para usar GitHub Actions. **Atenção para a primeira publicação:** o GitHub Pages ainda precisa ser ativado uma vez nas configurações do repositório. Acesse Settings → Pages → Build and deployment → Source e selecione **GitHub Actions**. Depois disso, o workflow publica automaticamente a cada atualização na branch `main`.

## Próximas evoluções

- integrar um modelo de IA por backend seguro para análise contextual e reescrita assistida;
- permitir importação de PDF/DOCX e exportação DOCX;
- criar testes automatizados para análise e preservação de fatos;
- adicionar histórico opcional de versões, com consentimento;
- ampliar acessibilidade, SEO e documentação.

## Privacidade e segurança

Nesta versão, os textos permanecem no navegador e não são enviados a uma API. Não insira informações sensíveis de terceiros. Uma futura integração com IA deverá usar backend e segredos protegidos; chaves privadas nunca devem ser colocadas no código do frontend ou versionadas no GitHub.

## Status

MVP funcional implementado; publicação pública pendente da ativação inicial do GitHub Pages e da validação do deploy. A análise é demonstrativa e deve ser apresentada como apoio à revisão do currículo, não como ferramenta de decisão de contratação.
