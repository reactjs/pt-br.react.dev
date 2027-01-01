---
title: "Guia de atualização para o React 19"
author: Ricky Hanlon
date: 2024/04/25
description: Algumas melhorias do React 19 exigem mudanças que quebram a compatibilidade com versões anteriores. Neste guia, mostramos como atualizar seus aplicativos e bibliotecas para o React 19.
---

25 de abril de 2024 por [Ricky Hanlon](https://twitter.com/rickhanlonii)

---


<Intro>

Algumas melhorias do React 19 exigem mudanças que quebram a compatibilidade com versões anteriores. Trabalhamos para facilitar a atualização e esperamos que essas mudanças não afetem a maioria dos aplicativos.

</Intro>

<Note>

#### O React 18.3 também está disponível {/*react-18-3*/}

Para facilitar a atualização para o React 19, lançamos a versão `react@18.3`. Ela é idêntica à 18.2, mas inclui avisos sobre APIs descontinuadas e outras mudanças necessárias para usar o React 19.

Recomendamos atualizar primeiro para o React 18.3. Assim, você pode identificar possíveis problemas antes de migrar para o React 19.

Consulte as [notas de lançamento](https://github.com/react/react/blob/main/CHANGELOG.md#1830-april-25-2024) para ver a lista de mudanças na versão 18.3.

</Note>

Neste guia, vamos mostrar como atualizar para o React 19.

- [Instalação](#installing)
- [Codemods](#codemods)
- [Alterações que quebram a compatibilidade](#breaking-changes)
- [Novas descontinuações](#new-deprecations)
- [Mudanças notáveis](#notable-changes)
- [Mudanças no TypeScript](#typescript-changes)
- [Histórico de mudanças](#changelog)

Para nos ajudar a testar o React 19, siga os passos deste guia e [relate os problemas](https://github.com/react/react/issues/new?assignees=&labels=React+19&projects=&template=19.md&title=%5BReact+19%5D) que encontrar. Confira também os novos recursos no [post de lançamento do React 19](/blog/2024/12/05/react-19).

---
## Instalação {/*installing*/}

<Note>

#### A nova transformação de JSX agora é obrigatória {/*new-jsx-transform-is-now-required*/}

Em 2020, introduzimos uma [nova transformação de JSX](https://legacy.reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html) para reduzir o tamanho dos pacotes e permitir o uso de JSX sem importar o React. Algumas melhorias do React 19, como o uso de `ref` como prop e o processamento mais rápido de JSX, exigem essa transformação.

Se a nova transformação estiver desativada, você verá o seguinte aviso.

<ConsoleBlockMulti>

<ConsoleLogLine level="error">

Your app (or one of its dependencies) is using an outdated JSX transform. Update to the modern JSX transform for faster performance: https://react.dev/link/new-jsx-transform

</ConsoleLogLine>

</ConsoleBlockMulti>


Como a maioria dos ambientes já usa a nova transformação, esperamos que a mudança afete poucos aplicativos. Se precisar fazer a atualização manualmente, siga as instruções do [post de anúncio](https://legacy.reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html).

</Note>


Use o comando a seguir para instalar as versões mais recentes do React e do React DOM.

```bash
npm install --save-exact react@^19.0.0 react-dom@^19.0.0
```

Se você usa o Yarn, execute o comando a seguir.

```bash
yarn add --exact react@^19.0.0 react-dom@^19.0.0
```

Se você estiver usando TypeScript, também precisará atualizar os tipos.
```bash
npm install --save-exact @types/react@^19.0.0 @types/react-dom@^19.0.0
```

Se você usa o Yarn, execute o comando a seguir.
```bash
yarn add --exact @types/react@^19.0.0 @types/react-dom@^19.0.0
```

Também disponibilizamos um codemod para as substituições mais comuns. Confira a seção [Mudanças no TypeScript](#typescript-changes).

## Codemods {/*codemods*/}

Em parceria com a equipe do [codemod.com](https://codemod.com), publicamos codemods que atualizam seu código automaticamente para usar muitas das novas APIs e dos novos padrões do React 19.

Todos os codemods estão no repositório [`react-codemod`](https://github.com/reactjs/react-codemod), e a equipe da Codemod agora nos ajuda a mantê-los. Recomendamos executar as migrações com o comando `codemod`. Ele é mais rápido que o `react-codemod`, dá conta de migrações mais complexas e oferece melhor suporte ao TypeScript.


<Note>

#### Como executar todos os codemods do React 19 {/*run-all-react-19-codemods*/}

Para executar os codemods deste guia de uma só vez, use a receita de migração do React 19 com o comando `codemod`.

```bash
npx codemod@latest react/19/migration-recipe
```

Esse comando executa os seguintes codemods do `react-codemod`.
- [`replace-reactdom-render`](https://github.com/reactjs/react-codemod?tab=readme-ov-file#replace-reactdom-render)
- [`replace-string-ref`](https://github.com/reactjs/react-codemod?tab=readme-ov-file#replace-string-ref)
- [`replace-act-import`](https://github.com/reactjs/react-codemod?tab=readme-ov-file#replace-act-import)
- [`replace-use-form-state`](https://github.com/reactjs/react-codemod?tab=readme-ov-file#replace-use-form-state)
- [`prop-types-typescript`](https://github.com/reactjs/react-codemod#react-proptypes-to-prop-types)

As alterações de tipos exigem uma etapa separada. Consulte [Mudanças no TypeScript](#typescript-changes).

</Note>

Ao longo do guia, sempre que houver um codemod para uma mudança, você encontrará o comando correspondente.

Para uma lista de todos os codemods disponíveis, veja o repositório [`react-codemod`](https://github.com/reactjs/react-codemod).

## Alterações que quebram a compatibilidade {/*breaking-changes*/}

### Erros durante a renderização não são mais relançados {/*errors-in-render-are-not-re-thrown*/}

Nas versões anteriores, o React capturava e relançava os erros que ocorriam durante a renderização. Em desenvolvimento, também registrava esses erros com `console.error`, o que gerava mensagens duplicadas.

No React 19, [mudamos o tratamento de erros](/blog/2024/04/25/react-19#error-handling) para evitar mensagens duplicadas. O React deixou de relançar os erros e passou a tratá-los da seguinte forma.

- O React envia os **erros que nenhum Error Boundary capturou** para `window.reportError`.
- O React registra os **erros capturados por um Error Boundary** em `console.error`.

Essa mudança não deve afetar a maioria dos aplicativos. Se o monitoramento de erros em produção depender do relançamento de erros, talvez seja preciso ajustar o código. Adicionamos duas opções a `createRoot` e `hydrateRoot` para personalizar o tratamento de erros.

```js [[1, 2, "onUncaughtError"], [2, 5, "onCaughtError"]]
const root = createRoot(container, {
  onUncaughtError: (error, errorInfo) => {
    // ... registrar relatório de erro
  },
  onCaughtError: (error, errorInfo) => {
    // ... registrar relatório de erro
  }
});
```

Para mais informações, veja a documentação de [`createRoot`](https://react.dev/reference/react-dom/client/createRoot) e [`hydrateRoot`](https://react.dev/reference/react-dom/client/hydrateRoot).


### Remoção de APIs descontinuadas do React {/*removed-deprecated-react-apis*/}

#### Remoção de `propTypes` e `defaultProps` em componentes de função {/*removed-proptypes-and-defaultprops*/}
O React descontinuou `PropTypes` em [abril de 2017 (v15.5.0)](https://legacy.reactjs.org/blog/2017/04/07/react-v15.5.0.html#new-deprecation-warnings).

No React 19, removemos do pacote React as verificações de `propTypes`. O React ignora essas declarações sem emitir avisos. Se você usa `propTypes`, recomendamos migrar para o TypeScript ou outra solução de verificação de tipos.

Também removemos `defaultProps` dos componentes de função. Use os parâmetros com valores padrão do ES6. Como o ES6 não oferece uma alternativa equivalente para componentes de classe, eles continuarão a aceitar `defaultProps`.

```js
// Antes
import PropTypes from 'prop-types';

function Heading({text}) {
  return <h1>{text}</h1>;
}
Heading.propTypes = {
  text: PropTypes.string,
};
Heading.defaultProps = {
  text: 'Hello, world!',
};
```
```ts
// Depois
interface Props {
  text?: string;
}
function Heading({text = 'Hello, world!'}: Props) {
  return <h1>{text}</h1>;
}
```

<Note>

Para migrar de `propTypes` para o TypeScript, execute este codemod.

```bash
npx codemod@latest react/prop-types-typescript
```

</Note>

#### Remoção da API de contexto legada com `contextTypes` e `getChildContext` {/*removed-removing-legacy-context*/}

O React descontinuou a API de contexto legada em [outubro de 2018 (v16.6.0)](https://legacy.reactjs.org/blog/2018/10/23/react-v-16-6.html).

Apenas componentes de classe podiam usar a API de contexto legada, por meio de `contextTypes` e `getChildContext`. Como esse mecanismo podia causar bugs difíceis de perceber, nós o substituímos por `contextType`. No React 19, removemos a API legada para tornar o React um pouco menor e mais rápido.

Se os seus componentes de classe ainda usam a API de contexto legada, migre para `contextType`.

```js {5-11,19-21}
// Antes
import PropTypes from 'prop-types';

class Parent extends React.Component {
  static childContextTypes = {
    foo: PropTypes.string.isRequired,
  };

  getChildContext() {
    return { foo: 'bar' };
  }

  render() {
    return <Child />;
  }
}

class Child extends React.Component {
  static contextTypes = {
    foo: PropTypes.string.isRequired,
  };

  render() {
    return <div>{this.context.foo}</div>;
  }
}
```

```js {2,7,9,15}
// Depois
const FooContext = React.createContext();

class Parent extends React.Component {
  render() {
    return (
      <FooContext value='bar'>
        <Child />
      </FooContext>
    );
  }
}

class Child extends React.Component {
  static contextType = FooContext;

  render() {
    return <div>{this.context}</div>;
  }
}
```

#### Remoção de refs de string {/*removed-string-refs*/}
Refs de string foram descontinuadas em [março de 2018 (v16.3.0)](https://legacy.reactjs.org/blog/2018/03/27/update-on-async-rendering.html).

Os componentes de classe aceitavam refs de string. Por causa de [várias desvantagens](https://github.com/react/react/issues/1373) dessa abordagem, passamos a recomendar callbacks de ref. No React 19, removemos as refs de string para simplificar o React.

Se os seus componentes de classe ainda usam refs de string, migre para callbacks de ref.

```js {4,8}
// Antes
class MyComponent extends React.Component {
  componentDidMount() {
    this.refs.input.focus();
  }

  render() {
    return <input ref='input' />;
  }
}
```

```js {4,8}
// Depois
class MyComponent extends React.Component {
  componentDidMount() {
    this.input.focus();
  }

  render() {
    return <input ref={input => this.input = input} />;
  }
}
```

<Note>

Para converter refs de string em callbacks de ref, execute este codemod.

```bash
npx codemod@latest react/19/replace-string-ref
```

</Note>

#### Remoção de fábricas que usam o padrão de módulo {/*removed-module-pattern-factories*/}
O React descontinuou as fábricas que usam o padrão de módulo em [agosto de 2019 (v16.9.0)](https://legacy.reactjs.org/blog/2019/08/08/react-v16.9.0.html#deprecating-module-pattern-factories).

Pouca gente usava esse padrão e mantê-lo tornava o React um pouco maior e mais lento. No React 19, removemos o suporte a essas fábricas. Substitua-as por funções comuns.

```js
// Antes
function FactoryComponent() {
  return { render() { return <div />; } }
}
```

```js
// Depois
function FactoryComponent() {
  return <div />;
}
```

#### Remoção de `React.createFactory` {/*removed-createfactory*/}
`createFactory` foi descontinuado em [fevereiro de 2020 (v16.13.0)](https://legacy.reactjs.org/blog/2020/02/26/react-v16.13.0.html#deprecating-createfactory).

Antes da adoção generalizada do JSX, era comum usar `createFactory`. Hoje essa prática é rara. No React 19, removemos `createFactory`. Use JSX para criar os elementos.

```js
// Antes
import { createFactory } from 'react';

const button = createFactory('button');
```

```js
// Depois
const button = <button />;
```

#### Remoção de `react-test-renderer/shallow` {/*removed-react-test-renderer-shallow*/}

No React 18, atualizamos `react-test-renderer/shallow` para reexportar [react-shallow-renderer](https://github.com/enzymejs/react-shallow-renderer). No React 19, removemos `react-test-renderer/shallow`. Instale o pacote diretamente.

```bash
npm install react-shallow-renderer --save-dev
```
```diff
- import ShallowRenderer from 'react-test-renderer/shallow';
+ import ShallowRenderer from 'react-shallow-renderer';
```

<Note>

##### Reconsidere o uso da renderização superficial {/*please-reconsider-shallow-rendering*/}

A renderização superficial depende de detalhes internos do React e pode impedir futuras atualizações. Recomendamos migrar seus testes para [@testing-library/react](https://testing-library.com/docs/react-testing-library/intro/) ou [@testing-library/react-native](https://testing-library.com/docs/react-native-testing-library/intro).

</Note>

### Remoção de APIs descontinuadas do React DOM {/*removed-deprecated-react-dom-apis*/}

#### Remoção de `react-dom/test-utils` {/*removed-react-dom-test-utils*/}

Movemos `act` de `react-dom/test-utils` para o pacote `react`.

<ConsoleBlockMulti>

<ConsoleLogLine level="error">

`ReactDOMTestUtils.act` is deprecated in favor of `React.act`. Import `act` from `react` instead of `react-dom/test-utils`. See https://react.dev/warnings/react-dom-test-utils for more info.

</ConsoleLogLine>

</ConsoleBlockMulti>

Para resolver o problema, importe `act` de `react`.

```diff
- import {act} from 'react-dom/test-utils'
+ import {act} from 'react';
```

Removemos todas as outras funções de `test-utils`. Elas eram pouco usadas e incentivavam testes que dependiam de detalhes de implementação dos componentes e do próprio React. No React 19, chamar qualquer uma dessas funções gera um erro. Em uma versão futura, deixaremos de exportá-las.

Confira as alternativas na [página sobre esse aviso](https://react.dev/warnings/react-dom-test-utils).

<Note>

Para migrar de `ReactDOMTestUtils.act` para `React.act`, execute este codemod.

```bash
npx codemod@latest react/19/replace-act-import
```

</Note>

#### Remoção de `ReactDOM.render` {/*removed-reactdom-render*/}

O React descontinuou `ReactDOM.render` em [março de 2022 (v18.0.0)](https://react.dev/blog/2022/03/08/react-18-upgrade-guide) e removeu essa função no React 19. Migre para [`createRoot`](https://react.dev/reference/react-dom/client/createRoot).

```js
// Antes
import {render} from 'react-dom';
render(<App />, document.getElementById('root'));

// Depois
import {createRoot} from 'react-dom/client';
const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

<Note>

Para migrar de `ReactDOM.render` para `ReactDOMClient.createRoot`, execute este codemod.

```bash
npx codemod@latest react/19/replace-reactdom-render
```

</Note>

#### Remoção de `ReactDOM.hydrate` {/*removed-reactdom-hydrate*/}

O React descontinuou `ReactDOM.hydrate` em [março de 2022 (v18.0.0)](https://react.dev/blog/2022/03/08/react-18-upgrade-guide) e removeu essa função no React 19. Migre para [`hydrateRoot`](https://react.dev/reference/react-dom/client/hydrateRoot).

```js
// Antes
import {hydrate} from 'react-dom';
hydrate(<App />, document.getElementById('root'));

// Depois
import {hydrateRoot} from 'react-dom/client';
hydrateRoot(document.getElementById('root'), <App />);
```

<Note>

Para migrar de `ReactDOM.hydrate` para `ReactDOMClient.hydrateRoot`, execute este codemod.

```bash
npx codemod@latest react/19/replace-reactdom-render
```

</Note>

#### Remoção de `unmountComponentAtNode` {/*removed-unmountcomponentatnode*/}

O React descontinuou `ReactDOM.unmountComponentAtNode` em [março de 2022 (v18.0.0)](https://react.dev/blog/2022/03/08/react-18-upgrade-guide). No React 19, use `root.unmount()`.


```js
// Antes
unmountComponentAtNode(document.getElementById('root'));

// Depois
root.unmount();
```

Para mais detalhes, veja a documentação de `root.unmount()` em [`createRoot`](https://react.dev/reference/react-dom/client/createRoot#root-unmount) e [`hydrateRoot`](https://react.dev/reference/react-dom/client/hydrateRoot#root-unmount).

<Note>

Para migrar de `unmountComponentAtNode` para `root.unmount`, execute este codemod.

```bash
npx codemod@latest react/19/replace-reactdom-render
```

</Note>

#### Remoção de `ReactDOM.findDOMNode` {/*removed-reactdom-finddomnode*/}

`ReactDOM.findDOMNode` foi [descontinuado em outubro de 2018 (v16.6.0)](https://legacy.reactjs.org/blog/2018/10/23/react-v-16-6.html#deprecations-in-strictmode).

Removemos `findDOMNode` porque era uma alternativa lenta e frágil. Bastava refatorar um componente para que ela deixasse de funcionar. Além disso, ela retornava apenas o primeiro filho e [rompia as abstrações dos componentes](https://legacy.reactjs.org/docs/strict-mode.html#warning-about-deprecated-finddomnode-usage). Substitua `ReactDOM.findDOMNode` por [refs do DOM](/learn/manipulating-the-dom-with-refs).

```js
// Antes
import {findDOMNode} from 'react-dom';

function AutoselectingInput() {
  useEffect(() => {
    const input = findDOMNode(this);
    input.select()
  }, []);

  return <input defaultValue="Hello" />;
}
```

```js
// Depois
function AutoselectingInput() {
  const ref = useRef(null);
  useEffect(() => {
    ref.current.select();
  }, []);

  return <input ref={ref} defaultValue="Hello" />
}
```

## Novas descontinuações {/*new-deprecations*/}

### Descontinuado: `element.ref` {/*deprecated-element-ref*/}

O React 19 aceita [`ref` como prop](/blog/2024/04/25/react-19#ref-as-a-prop). Por isso, descontinuamos `element.ref`. Use `element.props.ref`.

Ao acessar `element.ref`, você verá o seguinte aviso.

<ConsoleBlockMulti>

<ConsoleLogLine level="error">

Accessing element.ref is no longer supported. ref is now a regular prop. It will be removed from the JSX Element type in a future release.

</ConsoleLogLine>

</ConsoleBlockMulti>

### Descontinuado: `react-test-renderer` {/*deprecated-react-test-renderer*/}

Estamos descontinuando o `react-test-renderer` por três motivos. Ele usa um ambiente de renderização diferente daquele em que as pessoas usam seu aplicativo, incentiva testes de detalhes de implementação e depende da inspeção de estruturas internas do React.

Quando criamos o `react-test-renderer`, ainda não havia alternativas mais adequadas, como a [React Testing Library](https://testing-library.com). Hoje recomendamos usar uma biblioteca de testes moderna.

No React 19, o `react-test-renderer` passou a exibir um aviso de descontinuação e a usar a renderização concorrente. Para contar com ferramentas modernas e com bom suporte, recomendamos migrar seus testes para [@testing-library/react](https://testing-library.com/docs/react-testing-library/intro/) ou [@testing-library/react-native](https://testing-library.com/docs/react-native-testing-library/intro).

## Mudanças notáveis {/*notable-changes*/}

### Mudanças no Strict Mode {/*strict-mode-improvements*/}

O React 19 inclui várias correções e melhorias para o Strict Mode.

Quando o Strict Mode renderiza um componente duas vezes em desenvolvimento, `useMemo` e `useCallback` reutilizam na segunda renderização os resultados armazenados na primeira. Essa mudança não deve afetar os componentes que já são compatíveis com o Strict Mode.

Como os demais recursos do Strict Mode, essas verificações ajudam a identificar bugs durante o desenvolvimento, antes que cheguem à produção. Por exemplo, o Strict Mode chama os callbacks de ref duas vezes na montagem inicial. Isso simula o que acontece quando o React substitui um componente já montado por um fallback do Suspense.

### Melhorias no Suspense {/*improvements-to-suspense*/}

No React 19, quando um componente suspende, o React exibe imediatamente o fallback do limite de Suspense mais próximo, sem esperar pela renderização de toda a árvore de componentes irmãos. Em seguida, agenda uma nova renderização dos irmãos para antecipar as requisições de carregamento sob demanda no restante da árvore.

<Diagram name="prerender" height={162} width={1270} alt="Um componente suspende. O React renderiza o componente irmão antes de exibir a tela de carregamento.">

Antes, quando um componente suspendia, o React renderizava os componentes irmãos e só então exibia o fallback.

</Diagram>

<Diagram name="prewarm" height={162} width={1270} alt="Um componente suspende. O React exibe a tela de carregamento antes de renderizar o componente irmão.">

No React 19, quando um componente suspende, o React exibe o fallback e depois renderiza os componentes irmãos.

</Diagram>

Assim, o fallback do Suspense aparece mais rápido e o React ainda pode antecipar as requisições na árvore suspensa.

### Remoção dos builds UMD {/*umd-builds-removed*/}

O formato UMD era uma maneira prática e bastante usada de carregar o React sem uma etapa de build. Hoje há alternativas modernas para carregar módulos como scripts em documentos HTML. Para simplificar os testes e o lançamento de novas versões, deixamos de gerar builds UMD a partir do React 19.

Para carregar o React 19 com uma tag `<script>`, recomendamos uma CDN baseada em módulos ES (ESM), como o [esm.sh](https://esm.sh/).

```html
<script type="module">
  import React from "https://esm.sh/react@19/?dev"
  import ReactDOMClient from "https://esm.sh/react-dom@19/client?dev"
  ...
</script>
```

### Bibliotecas que dependem de detalhes internos do React podem impedir atualizações {/*libraries-depending-on-react-internals-may-block-upgrades*/}

Esta versão altera detalhes internos do React. Isso pode afetar bibliotecas que, apesar dos nossos avisos, usam recursos como `SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED`. Essas mudanças são necessárias para implementar as melhorias do React 19 e preservam a compatibilidade com as bibliotecas que seguem nossas diretrizes.

De acordo com nossa [política de versionamento](https://react.dev/community/versioning-policy#what-counts-as-a-breaking-change), essas mudanças ficam fora da lista de quebras de compatibilidade. Por isso, não fornecemos instruções de migração para elas. Recomendamos remover qualquer código que dependa de detalhes internos do React.

Para deixar esse risco claro, substituímos o sufixo `SECRET_INTERNALS` pelo seguinte aviso.

`_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE`

No futuro, restringiremos ainda mais o acesso a detalhes internos do React para desestimular seu uso e evitar que essas dependências impeçam as pessoas de atualizar o React.

## Mudanças no TypeScript {/*typescript-changes*/}

### Remoção de tipos descontinuados do TypeScript {/*removed-deprecated-typescript-types*/}

Revisamos os tipos do TypeScript para refletir a remoção de APIs no React 19. Movemos alguns tipos para pacotes mais apropriados. Outros deixaram de ser necessários para descrever o comportamento do React.

<Note>
Publicamos o [`types-react-codemod`](https://github.com/eps1lon/types-react-codemod/) para automatizar a migração da maioria das mudanças de tipos que quebram a compatibilidade.

```bash
npx types-react-codemod@latest preset-19 ./path-to-app
```

Se o seu código acessa `element.props` com frequência sem verificar os tipos, você também pode executar o comando a seguir.

```bash
npx types-react-codemod@latest react-element-default-any-props ./path-to-your-react-ts-files
```

</Note>

Confira a lista de substituições disponíveis no [`types-react-codemod`](https://github.com/eps1lon/types-react-codemod/). Caso sinta falta de alguma, consulte a [lista de codemods pendentes para o React 19](https://github.com/eps1lon/types-react-codemod/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+label%3A%22React+19%22+label%3Aenhancement).


### Retorno de funções de limpeza em callbacks de ref {/*ref-cleanup-required*/}

_A predefinição `react-19` inclui essa mudança no codemod [`no-implicit-ref-callback-return`](https://github.com/eps1lon/types-react-codemod/#no-implicit-ref-callback-return)._

Agora os callbacks de ref podem retornar uma função de limpeza. O TypeScript rejeita qualquer outro valor de retorno. Na maioria dos casos, basta evitar o retorno implícito.

```diff [[1, 1, "("], [1, 1, ")"], [2, 2, "{", 15], [2, 2, "}", 1]]
- <div ref={current => (instance = current)} />
+ <div ref={current => {instance = current}} />
```

O código original retornava uma instância de `HTMLDivElement`. O TypeScript não tinha como saber se a intenção era retornar uma função de limpeza.

### `useRef` requer um argumento {/*useref-requires-argument*/}

_A predefinição `react-19` inclui essa mudança no codemod [`refobject-defaults`](https://github.com/eps1lon/types-react-codemod/#refobject-defaults)._

A tipagem de `useRef` era uma fonte frequente de reclamações de quem usava o React com TypeScript. Alteramos os tipos para que `useRef` passe a exigir um argumento. Isso simplifica bastante a assinatura da função e a aproxima da de `createContext`.

```ts
// @ts-expect-error: Expected 1 argument but saw none
useRef();
// Passa
useRef(undefined);
// @ts-expect-error: Expected 1 argument but saw none
createContext();
// Passa
createContext(undefined);
```

Outra consequência é que agora todas as refs são mutáveis. Inicializar uma ref com `null` não impede mais que você altere seu valor.

```ts
const ref = useRef<number>(null);

// Cannot assign to 'current' because it is a read-only property
ref.current = 1;
```

Descontinuamos `MutableRefObject`. Agora `useRef` sempre retorna um único tipo, `RefObject`.

```ts
interface RefObject<T> {
  current: T
}

declare function useRef<T>: RefObject<T>
```

A sobrecarga de `useRef<T>(null)` continua retornando `RefObject<T | null>` automaticamente. Para facilitar a migração agora que o argumento é obrigatório, adicionamos uma sobrecarga para `useRef(undefined)` que retorna `RefObject<T | undefined>`.

Confira as discussões anteriores em [[RFC] Tornar todas as refs mutáveis](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/64772).

### Mudanças no tipo `ReactElement` do TypeScript {/*changes-to-the-reactelement-typescript-type*/}

_Esta mudança está incluída no codemod [`react-element-default-any-props`](https://github.com/eps1lon/types-react-codemod#react-element-default-any-props)._

Se você tipar um elemento React como `ReactElement`, o tipo padrão de `props` passa de `any` para `unknown`. Essa mudança não afeta quem passa um argumento de tipo para `ReactElement`.

```ts
type Example2 = ReactElement<{ id: string }>["props"];
//   ^? { id: string }
```

Se você dependia do tipo padrão, agora precisará lidar com `unknown`.

```ts
type Example = ReactElement["props"];
//   ^? Antes, era 'any', agora 'unknown'
```

Em geral, você só precisará fazer esse ajuste se tiver muito código legado que acesse as props dos elementos sem verificar os tipos. A inspeção de elementos é um recurso de último caso. Se precisar fazer esse acesso sem verificação, indique isso explicitamente com `any`.

### O namespace JSX no TypeScript {/*the-jsx-namespace-in-typescript*/}
_A predefinição `react-19` inclui essa mudança no codemod [`scoped-jsx`](https://github.com/eps1lon/types-react-codemod#scoped-jsx)._

Há muito tempo a comunidade pede a substituição do namespace global `JSX` por `React.JSX` nas nossas definições de tipos. Isso reduz o número de tipos globais e evita conflitos entre bibliotecas de interface que usam JSX.

Agora você precisa colocar a extensão do namespace JSX dentro de uma declaração `declare module "..."`.

```diff
// global.d.ts
+ declare module "react" {
    namespace JSX {
      interface IntrinsicElements {
        "my-element": {
          myElementProps: string;
        };
      }
    }
+ }
```

O módulo exato depende do ambiente de execução de JSX configurado em `compilerOptions` no seu `tsconfig.json`.

- Para `"jsx": "react-jsx"`, use `react/jsx-runtime`.
- Para `"jsx": "react-jsxdev"`, use `react/jsx-dev-runtime`.
- Para `"jsx": "react"` e `"jsx": "preserve"`, use `react`.

### Melhorias na tipagem de `useReducer` {/*better-usereducer-typings*/}

Graças a [@mfp22](https://github.com/mfp22), `useReducer` agora infere melhor os tipos.

Essa melhoria exigiu uma mudança que quebra a compatibilidade. O `useReducer` deixou de aceitar o tipo completo do reducer como argumento de tipo. Você pode deixar o TypeScript inferir os tipos pelo contexto ou informar os tipos do estado e da ação.

Recomendamos _não_ passar argumentos de tipo para `useReducer`.
```diff
- useReducer<React.Reducer<State, Action>>(reducer)
+ useReducer(reducer)
```
Nos casos em que a inferência não funcionar, informe explicitamente os tipos do estado e da ação. Passe `Action` dentro de uma tupla.
```diff
- useReducer<React.Reducer<State, Action>>(reducer)
+ useReducer<State, [Action]>(reducer)
```
Se você definir o reducer diretamente na chamada, recomendamos anotar os tipos dos parâmetros da função.
```diff
- useReducer<React.Reducer<State, Action>>((state, action) => state)
+ useReducer((state: State, action: Action) => state)
```
Faça o mesmo se mover a definição do reducer para fora da chamada de `useReducer`.

```ts
const reducer = (state: State, action: Action) => state;
```

## Histórico de mudanças {/*changelog*/}

### Outras mudanças que quebram a compatibilidade {/*other-breaking-changes*/}

- **react-dom** passou a gerar um erro para URLs `javascript:` em `src` e `href` [#26507](https://github.com/react/react/pull/26507).
- **react-dom** removeu `errorInfo.digest` de `onRecoverableError` [#28222](https://github.com/react/react/pull/28222).
- **react-dom** removeu `unstable_flushControlled` [#26397](https://github.com/react/react/pull/26397).
- **react-dom** removeu `unstable_createEventHandle` [#28271](https://github.com/react/react/pull/28271).
- **react-dom** removeu `unstable_renderSubtreeIntoContainer` [#28271](https://github.com/react/react/pull/28271).
- **react-dom** removeu `unstable_runWithPriority` [#28271](https://github.com/react/react/pull/28271).
- **react-is** removeu métodos descontinuados de `react-is` [28224](https://github.com/react/react/pull/28224).

### Outras mudanças notáveis {/*other-notable-changes*/}

- O React passou a agrupar as faixas de prioridade síncrona, padrão e contínua [#25700](https://github.com/react/react/pull/25700).
- O React deixou de pré-renderizar os irmãos de componentes suspensos [#26380](https://github.com/react/react/pull/26380).
- O React detecta ciclos infinitos causados por atualizações durante a renderização [#26625](https://github.com/react/react/pull/26625).
- As Transições em eventos `popstate` agora são síncronas [#26025](https://github.com/react/react/pull/26025).
- O React DOM deixou de exibir o aviso sobre efeitos de layout durante a renderização no servidor [#26395](https://github.com/react/react/pull/26395).
- Ao receber uma string vazia em `src` ou `href`, o React DOM emite um aviso e não define o atributo, exceto em tags de âncora [#28124](https://github.com/react/react/pull/28124).

Confira a lista completa no [histórico de mudanças](https://github.com/react/react/blob/main/CHANGELOG.md#1900-december-5-2024).

---

Obrigado a [Andrew Clark](https://twitter.com/acdlite), [Eli White](https://twitter.com/Eli_White), [Jack Pope](https://github.com/jackpope), [Jan Kassens](https://github.com/kassens), [Josh Story](https://twitter.com/joshcstory), [Matt Carroll](https://twitter.com/mattcarrollcode), [Noah Lemen](https://twitter.com/noahlemen), [Sophie Alpert](https://twitter.com/sophiebits) e [Sebastian Silbermann](https://twitter.com/sebsilbermann) por revisar e editar esta postagem.
