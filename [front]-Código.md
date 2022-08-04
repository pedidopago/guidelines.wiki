Padrões, guias e boas práticas que devem ser seguidos no código.

# Export
Na maioria dos casos utilizamos Named Export (`export function ...`). O Default Export (`export default function ...`) é utilizado somente quando necessário como, por exemplo, nas páginas do Next. Acreditamos que isso contribui para uma melhor leitura e padronização do código uma vez que para mudar o nome de um import é preciso explicitamente indicar essa ação como `import { Button as MyFavoriteButton } from '@pedidopago/ui';` ao contrário do que seria no Default Export que permite escolher qualquer nome de forma menos explicita `import MyFavoriteButton from '@pedidopago/ui';`.

## ✅ Do
```ts
export function MyComponent() {...}

export const MyContainer = styled.div`...`;

export interface MyComponentProps {...};

export const MyObject = {...};
```

## ❌ Don't
```ts
export default function MyComponent() {...}

export default const MyContainer = styled.div`...`;

export default interface MyComponentProps {...};

export default const MyObject = {...};
```

# Return dos componentes funcionais
Os componentes funcionais devem conter apenas um único retorno. Ter vários retornos espalhados pela função pode dificultar a legibilidade, já um único retorno contendo todas a lógica facilita o entendimento das condições e funcionalidades do que será renderizado.

## ✅ Do
```ts
export function Foo() {
  const [loading, setLoading] = useEffect(false);

  return (
    loading ? (
      <p>Loading...</p>
    ) : (
      <button onClick={() => setLoading(true)}>
        Begin to load
      </button>
    )
  );
}
``` 
## ❌ Don't
```ts
export function Foo() {
  const [loading, setLoading] = useEffect(false);

  if (loading) {
    return (<p>Loading...</p>);
  }

  return (
    <button onClick={() => setLoading(true)}>
      Begin to load
    </button>
  );
}
``` 