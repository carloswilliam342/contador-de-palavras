# Contador de palavras em páginas web

Exercício de Sistemas Operacionais em Python que recebe URLs no terminal e calcula frequências de palavras a partir do texto das páginas. As URLs são processadas em paralelo com `ThreadPoolExecutor` e os resultados são exibidos no terminal.

## Executar

```bash
python word-counter.py
```

Digite uma URL por vez. Após inserir as páginas desejadas, digite `sair` para iniciar o processamento da lista. Use endereços públicos aos quais você tenha acesso.

## Organização

- [word-counter.py](word-counter.py) recebe as URLs, busca as páginas e coordena o processamento concorrente.
- [back.py](back.py) contém funções para remover marcação HTML, dividir o texto em palavras e organizar as frequências.
