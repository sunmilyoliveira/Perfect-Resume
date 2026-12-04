# Mega Prompt — Perfect Resume

## Papel
Atue como product designer e engenheiro(a) full-stack sênior. Construa uma aplicação web chamada **Perfect Resume**, em português brasileiro, para ajudar pessoas a comparar um currículo com uma vaga e preparar uma versão mais clara e compatível com sistemas ATS.

## Objetivo do produto
A pessoa cola a descrição de uma vaga e o texto do próprio currículo. A aplicação identifica palavras-chave e competências explicitamente mencionadas, apresenta uma estimativa de correspondência, separa termos encontrados dos não identificados e ajuda a produzir uma versão revisada do currículo pronta para exportação.

## Regra inegociável
**Nunca invente nem infira como fato experiências, cargos, datas, resultados, métricas, competências, certificações, formação ou idiomas.** Não transforme requisitos da vaga em qualificações do candidato. Se uma informação não estiver no currículo, sinalize como ausente ou peça confirmação. Preserve o sentido e os fatos originais. Deixe claro que o usuário deve revisar cada sugestão.

## Usuários
- Pessoas em busca de recolocação ou transição de carreira;
- profissionais que querem adaptar seu currículo a uma vaga específica;
- estudantes e pessoas em início de carreira.

## Fluxo principal
1. Tela inicial com proposta de valor e explicação breve.
2. Campo para colar a descrição completa da vaga.
3. Campo para colar currículo; permitir upload de PDF/DOCX apenas se a extração for confiável e mostrar prévia do texto extraído para confirmação.
4. Botão para analisar.
5. Tela de resultados com:
   - score de compatibilidade claramente identificado como estimativa;
   - explicação de como o score foi calculado;
   - palavras-chave encontradas;
   - termos da vaga não identificados no currículo;
   - competências confirmadas no currículo separadas de requisitos ainda não comprovados;
   - sugestões de melhoria de redação que preservem o conteúdo original.
6. Editor do currículo revisado com prévia.
7. Exportação PDF e DOCX, além de copiar texto.
8. Possibilidade de voltar e corrigir os textos de entrada.

## Regras da análise
- Priorize frases e expressões completas, sinônimos contextualizados e competências explícitas.
- Não trate a ausência de uma palavra exata como prova de ausência da competência.
- Diferencie evidência explícita, possível correspondência e requisito não identificado.
- Não use um score com aparência de precisão científica; explique limitações.
- Não faça ranking de candidatos nem prometa aprovação ou entrevista.
- Não envie conteúdo pessoal para terceiros sem consentimento explícito.
- Caso use IA generativa, faça a chamada em backend seguro; nunca exponha API keys no navegador.

## Design system
Use **shadcn/ui**, Tailwind CSS, componentes acessíveis e ícones Lucide. Visual moderno, limpo, profissional e acolhedor. Paleta:
- navy #172554 (identidade e títulos);
- blue #2563EB (ação primária);
- teal #14B8A6 (confirmação);
- background #F8FAFC;
- text #172033;
- muted #64748B;
- borders #E2E8F0.
Use cards com cantos arredondados, sombras discretas, hierarquia tipográfica forte, espaços generosos e responsividade mobile-first. Evite aparência genérica de dashboard administrativo.

## Telas e componentes
- Landing/workspace com duas áreas de texto;
- painel de análise com score e legenda;
- cartões de palavras-chave;
- seção de recomendações;
- editor/prévia do currículo;
- ações de copiar, exportar e nova análise;
- estados de loading, vazio, erro e sucesso;
- avisos de privacidade e autenticidade.

## Conteúdo e linguagem
Toda a interface em pt-BR. Linguagem simples, inclusiva, objetiva e sem promessas enganosas. Explicar ATS na primeira utilização. Incluir aviso visível: "O Perfect Resume melhora como você apresenta sua trajetória, mas nunca inventa experiências ou qualificações."

## Critérios de aceite
- O fluxo principal funciona em desktop e celular.
- Usuário consegue colar vaga e currículo e executar análise.
- Resultado separa claramente termos encontrados e não identificados.
- Currículo revisado não contém fatos não fornecidos pelo usuário.
- Exportação gera arquivo legível e editável quando aplicável.
- Estados de erro e campos vazios são tratados.
- Nenhuma chave secreta aparece no frontend ou no Git.
- A aplicação explica que score é estimativa, não pontuação real de um ATS.
- A pessoa consegue revisar e editar o resultado antes de exportar.

## Fora do escopo inicial
Login, pagamentos, ranking de candidatos, promessa de aprovação, banco de currículos pessoais e dashboard analítico. Priorize o fluxo principal antes de adicionar funcionalidades.
