# ⚡ Padrão de Resiliência "Circuit Breaker" — Laboratório Interativo

Simulador visual e interativo criado para demonstrar, na prática, como o Padrão de Resiliência **Circuit Breaker** protege sistemas distribuídos contra falhas em cascata.

🔗 **[Acessar o Laboratório Interativo (Demo ao vivo)](https://oseas-prates.github.io/circuit-breaker-interativo/)**

---

## 🎯 Sobre o Projeto

Quando uma dependência externa (como uma API ou microsserviço) começa a falhar ou responder com lentidão, continuar enviando requisições consome threads, aumenta a latência e pode derrubar a aplicação inteira.

Este laboratório mostra de forma visual como o **Circuit Breaker** funciona por dentro, permitindo simular falhas consecutivas, bloqueios, tempo de espera e testes de recuperação.

---

## 🔄 Os Três Estados Simulados

* 🟢 **Closed (Fechado):** Operação normal. As requisições passam para o serviço enquanto o sistema acompanha as falhas (neste modelo, até o limite de **3 falhas consecutivas**).
* 🔴 **Open (Aberto):** Após atingir o limite de falhas, o circuito abre e passa a bloquear novas chamadas imediatamente (*fail-fast*), poupando recursos e permitindo acionar um **Fallback** configurado.
* 🟡 **Half-Open (Semiaberto):** Depois do tempo de espera, o circuito libera algumas chamadas de teste (**2 chamadas aprovadas** neste laboratório) para verificar se o serviço voltou a responder antes de fechar o circuito novamente.

---

## 🛠️ Contexto Técnico e Produção

Este simulador usa um modelo didático simplificado baseado na contagem de falhas consecutivas.

Em ambientes reais de produção (como aplicações **Java com Spring Boot** usando a biblioteca **Resilience4j**), o comportamento costuma envolver:
* Avaliação da **taxa de falhas** ou **chamadas lentas** dentro de janelas configuráveis (por quantidade de chamadas ou por tempo).
* Definição de um número mínimo de requisições antes de calcular a abertura do circuito.
* Implementação explícita de **Fallback** (por exemplo, buscar o último dado válido em cache no **Redis** enquanto a API externa está fora do ar).

---

## 🚀 Como Rodar Localmente

O projeto foi feito apenas com **HTML, CSS e JavaScript puro**, sem dependências externas nem necessidade de build:

1. Clone o repositório:
   ```bash
   git clone https://github.com
   ```
2. Abra o arquivo `index.html` diretamente no navegador.

---

## 👨‍💻 Autor

Desenvolvido por **Oseas Prates Pereira** — Senior Software Engineer.

[Conecte-se comigo no LinkedIn](https://www.linkedin.com/in/oseias-prates)
