````md
# 📚 Miniguia de Estudos — Clean Code e Engenharia de Software com Uncle Bob

## 🎯 Objetivo

Este projeto tem como objetivo consolidar conhecimentos em desenvolvimento de software com base nos ensinamentos de **Robert C. Martin (Uncle Bob)**, um dos maiores nomes da engenharia de software moderna.

O foco principal deste estudo está na aplicação de boas práticas de programação, arquitetura limpa, responsabilidade profissional e construção de sistemas sustentáveis ao longo do tempo.

Além disso, foi utilizado o apoio de Inteligência Artificial como ferramenta de estudo ativo, aplicando engenharia de prompts para:

- Compreender os fundamentos de Código Limpo
- Aprender princípios SOLID e boas práticas de arquitetura
- Refinar código com foco em legibilidade e manutenção
- Simular mentorias técnicas baseadas na metodologia de Uncle Bob

Este material foi construído com base na análise de livros, palestras, artigos técnicos e conteúdos educacionais relacionados à metodologia de Robert C. Martin.

---

## 🧪 Metodologia de Estudo

Este projeto foi desenvolvido através da curadoria de múltiplas fontes confiáveis, incluindo:

- Livros técnicos
- Artigos especializados
- Entrevistas e palestras
- Conteúdo educacional online
- Simulações com IA

O foco principal foi transformar conceitos complexos em conhecimento aplicável no dia a dia de desenvolvimento.

---

## 📚 Curadoria de Fontes

- Clean Code — Robert C. Martin  
- Clean Architecture — Robert C. Martin  
- The Clean Coder — Robert C. Martin  
- Agile Software Development, Principles, Patterns and Practices  
- https://blog.cleancoder.com/  
- https://martinfowler.com/  
- https://refactoring.guru/

---

## 🤖 Engenharia de Prompts

### Prompt 1:

> Explique o conceito de Clean Code segundo Uncle Bob

### 📌 Resultado:

1. Código Limpo (Tático)

Funções Minúsculas: Devem ter idealmente de 2 a 4 linhas e fazer apenas uma coisa.

Nomenclatura Expressiva: Nomes de variáveis e funções devem revelar intenção, tornando comentários quase sempre desnecessários.

Regra do Escoteiro: "Deixe o código sempre um pouco mais limpo do que você o encontrou".

Qualidade: A única medida real de qualidade de código é o número de "WTFs por minuto" em uma revisão.

2. Arquitetura e Design

Arquitetura Gritante: A estrutura de pastas deve "gritar" o propósito do negócio (ex: Contabilidade) e não o framework usado (ex: Rails).

Independência de Detalhes: Banco de dados, UI e frameworks são detalhes de E/S e devem ficar atrás de fronteiras arquitetônicas.

Regra de Dependência: As dependências de código devem apontar apenas para as políticas de alto nível (regras de negócio).

SOLID: Cinco princípios para combater a rigidez e fragilidade do software.

3. Disciplinas de Desenvolvimento

TDD (Test-Driven Development): Ciclo Red-Green-Refactor para garantir "competência destemida" ao refatorar.

TPP (Transformation Priority Premise): À medida que os testes ficam mais específicos, o código deve se tornar mais genérico via transformações simples.

Code Katas: Prática repetitiva de exercícios fora do trabalho para criar memória muscular técnica.

4. Ética e Profissionalismo

Dizer "Não": O profissional deve recusar prazos impossíveis que forçariam a entrega de código sem qualidade.

Regra 40/20: Dedicar 40 horas ao trabalho e 20 horas ao autodesenvolvimento semanal (leitura, estudos).

Responsabilidade: É dever do programador garantir 100% de cobertura de testes; enviar código não testado ao QA é antiético.

Mentoria: O modelo de Aprendiz, Jornaleiro e Mestre é essencial para transmitir padrões técnicos e morais.


---

### Prompt 2:

> Quais princípios Robert C. Martin mais defende?

### 📌 Resultado:

1. Código Limpo (Nível Tático)

O objetivo central é que o código funcione como uma comunicação humana eficaz, priorizando a legibilidade para outros desenvolvedores.

Funções Minúsculas: Martin defende que as funções devem ser extremamente pequenas, idealmente com 2 a 4 linhas, e realizar apenas uma coisa.

Nomenclatura Expressiva: Nomes de variáveis e funções devem revelar intenção sem a necessidade de comentários, que são vistos como "falhas na expressão clara".

Regra do Escoteiro: "Deixe o código sempre um pouco mais limpo do que você o encontrou", promovendo a refatoração contínua como um imperativo moral.

Command Query Separation (CQS): Uma função deve alterar o estado de um objeto ou retornar informação, mas nunca ambos.

