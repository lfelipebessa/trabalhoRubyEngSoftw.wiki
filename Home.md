# Estudo dirigido: como uma LLM pode ajudar no aprendizado e no desenvolvimento de aplicações Ruby?

**Aluno:** Luiz Felipe Bessa  
**Disciplina:** Engenharia de Software  
**Atividade:** Homework 01 - Ruby Calisthenics

## 1. Introdução

Este estudo dirigido foi feito a partir dos exercícios das Partes 01 a 06 do Homework 01. A Parte 07 não foi realizada porque o próprio enunciado informa que ela foi removida da atividade.

O objetivo foi praticar recursos básicos e intermediários de Ruby, como strings, expressões regulares, hashes, arrays, recursão, orientação a objetos, herança, módulos, classes abertas e metaprogramação.

Uma LLM pode ajudar nesse processo explicando uma mensagem de erro, mostrando exemplos de sintaxe, sugerindo outra solução e ajudando a criar casos de teste. Mesmo assim, as respostas precisam ser lidas e verificadas. Uma resposta gerada pode funcionar somente em alguns casos ou usar um recurso diferente do que o exercício pediu.

Neste trabalho, a LLM foi usada como ferramenta de apoio para entender alguns conceitos, comparar soluções e revisar o código. Depois disso, todas as respostas foram executadas e conferidas localmente.

## 2. Parte 01 - Strings

### 2.1 Palíndromo

```ruby
def palindrome?(string)
  normalized = string.downcase.gsub(/\W/, '')
  normalized == normalized.reverse
end
```

O método primeiro passa todas as letras para minúsculo. Depois, `gsub(/\W/, '')` remove espaços, pontuação e outros caracteres que não fazem parte de uma palavra. Por último, a string tratada é comparada com sua versão invertida.

Não foi usado laço, como o enunciado pediu. A solução usa encadeamento de métodos da classe `String`.

Exemplos:

```ruby
palindrome?('A man, a plan, a canal -- Panama') # true
palindrome?("Madam, I'm Adam!")                 # true
palindrome?('Abracadabra')                       # false
```

### 2.2 Contagem de palavras

```ruby
def count_words(string)
  string.downcase.scan(/\b\w+\b/).each_with_object(Hash.new(0)) do |word, counts|
    counts[word] += 1
  end
end
```

O método `scan` encontra as palavras da frase. Todas são convertidas para minúsculo para que, por exemplo, `Ruby` e `ruby` sejam contadas como a mesma palavra. O hash começa com valor padrão zero. A cada palavra encontrada, sua contagem aumenta em um.

O hash foi escolhido porque permite associar cada palavra à sua quantidade.

## 3. Parte 02 - Pedra, papel e tesoura

### 3.1 Vencedor de uma partida

```ruby
class WrongNumberOfPlayersError < StandardError; end
class NoSuchStrategyError < StandardError; end

def rps_game_winner(game)
  raise WrongNumberOfPlayersError unless game.length == 2

  first_player, second_player = game
  first_strategy = first_player[1].to_s.upcase
  second_strategy = second_player[1].to_s.upcase
  valid_strategies = %w[R P S]

  unless valid_strategies.include?(first_strategy) &&
         valid_strategies.include?(second_strategy)
    raise NoSuchStrategyError
  end

  second_wins = (second_strategy == 'R' && first_strategy == 'S') ||
                (second_strategy == 'P' && first_strategy == 'R') ||
                (second_strategy == 'S' && first_strategy == 'P')

  second_wins ? second_player : first_player
end
```

Primeiro é verificado se existem exatamente dois jogadores. Depois, as jogadas são convertidas para maiúsculo e comparadas com as opções válidas. Se alguma jogada for inválida, o método gera o erro pedido.

A variável `second_wins` guarda as três situações em que o segundo jogador vence. Se nenhuma delas ocorrer, o primeiro jogador vence. Isso também resolve o empate, pois o enunciado diz que o primeiro deve ganhar.

### 3.2 Vencedor de um torneio

```ruby
def rps_tournament_winner(tournament)
  return tournament if tournament[0].is_a?(String)

  finalists = tournament.map { |side| rps_tournament_winner(side) }
  rps_game_winner(finalists)
end
```

