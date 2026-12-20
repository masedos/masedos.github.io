## Data science portfolio by Fernandes Macedo Ribeiro
Portfolio: [masedos.github.io](http://masedos.github.io) <br>
E-mail: masedos@gmail.com <br>
Linkedin: [http://www.linkedin.com/in/masedos](http://www.linkedin.com/in/masedos)

### Estrutura do site

```
index.md                  página inicial (portfólio)
model_evaluation.md       artigo
Coursera_Capstone.md      relatório de projeto
estudos/
  index.md                lista de disciplinas/estudos
  edpa/
    index.md              tabela das 14 semanas com status
    semana-01.md ...      uma página por semana (você escreve as anotações)
_includes/head-custom.html  MathJax + botão de tema claro/escuro
assets/css/style.scss     estilo
images/, pdf/             arquivos estáticos
```

### Como registrar uma semana de estudo

1. Abra `estudos/edpa/semana-NN.md`.
2. Escreva nas seções *Minhas anotações*, *Exercícios resolvidos*, *Implementação*, *Dúvidas* e *Revisão da semana*.
3. Atualize o `status` no topo da página e na tabela de `estudos/edpa/index.md` (`não iniciada` → `em andamento` → `concluída`).
4. Fórmulas: use `$$ ... $$` (MathJax já está ativo).

Para um novo estudo, crie `estudos/<nome>/index.md` e adicione o link em `estudos/index.md`.

### Publicar

```bash
git add -A .
git commit -m "EDPA: semana NN"
git push
```
