---
title: exhaustive-deps
---

<Intro>

Valida que os arrays de dependências dos hooks do React contêm todas as dependências necessárias.

</Intro>

## Detalhes da Regra {/*rule-details*/}

Hooks do React como `useEffect`, `useMemo` e `useCallback` aceitam arrays de dependências. Quando um valor usado dentro desses hooks não está no array de dependências, o React não executa o efeito de novo nem recalcula o valor quando essa dependência muda. Isso causa closures obsoletas, em que o hook usa valores desatualizados.

## Violações Comuns {/*common-violations*/}

Este erro costuma acontecer quando você tenta "enganar" o React sobre as dependências para controlar quando um efeito é executado. Efeitos devem sincronizar seu componente com sistemas externos. O array de dependências diz ao React quais valores o efeito usa, para que o React saiba quando sincronizar de novo.

Se você estiver brigando com o linter, provavelmente precisa reestruturar seu código. Veja [Removendo Dependências de Effects](/learn/removing-effect-dependencies) para saber como.

### Inválido {/*invalid*/}

Exemplos de código incorreto para esta regra:

```js
// ❌ Dependência faltando
useEffect(() => {
  console.log(count);
}, []); // Falta 'count'

// ❌ Prop faltando
useEffect(() => {
  fetchUser(userId);
}, []); // Falta 'userId'

// ❌ Dependências incompletas
useMemo(() => {
  return items.sort(sortOrder);
}, [items]); // Falta 'sortOrder'
```

### Válido {/*valid*/}

Exemplos de código correto para esta regra:

```js
// ✅ Todas as dependências incluídas
useEffect(() => {
  console.log(count);
}, [count]);

// ✅ Todas as dependências incluídas
useEffect(() => {
  fetchUser(userId);
}, [userId]);
```

## Solução de Problemas {/*troubleshooting*/}

### Adicionar uma função como dependência causa loops infinitos {/*function-dependency-loops*/}

Você tem um efeito, mas está criando uma nova função a cada renderização:

```js
// ❌ Causa loop infinito
const logItems = () => {
  console.log(items);
};

useEffect(() => {
  logItems();
}, [logItems]); // Loop infinito!
```

Na maioria dos casos, você não precisa do efeito. Em vez disso, chame a função onde a ação acontece:

```js
// ✅ Chame a partir do manipulador de eventos
const logItems = () => {
  console.log(items);
};

return <button onClick={logItems}>Log</button>;

// ✅ Ou derive durante a renderização se não houver efeito colateral
items.forEach(item => {
  console.log(item);
});
```

Se você realmente precisa do efeito (por exemplo, para se inscrever em algo externo), torne a dependência estável:

```js
// ✅ useCallback mantém a referência da função estável
const logItems = useCallback(() => {
  console.log(items);
}, [items]);

useEffect(() => {
  logItems();
}, [logItems]);

// ✅ Ou mova a lógica direto para dentro do efeito
useEffect(() => {
  console.log(items);
}, [items]);
```

### Executar um efeito só uma vez {/*effect-on-mount*/}

Você quer executar um efeito uma única vez na montagem, mas o linter reclama de dependências faltando:

```js
// ❌ Dependência faltando
useEffect(() => {
  sendAnalytics(userId);
}, []); // Falta 'userId'
```

Inclua a dependência (recomendado) ou use uma ref se você realmente precisar executar só uma vez:

```js
// ✅ Inclua a dependência
useEffect(() => {
  sendAnalytics(userId);
}, [userId]);

// ✅ Ou use uma ref como proteção dentro do efeito
const sent = useRef(false);

useEffect(() => {
  if (sent.current) {
    return;
  }

  sent.current = true;
  sendAnalytics(userId);
}, [userId]);
```

## Opções {/*options*/}

Você pode configurar hooks de efeito personalizados usando as configurações compartilhadas do ESLint (disponível no `eslint-plugin-react-hooks` 6.1.1 e posteriores):

```js
{
  "settings": {
    "react-hooks": {
      "additionalEffectHooks": "(useMyEffect|useCustomEffect)"
    }
  }
}
```

- `additionalEffectHooks`: padrão regex que identifica hooks personalizados que devem ter suas dependências verificadas. Essa configuração é compartilhada por todas as regras do `react-hooks`.

Por compatibilidade com versões anteriores, esta regra também aceita uma opção no nível da regra:

```js
{
  "rules": {
    "react-hooks/exhaustive-deps": ["warn", {
      "additionalHooks": "(useMyCustomHook|useAnotherHook)"
    }]
  }
}
```

- `additionalHooks`: regex para hooks que devem ter suas dependências verificadas. **Observação:** se esta opção no nível da regra for especificada, ela tem precedência sobre a configuração compartilhada em `settings`.
