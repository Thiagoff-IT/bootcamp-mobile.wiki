## Passo a Passo para Iniciantes

#### 1. **Criar um Novo Projeto Expo**
Se você ainda não tem um projeto Expo, crie um novo:

```bash
npx create-expo-app meu-projeto
cd meu-projeto
```

#### 2. **Instalar o Expo Router**
O Expo Router é uma biblioteca de roteamento para Expo. Instale-o com:

```bash
npx expo install expo-router
```

#### 3. **Configurar o Expo Router**
Crie uma pasta `app` na raiz do seu projeto. Dentro dela, crie um arquivo `_layout.tsx` e um arquivo `index.tsx`:

- `app/_layout.tsx`:

```tsx
import { Stack } from 'expo-router';

export default function Layout() {
  return <Stack />;
}
```

- `app/index.tsx`:

```tsx
import { Text, View } from 'react-native';

export default function Home() {
  return (
    <View>
      <Text>Bem-vindo ao meu projeto!</Text>
    </View>
  );
}
```

#### 4. **Instalar o NativeWind**
Agora, instale o NativeWind e suas dependências:

```bash
npm install nativewind
npm install --save-dev tailwindcss
```

#### 5. **Configurar o Tailwind CSS**
Crie um arquivo `tailwind.config.js` na raiz do projeto:

```bash
npx tailwindcss init
```

No arquivo `tailwind.config.js`, configure o conteúdo para incluir os arquivos do seu projeto:

```javascript
module.exports = {
  content: [
    './app/**/*.{js,jsx,ts,tsx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

#### 6. **Configurar o Babel**
Crie ou edite o arquivo `babel.config.js` na raiz do projeto para incluir o plugin do NativeWind:

```javascript
module.exports = function(api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['nativewind/babel'],
  };
};
```

#### 7. **Usar o NativeWind nos Componentes**
Agora você pode usar classes do Tailwind diretamente nos seus componentes. Por exemplo, no arquivo `app/index.tsx`:

```tsx
import { Text, View } from 'react-native';

export default function Home() {
  return (
    <View className="flex-1 justify-center items-center bg-blue-100">
      <Text className="text-2xl font-bold text-blue-800">Bem-vindo ao meu projeto!</Text>
    </View>
  );
}
```

#### 8. **Executar o Projeto**
Finalmente, execute o projeto:

```bash
npx expo start
```

Agora, você deve ver a tela inicial do seu projeto com os estilos aplicados usando o NativeWind!

### Resumo
1. Crie um projeto Expo.
2. Instale e configure o Expo Router.
3. Instale o NativeWind e o Tailwind CSS.
4. Configure o Tailwind e o Babel.
5. Use classes do Tailwind nos seus componentes.
6. Execute o projeto e veja os estilos aplicados.