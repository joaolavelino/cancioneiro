# Next.js setup

`npx create-next-app@latest cancioneiro --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm`

1. npx create-next-app@latest
   O que faz: Baixa a versão mais recente e estável do gerador de projetos do Next.js e a executa imediatamente sem instalar permanentemente no seu Mac.

2. cancioneiro
   O que faz: É o nome da pasta que será criada e o nome do seu projeto no package.json.

3. --typescript
   O que faz: Configura o projeto com TypeScript por padrão (arquivos .ts e .tsx).

4. --tailwind
   O que faz: Já instala e configura o Tailwind CSS.

5. --eslint
   O que faz: Configura o ESLint, que é uma ferramenta que "analisa" seu código enquanto você digita.

6. --app
   O que faz: Ativa o App Router.

7. --src-dir
   O que faz: Cria uma pasta src/ e coloca todo o código do seu app dentro dela.

8. --import-alias "@/\*"
   O que faz: Cria um "atalho" para os seus arquivos.

9. --use-npm
   O que faz: Força o uso do NPM como gerenciador de pacotes, ignorando o Yarn ou Bun (mesmo que você os tenha instalados).

# Vitest setup

`npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom`

1. vitest (O Motor)
   O que é: O executor de testes. Ele substitui o antigo Jest.

Por que usamos: Ele é extremamente rápido porque usa o Vite (que o Next.js também usa por baixo dos panos) para processar os arquivos. Ele entende TypeScript nativamente, então você não precisa de configurações complexas de Babel para rodar um teste simples.

2. @vitejs/plugin-react (A Ponte)
   O que é: Um plugin que ensina o Vitest a entender a sintaxe do React (JSX/TSX).

Por que usamos: Sem ele, quando o Vitest encontrasse um <div> ou um componente React no seu teste, ele daria erro de sintaxe. Esse plugin faz a tradução em tempo real.

3. jsdom (O Navegador de Mentira)
   O que é: Um simulador de ambiente de navegador escrito puramente em JavaScript.

Por que usamos: Os testes rodam no seu terminal (Node.js), e o terminal não sabe o que é um document.querySelector ou um window.addEventListener. O jsdom cria um "DOM fantasma" na memória para que o React ache que está rodando em um browser real (Chrome/Safari).

4. @testing-library/react (O Usuário)
   O que é: Uma biblioteca de utilitários para testar componentes React focada no comportamento.

Por que usamos: Em vez de testar o "código" (ex: "o estado X mudou?"), ela te incentiva a testar como o usuário interage (ex: "clique no botão 'Mudar Tom' e veja se o texto 'C' mudou para 'D'"). É o padrão ouro de mercado hoje.

5. @testing-library/dom (A Base)
   O que é: O núcleo de utilitários para encontrar elementos na tela (pelo texto, pelo papel acessível, pelo título).

Por que usamos: O @testing-library/react depende dele. Ele fornece as funções de busca como getByText ou findByRole.

# Prisma setup

```bash
npm install prisma --save-dev
npm install @prisma/client
npx prisma init
```

1. npm install prisma --save-dev
   O que é: Instala o Prisma CLI (a ferramenta de linha de comando).

Por que --save-dev? Porque você só precisa do Prisma enquanto está desenvolvendo. Ele serve para você criar migrações, visualizar o banco e gerar código. No servidor onde o app vai morar (produção), você não precisa da ferramenta de "construção", apenas do resultado dela.

O que ele te dá: O comando npx prisma, que é o seu canivete suíço para gerenciar o banco.

2. npm install @prisma/client
   O que é: Instala a biblioteca de runtime do Prisma.

Por que não é devDependency? Porque esse pacote vai para produção. É ele que você vai importar dentro do seu código Next.js (import { PrismaClient } from '@prisma/client') para salvar as músicas da sua mãe ou buscar as missas de domingo.

O "Pulo do Gato": Toda vez que você mudar o seu banco de dados, o Prisma "regenera" esse pacote para que ele tenha os nomes das suas tabelas e colunas no TypeScript automaticamente.

3. npx prisma init
   O que ele faz: É o comando de "boas-vindas" que prepara o seu projeto para usar o banco. Ele faz três coisas físicas:

Cria uma pasta chamada /prisma.

Cria o arquivo fundamental schema.prisma dentro dessa pasta (é aqui que você vai desenhar as tabelas de Song, Event, etc).

Cria (ou atualiza) o arquivo .env na raiz do seu projeto para você colocar a senha e o endereço do seu banco de dados.