O torneio tem arrays dentro de outros arrays. Por isso foi usada recursão. Cada chamada resolve um lado da chave. Quando o método encontra um jogador, ele retorna esse jogador. Depois, os dois vencedores são enviados ao método `rps_game_winner`. O processo continua até sobrar somente o vencedor final.

## 4. Parte 03 - Anagramas

```ruby
def combine_anagrams(words)
  words.group_by { |word| word.downcase.chars.sort.join }.values
end
```

Cada palavra é convertida para minúsculo, separada em caracteres e ordenada. Assim, `cars`, `racs` e `scar` geram a mesma chave: `acrs`.

O método `group_by` cria um hash em que a chave é a palavra ordenada e o valor é o grupo de palavras originais. O uso de `values` retorna somente os grupos. A escrita original é preservada porque a conversão para minúsculo é usada apenas para gerar a chave.

## 5. Parte 04 - Orientação a objetos básica

```ruby
class Dessert
  attr_accessor :name, :calories

  def initialize(name, calories)
    @name = name
    @calories = calories
  end

  def healthy?
    calories < 200
  end

  def delicious?
    true
  end
end

class JellyBean < Dessert
  attr_accessor :flavor

  def initialize(name, calories, flavor)
    super(name, calories)
    @flavor = flavor
  end

  def delicious?
    flavor.to_s.downcase != 'black licorice'
  end
end
```

`attr_accessor` cria os métodos de leitura e escrita dos atributos. A classe `Dessert` guarda nome e calorias. O método `healthy?` verifica se o valor é menor que 200 e `delicious?` sempre retorna verdadeiro.

`JellyBean` herda de `Dessert`. O uso de `super` aproveita o construtor da classe pai para inicializar nome e calorias. Essa classe também possui sabor e sobrescreve `delicious?`. Somente o sabor `black licorice` retorna falso.

## 6. Parte 05 - Acessor com histórico

```ruby
class Class
  def attr_accessor_with_history(attr_name)
    attribute = attr_name.to_s
    value_variable = "@#{attribute}"
    history_variable = "@#{attribute}_history"

    attr_reader attribute

    define_method("#{attribute}_history") do
      instance_variable_get(history_variable) || [nil]
    end

    define_method("#{attribute}=") do |value|
      history = instance_variable_get(history_variable) || [nil]
      history << value
      instance_variable_set(history_variable, history)
      instance_variable_set(value_variable, value)
    end
  end
end
```

A classe `Class` foi aberta para receber o método `attr_accessor_with_history`. Isso permite usar o método dentro de qualquer classe.

`define_method` cria os métodos durante a execução. O leitor do histórico retorna `[nil]` quando ainda não houve atribuição. O setter adiciona o novo valor ao histórico e atualiza o atributo. Como os dados ficam em variáveis de instância, cada objeto mantém seu próprio histórico.

Exemplo:

```ruby
class Foo
  attr_accessor_with_history :bar
end

f = Foo.new
f.bar = 1
f.bar = 2
f.bar_history # [nil, 1, 2]
```

## 7. Parte 06 - Classes abertas, metaprogramação e duck typing

### 7.1 Conversão de moedas

```ruby
class Numeric
  CURRENCIES = {
    'dollar' => 1.0,
    'euro' => 1.292,
    'rupee' => 0.019,
    'yen' => 0.013
  }.freeze

  def method_missing(method_name, *arguments, &block)
    currency = method_name.to_s.sub(/s$/, '')
    return self * CURRENCIES[currency] if arguments.empty? && CURRENCIES.key?(currency)

    super
  end

  def respond_to_missing?(method_name, include_private = false)
    currency = method_name.to_s.sub(/s$/, '')
    CURRENCIES.key?(currency) || super
  end

  def in(currency_name)
    currency = currency_name.to_s.sub(/s$/, '')
    factor = CURRENCIES[currency]
    raise NoMethodError, "unknown currency: #{currency_name}" unless factor

    self / factor
  end
end
```

