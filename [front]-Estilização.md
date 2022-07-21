Padrões, guias e boas práticas que devem ser seguidos nos arquivos de estilização.

# Organização das propriedades de css
A estilização de um componente pode demandar uma grande quantidade de propriedades que, se mal organizadas, dificultam a leitura. Um padrão de organização das propriedades facilita encontrar propriedades, corrigir e evitar possíveis problemas.

## Padrão estabelecido
```
{
  [display]
  [configurações de flex]

  [margin]
  [outline]
  [border]
  [padding]

  [width, max-width, etc.]
  [height, max-height, etc.]

  [position]
  [left, right]
  [top, bottom]

  [Configurações de texto]

  [opacity]
  [color]
  [background]
  [box-shadow]

  [Configurações de transição]
  [Configurações de animação]

  [@media]

  [Seletores do componente]

  [Seletores dos filhos]
}
```

Observe o Do e Don't abaixo e observe em qual dos 2 casos fica mais fácil:
1. Notar a propriedade duplicada.
2. Fazer uma alteração no tamanho da fonte.

## ✅ Do
```scss
button {
  appearance: none;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  
  width: 100%;
  height: 48px;
  
  outline: none;
  border: 0;
  border-radius: 8px;
  padding: 0px 8px;
  
  font-weight: 600;
  font-size: 0.9rem;
  text-transform: uppercase;
  
  cursor: pointer;
  
  color: #ff00ff;
  color: #ffffff;
  background: #42abdd;
  box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24);
  
  transition: background-color 150ms linear;
  
  &:hover {
    background: #7cccf3;
    box-shadow: 0 3px 6px rgba(0,0,0,0.16), 0 3px 6px rgba(0,0,0,0.23);
  }
  
  & > span {
    color: #ff5757;
    font-size: 2rem;
  }
}
```

## ❌ Don't
```scss
button {
  &:hover {
    background: #7cccf3;
    box-shadow: 0 3px 6px rgba(0,0,0,0.16), 0 3px 6px rgba(0,0,0,0.23);
  }

  padding: 0px 8px;
  font-weight: 600;
  display: flex;
  gap: 8px;
  color: #ff00ff;
  width: 100%;
  height: 48px;
  outline: none;
  border: 0;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24);
  transition: background-color 150ms linear;
  text-transform: uppercase;
  appearance: none;
  cursor: pointer;
  background: #42abdd;
  color: #ffffff;
  font-size: 0.9rem;
  align-items: center;
  justify-content: center;
  
  & > span {
    color: #ff5757;
    font-size: 2rem;
  }
}
```