2. Design e Arquitetura (Nível Estratégico)

Ele promove estruturas que protegem o sistema contra a entropia e permitem mudanças fáceis.

SOLID: Um conjunto de cinco princípios (Responsabilidade Única, Aberto/Fechado, Substituição de Liskov, Segregação de Interface e Inversão de Dependência) fundamentais para um design robusto.

Arquitetura Gritante (Screaming Architecture): A estrutura de pastas de um sistema deve "gritar" seu propósito de negócio (ex: "Contabilidade") e não as ferramentas usadas (ex: "Rails").

Independência de Detalhes: Banco de dados, interfaces web e frameworks são considerados detalhes de E/S que devem ser mantidos atrás de fronteiras arquitetônicas.

 Uma boa arquitetura deve permitir adiar decisões tecnológicas até o último momento responsável.

3. Disciplinas de Desenvolvimento
Martin acredita que a competência técnica exige prática repetitiva e feedback rápido.

Test-Driven Development (TDD): Defende o ciclo Red-Green-Refactor e as "Três Leis do TDD" para garantir uma suíte de testes que permita a refatoração sem medo (competência destemida).

Transformation Priority Premise (TPP): Propõe que o código deve evoluir de casos específicos para genéricos através de transformações simples para evitar impasses no design.

Code Katas: Exercícios repetitivos de programação, inspirados nas artes marciais, para criar memória muscular técnica fora do horário de trabalho.

4. Profissionalismo e Ética (The Clean Coder)
Ele eleva o papel do programador ao de um profissional responsável com obrigações para com a sociedade.

O Juramento do Programador: Nove promessas éticas para garantir que o desenvolvedor não produza código prejudicial e sempre entregue seu melhor trabalho.

Dizer "Não": O profissional deve ter a coragem de recusar prazos irreais que comprometeriam a qualidade do artefato.

Regra 40/20: A carreira é responsabilidade do indivíduo. Ele sugere 40 horas de trabalho semanal e 20 horas de autodesenvolvimento (estudos, leitura, Katas).

Estimativas como Distribuições: Nunca dar uma data única; usar três números (Otimista, Nominal e Pessimista) para descrever a incerteza real de um projeto.

Modelo de Guilda: Defende um sistema de aprendizado baseado em Aprendiz, Jornaleiro e Mestre, focado em mentoria e preservação de padrões.

---

### Prompt 3:

> Como escrever funções limpas?

### 📌 Resultado:

1. Brevidade Extrema

A primeira regra das funções é que elas devem ser pequenas, e a segunda regra é que devem ser ainda menores. Embora o limite máximo sugerido seja de cerca de 20 linhas, o ideal defendido por Martin é que as funções tenham entre 2 a 4 linhas. Funções minúsculas são mais fáceis de entender, testar e identificar bugs.

2. Faça Apenas Uma Coisa

Uma função deve realizar apenas uma tarefa e fazê-la bem. Martin oferece uma métrica objetiva para isso: se você consegue extrair outra função de dentro da original de forma significativa, então a função original estava fazendo mais de uma coisa. Ao decompor grandes problemas em unidades menores, você cria um sistema que pode ser compreendido isoladamente.

3. Nível Único de Abstração

Cada linha de uma função deve estar no mesmo nível de abstração, que deve ser exatamente um nível abaixo do nome da função. Misturar conceitos de alto nível (como lógica de negócio) com detalhes de baixo nível (como manipulação de buffers ou verificações de nulo) é considerado "rude" com o leitor e aumenta a carga cognitiva.

4. Nomenclatura Expressiva

O nome de uma função deve ser um verbo que revele claramente sua intenção, dispensando a necessidade de comentários. Comentários são frequentemente vistos como falhas na expressão clara do código; se você precisa comentar, deve considerar refatorar o nome ou a estrutura da função.

5. Regras para Argumentos

Quanto menos argumentos, melhor. O número ideal é zero, seguido por um e dois. Três ou mais argumentos devem ser evitados sempre que possível, pois tornam a assinatura da função complexa e dificultam os testes unitários.

---

### Prompt 4:

> O que é profissionalismo para Uncle Bob?

### 📌 Resultado:

1. A Responsabilidade de "Não Causar Dano"

A primeira e mais importante regra de um profissional é não causar dano, nem à função nem à estrutura do código.

Código de Qualidade: É considerado extremamente não profissional enviar conscientemente código que você sabe estar com defeito para a Garantia de Qualidade (QA).

Testes Automatizados: O profissional deve ter a certeza de que seu código funciona através de testes exaustivos. Para Martin, cada linha de código escrita deve ser testada. O Test-Driven Development (TDD) é defendido como uma disciplina de "contabilidade de dupla entrada" para garantir a correção constante.