Cada taxa do hash informa o valor da moeda em dólar. Quando se escreve `10.euros`, o `method_missing` transforma o nome no singular e multiplica 10 pela taxa do euro. O resultado fica em dólares. O método `in` divide esse valor pela taxa da moeda de destino.

O método `respond_to_missing?` acompanha o `method_missing` para que o objeto informe corretamente quais mensagens de moeda consegue responder.

Exemplos:

```ruby
5.dollars.in(:euros)  # aproximadamente 3.87
10.euros.in(:rupees)  # 680.0
```

### 7.2 Palíndromo em String

```ruby
class String
  def palindrome?
    normalized = downcase.gsub(/\W/, '')
    normalized == normalized.reverse
  end
end
```

A classe `String` foi aberta para receber o método. A lógica é a mesma da Parte 01, mas agora a chamada pode ser feita diretamente no objeto: `'ovo'.palindrome?`.

### 7.3 Palíndromo em Enumerable

```ruby
module Enumerable
  def palindrome?
    to_a == to_a.reverse
  end
end
```

O módulo `Enumerable` é usado por coleções como `Array` e `Hash`. O método transforma a coleção em array e compara com a ordem inversa. Os valores internos não precisam ser palíndromos; somente a sequência externa é analisada.

## 8. Implementações alternativas

### 8.1 Estilo funcional e estilo imperativo

Na Parte 03 foi usado um estilo mais funcional:

```ruby
words.group_by { |word| word.downcase.chars.sort.join }.values
```

Uma versão imperativa poderia criar o hash e preencher cada grupo:

```ruby
groups = Hash.new { |hash, key| hash[key] = [] }

words.each do |word|
  key = word.downcase.chars.sort.join
  groups[key] << word
end

groups.values
```

A primeira versão é menor e usa um método pronto do Ruby. A segunda ocupa mais linhas, mas deixa cada passo mais visível e pode ser mais fácil para quem ainda está aprendendo.

### 8.2 Outras Collections

Na Parte 02, as estratégias válidas foram guardadas em um `Array`:

```ruby
valid_strategies = %w[R P S]
```

Também seria possível usar um `Set`:

```ruby
require 'set'
valid_strategies = Set.new(%w[R P S])
```

O `Set` é indicado quando o objetivo principal é verificar se um item pertence ao conjunto. Para apenas três opções, a diferença de desempenho não é importante e o array é mais simples.

Na contagem de palavras, usar um array de pares como `[['ruby', 2], ['code', 1]]` deixaria a busca mais trabalhosa. O `Hash` é melhor porque cada palavra já funciona como chave.

### 8.3 Com e sem mixins

Na Parte 06, o método foi colocado no módulo `Enumerable`. Isso faz com que diferentes coleções recebam o mesmo comportamento.

Sem alterar o módulo, poderia ser criado um método separado:

```ruby
def enumerable_palindrome?(collection)
  values = collection.to_a
  values == values.reverse
end
```

O mixin deixa a chamada mais natural, como `[1, 2, 1].palindrome?`, e reaproveita o código. A desvantagem é alterar um módulo central do Ruby, podendo gerar conflito se outra biblioteca criar um método com o mesmo nome. O método separado evita esse conflito, mas a chamada fica menos orientada a objetos.

### 8.4 Com e sem `yield`

A solução da Parte 01 usa `scan` e `each_with_object`, sem chamar `yield` diretamente. Uma alternativa seria criar um iterador próprio:

```ruby
def each_word(string)
  return enum_for(:each_word, string) unless block_given?

  string.downcase.scan(/\b\w+\b/).each do |word|
    yield word
  end
end
```

Depois, `each_word` poderia ser usado para montar o hash de contagem. A vantagem do `yield` é permitir que o mesmo iterador seja usado com diferentes blocos. A desvantagem é adicionar um método e deixar a solução maior para um problema pequeno. Neste exercício, o iterador pronto do Ruby foi suficiente.

### 8.5 `define_method` e `class_eval`

O enunciado da Parte 05 sugere `class_eval` com uma string. Nesta resposta foi usado `define_method`. As duas opções criam métodos dinamicamente.

