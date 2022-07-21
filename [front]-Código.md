Padrões, guias e boas práticas que devem ser seguidos no código.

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