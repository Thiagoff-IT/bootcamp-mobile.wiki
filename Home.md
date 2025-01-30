
Welcome to the bootcamp-moble wiki!

# 📚 **Documentação do Bootcamp de Desenvolvimento Mobile com [Expo](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#expo)**  

## **Índice**
1. [Expo](#expo)  
2. [Expo Router](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#expo-router)
3. [NativeWind](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#nativewind)
4. [Zod](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#zod)
5. [TypeScript](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#typescript)
6. [React Query](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#react-query)
7. [EAS Build](https://chatgpt.com/c/679a62cf-4d98-8001-8359-76171ee13653#eas-build)

---

## 📱 **Expo**  

### O que é?  
Expo é uma plataforma que facilita o desenvolvimento de aplicativos móveis com React Native. Ele fornece ferramentas e APIs para acessar funcionalidades nativas sem necessidade de configuração complexa.  

### **Vantagens**
- Sem necessidade de configuração nativa complexa (Xcode ou Android Studio).  
- APIs prontas para uso (Localização, Câmera, Haptics).  
- Simulação fácil no Expo Go.  

### **Instalação**  
```bash
npm install -g expo-cli
npx create-expo-app myApp
cd myApp
npm start
```

### **Comandos úteis**
- `npm start`: Inicia o servidor de desenvolvimento.  
- `npm run android`: Executa o app em um emulador Android.  
- `npm run ios`: Executa o app em um emulador iOS.  

### **APIs do Expo**
- **Camera**: Permite tirar fotos.  
- **Location**: Acessa a localização do usuário.  
- **Haptics**: Feedback tátil.  

**Exemplo básico com a API de Localização:**  
```tsx
import * as Location from 'expo-location';
import { useEffect, useState } from 'react';
import { Text, View, Button } from 'react-native';

export default function App() {
  const [location, setLocation] = useState(null);

  const getLocation = async () => {
    let { status } = await Location.requestForegroundPermissionsAsync();
    if (status !== 'granted') {
      alert('Permissão negada');
      return;
    }

    let currentLocation = await Location.getCurrentPositionAsync({});
    setLocation(currentLocation);
  };

  return (
    <View>
      <Button title="Obter Localização" onPress={getLocation} />
      {location && <Text>{JSON.stringify(location)}</Text>}
    </View>
  );
}
```

---

## 🚀 **Expo Router**  

### O que é?  
Expo Router é uma biblioteca de roteamento para aplicativos React Native, baseada no sistema de rotas do Next.js.  

### **Instalação**
```bash
npm install expo-router
```

### **Configuração**
1. Certifique-se de que o diretório `pages/` está criado no projeto.
2. Crie arquivos correspondentes às rotas:  

```
pages/
├── index.tsx (Tela Inicial)
├── perfil.tsx (Tela de Perfil)
```

### **Exemplo básico**  
```tsx
import { Link } from 'expo-router';
import { Text, View } from 'react-native';

export default function Home() {
  return (
    <View>
      <Text>Página Inicial</Text>
      <Link href="/perfil">Ir para Perfil</Link>
    </View>
  );
}
```

---

## 🎨 **NativeWind**  

### O que é?  
NativeWind permite utilizar classes do Tailwind CSS para estilizar componentes React Native.

### **Instalação**  
```bash
npm install nativewind tailwindcss
npx tailwindcss init
```

### **Configuração do Tailwind CSS**  
Adicione a configuração abaixo ao arquivo `tailwind.config.js`:  
```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./App.{js,jsx,ts,tsx}", "./pages/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

### **Exemplo de uso**
```tsx
import { Text, View } from 'react-native';

export default function App() {
  return (
    <View className="flex-1 items-center justify-center bg-blue-200">
      <Text className="text-lg font-bold">Hello NativeWind!</Text>
    </View>
  );
}
```

---

## ✅ **Zod**  

### O que é?  
Zod é uma biblioteca de validação de dados em TypeScript que permite criar esquemas para validações robustas.  

### **Instalação**
```bash
npm install zod
```

### **Exemplo básico**
```tsx
import { z } from 'zod';

const userSchema = z.object({
  name: z.string(),
  age: z.number().min(18, "Idade mínima é 18 anos"),
});

const result = userSchema.safeParse({ name: "Thiago", age: 17 });
console.log(result);
```

---

## 🛠 **TypeScript**  

### O que é?  
TypeScript é um superset do JavaScript que adiciona tipagem estática ao código, proporcionando mais segurança e legibilidade.  

### **Instalação**
```bash
npm install typescript --save-dev
npx tsc --init
```

### **Principais tipos**
- `string`, `number`, `boolean`, `array`, `object`, `any`  
**Exemplo:**  
```tsx
type User = {
  name: string;
  age: number;
};

const user: User = { name: "Thiago", age: 25 };
```

---

## 🔄 **React Query**  

### O que é?  
React Query é uma biblioteca para gerenciamento de estado assíncrono e consumo de APIs.  

### **Instalação**
```bash
npm install @tanstack/react-query
```

### **Configuração básica**
```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';
import { Text } from 'react-native';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <UserData />
    </QueryClientProvider>
  );
}

function UserData() {
  const { data, isLoading } = useQuery(["userData"], () =>
    fetch("https://jsonplaceholder.typicode.com/users/1").then(res => res.json())
  );

  if (isLoading) return <Text>Carregando...</Text>;

  return <Text>{data.name}</Text>;
}

export default App;
```

---

## 🏗 **EAS Build**  

### O que é?  
EAS Build é uma plataforma da [Expo](https://docs.expo.dev/) para criação de builds nativas para Android e iOS sem a necessidade de Xcode ou Android Studio.

### **Instalação**
```bash
npm install -g eas-cli
eas login
```

### **Configuração**
1. Inicialize o EAS no projeto:  
   ```bash
   eas init
   ```
2. Crie um build para Android:  
   ```bash
   eas build --platform android
   ```

### **Publicação**
- Siga o guia oficial da [Expo](https://docs.expo.dev) para publicar no App Store e Google Play.