`define_method` evita montar e executar uma string de código, sendo mais fácil de ler e menos sujeito a erro de interpolação. `class_eval` pode criar uma definição parecida com um método Ruby normal, mas exige mais cuidado porque o texto será executado como código.

### 8.6 Recursão e repetição

O torneio foi resolvido com recursão porque sua estrutura também é recursiva. Uma versão iterativa poderia primeiro colocar todos os jogadores em uma lista e executar rodadas até sobrar um vencedor.

A recursão combina bem com os arrays aninhados e gera pouco código. A versão iterativa facilita acompanhar rodada por rodada e evita muitas chamadas recursivas. Para o tamanho esperado no homework, as duas formas funcionam bem.

## 9. Como a LLM ajudou no aprendizado

Os principais usos da LLM durante o trabalho foram:

- explicar a diferença entre `Array`, `Hash`, `Set` e `Enumerable`;
- mostrar como a recursão pode percorrer a chave do torneio;
- ajudar a entender `method_missing`, `define_method` e classes abertas;
- sugerir entradas diferentes para conferir os métodos;
- comparar uma solução curta com outra mais detalhada.

O ponto positivo é receber uma explicação rápida e poder fazer perguntas em sequência. Isso reduz o tempo gasto procurando exemplos separados. Outro ponto útil é pedir que a mesma ideia seja explicada de maneira mais simples.

O ponto negativo é que a resposta pode parecer correta sem realmente cumprir todo o enunciado. Por exemplo, uma solução do jogo pode esquecer que as letras aceitam minúsculo, ou o histórico pode retornar `nil` antes da primeira atribuição. Por isso foi necessário comparar cada resposta com o PDF e executar testes locais.

Para aprender de verdade, considero melhor usar a LLM nesta ordem:

1. tentar entender e resolver o exercício;
2. pedir ajuda somente na parte que causou dúvida;
3. ler cada linha da sugestão recebida;
4. testar exemplos normais, erros e casos de limite;
5. reescrever ou ajustar a solução com o próprio entendimento.

## 10. Tempo e esforço

Os tempos abaixo são aproximados:

| Etapa | Tempo | Nível de esforço |
|---|---:|---|
| Leitura e entendimento do enunciado | 45 minutos | Médio |
| Desenvolvimento das Partes 01 a 03 | 1 hora e 30 minutos | Médio |
| Desenvolvimento das Partes 04 a 06 | 2 horas | Alto |
| Pesquisa e comparação de alternativas | 1 hora | Médio |
| Testes e correções | 1 hora | Médio |
| Escrita e revisão do relatório | 1 hora e 30 minutos | Médio |
| **Total aproximado** | **7 horas e 45 minutos** | **Médio/alto** |

As Partes 01 e 03 foram mais rápidas porque usam métodos prontos de strings e coleções. A Parte 02 exigiu atenção na recursão. As Partes 05 e 06 levaram mais tempo, pois metaprogramação, `method_missing` e classes abertas eram os assuntos menos diretos.

A LLM reduziu o tempo de pesquisa e ajudou a encontrar casos que precisavam ser testados. A parte que continuou exigindo mais esforço foi analisar se a sugestão realmente seguia as regras do exercício.

## 11. Feedback final

A experiência foi positiva porque o homework reuniu vários recursos importantes de Ruby em exercícios pequenos. No começo, algumas soluções parecem complicadas, principalmente as que alteram classes e criam métodos durante a execução. Depois de testar exemplos menores, o funcionamento ficou mais claro.

A LLM foi mais útil como apoio e revisão do que como uma fonte de resposta pronta. Ela acelera a consulta e apresenta alternativas, mas não substitui a leitura do enunciado, a execução do código e a análise dos resultados. Também percebi que soluções menores nem sempre são mais fáceis de entender. Em alguns casos, escrever mais passos ajuda no aprendizado e na manutenção do programa.

## 12. Arquivos da resolução

As respostas completas estão nos seguintes arquivos do repositório:

- `lib/part01.rb`
- `lib/part02.rb`
- `lib/part03.rb`
- `lib/part04.rb`
- `lib/part05.rb`
- `lib/part06.rb`

Os testes automatizados foram usados somente para verificação local e não fazem parte da entrega.