2. A Ética da Comunicação: Dizer "Não" e "Sim"
Martin eleva a comunicação assertiva a um nível de dever profissional:

A Coragem de Dizer "Não": Um profissional deve ter a coragem de recusar prazos irreais ou pedidos que comprometam a integridade do sistema. Ele argumenta que os gestores dependem da integridade técnica dos programadores para tomar decisões; mentir sobre a viabilidade de um prazo é sabotar a organização.

O "Sim" Profissional: Quando um profissional diz "sim", ele assume um compromisso real. Isso envolve três partes: dizer que fará, ter a intenção genuína de fazer e, por fim, realmente executar. Se um compromisso não puder ser cumprido, deve-se levantar uma "bandeira vermelha" o mais cedo possível.

3. Propriedade da Carreira (A Regra 40/20)

Para Uncle Bob, a carreira de um desenvolvedor é de sua inteira responsabilidade, não do empregador.

Investimento Pessoal: Ele sugere que um profissional dedique 60 horas semanais à sua profissão: 40 horas para as tarefas do empregador e 20 horas para o autodesenvolvimento (leitura de livros, prática de Katas, estudo de novas linguagens e técnicas).

Manter-se Atualizado: O profissional deve garantir que suas habilidades não se tornem obsoletas, mantendo-se sempre "comercializável".

4. Mentoria e o Modelo de Guilda

Um verdadeiro profissional tem a obrigação de ensinar aqueles que vêm depois dele. Martin defende um modelo de aprendizado baseado em estágios:

Aprendiz: Iniciantes que trabalham sob supervisão estrita.

Jornaleiro: Desenvolvedores competentes que trabalham de forma independente e começam a mentorar.

Mestre: Profissionais experientes responsáveis por preservar e transmitir os padrões éticos e técnicos da profissão.
---

# 📖 Miniguia de Estudo

## 🧠 Resumo

- Código limpo é código legível
- Programar bem é comunicar ideias claramente
- Funções pequenas reduzem complexidade
- Bons nomes eliminam necessidade de comentários
- Arquitetura limpa separa responsabilidades
- Testes dão segurança para evoluir sistemas
- Profissionalismo é tão importante quanto técnica

---

## 📘 Glossário

**Clean Code** → Código simples, legível e sustentável  
**Refatoração** → Melhorar código sem alterar comportamento  
**SOLID** → Cinco princípios de design orientado a objetos  
**DRY** → Evitar repetição de código  
**TDD** → Desenvolvimento guiado por testes  
**Clean Architecture** → Estrutura desacoplada e escalável  
**Side Effect** → Efeito colateral inesperado em funções

---

## 🔁 Prompts Reutilizáveis

- Explique [conceito] segundo Uncle Bob
- Refatore esse código usando Clean Code
- Como aplicar SOLID nesse projeto?
- Quais erros de arquitetura existem nesse código?
- Como um programador profissional resolveria isso?
- Transforme esse código em algo legível

---

# 🚀 Aplicação Prática

## Estrutura sugerida de projeto limpa

```bash
project/
│
├── src/
│   ├── domain/
│   ├── services/
│   ├── repositories/
│   ├── controllers/
│   └── main.py
│
├── tests/
├── docs/
└── README.md
````

---

## 💻 Exemplo de Código Sujo

```python
def calc(a,b,t):
    if t == 1:
        return a+b
```

---

## ✅ Refatorado com Clean Code

```python
def sum_numbers(first_number: int, second_number: int) -> int:
    return first_number + second_number
```

---

## 🧩 Exemplo de Responsabilidade Única

```python
class EmailService:

    def send(self, email: str):
        pass
```

```python
class UserService:

    def create_user(self, name: str):
        pass
```

Cada classe possui apenas uma responsabilidade.

---

# 📌 Lições de Uncle Bob

## Regra do Escoteiro

> Deixe o código mais limpo do que encontrou.

## Regra da Leitura

Se o código exige explicação, ele precisa melhorar.

## Regra Profissional

Nunca entregue algo que você sabe que está ruim.

---

# 📈 Benefícios Práticos

* Manutenção facilitada
* Menos bugs
* Equipes mais produtivas
* Código escalável
* Facilidade para novos desenvolvedores entrarem no projeto
* Menor custo técnico no futuro

---

# 📌 Conclusão

Os ensinamentos de Robert C. Martin mostram que programar vai além de fazer funcionar.

Escrever software de qualidade exige disciplina, responsabilidade e compromisso com clareza.

Código limpo não é luxo, é necessidade.

Quem aprende isso cedo constrói sistemas melhores e se torna um profissional acima da média.

```
```
