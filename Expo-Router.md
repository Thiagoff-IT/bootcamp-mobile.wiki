
# Expo Router Wiki

## 📦 Instalação Rápida

### Pré-requisitos
- Node.js 18+
- Expo CLI instalado globalmente
  ```bash
  npm install -g expo-cli
  ```
- Editor de código (VS Code recomendado)

### Criar Novo Projeto
```bash
npx create-expo-app --template @expo/expo-router-demo
```

### Estrutura do Projeto
```
meu-projeto/
├── app/
│   ├── _layout.js       # Layout principal
│   ├── index.js         # Página inicial
│   └── [outra-pagina].js # Rota dinâmica
├── components/          # Componentes reutilizáveis
├── assets/              # Imagens/fontes
└── package.json
```

## 🚀 Configuração Inicial

1. Navegue para o diretório do projeto:
   ```bash
   cd meu-projeto
   ```

2. Inicie o servidor de desenvolvimento:
   ```bash
   npm start
   # ou para iOS
   npm run ios
   # ou para Android
   npm run android
   ```

## 🔄 Rotas Básicas

### Criando uma Página
```jsx
// app/index.js
import { View, Text } from 'react-native';

export default function Home() {
  return (
    <View>
      <Text>Bem-vindo ao Expo Router!</Text>
    </View>
  );
}
```

### Navegação Entre Páginas
```jsx
import { Link } from 'expo-router';

function NavigationExample() {
  return (
    <Link href="/sobre">
      Ir para Sobre
    </Link>
  );
}
```

## 📚 Recursos Principais

| Funcionalidade       | Descrição                           |
|----------------------|-------------------------------------|
| Sistema de Arquivos  | Rotas baseadas na estrutura de pastas |
| Layouts Aninhados    | Crie layouts hierárquicos           |
| Navegação Nativa     | Integração com navegação nativa     |
| SSR Suporte          | Renderização no servidor opcional   |

## ❓ FAQ

**Q:** Como criar rotas dinâmicas?<br>
**A:** Crie arquivos com colchetes: `[id].js`

**Q:** Posso usar com React Navigation?<br>
**A:** Sim! Veja a [documentação de integração](https://docs.expo.dev/router/advanced/react-navigation/)

## 📌 Exemplo Completo

```jsx
// app/_layout.js
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: 'Home' }} />
    </Stack>
  );
}
```

## 🌐 Links Úteis
- [Documentação Oficial](https://docs.expo.dev/router/)
- [Repositório GitHub](https://github.com/expo/router)
- [Exemplos Completos](https://github.com/expo/examples)
