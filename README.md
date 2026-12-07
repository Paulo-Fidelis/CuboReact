<div align="center">

# 🧊 CUBO — Plataforma Educacional Interativa

**Aplicação mobile e web desenvolvida com React Native, Expo e Firebase Firestore para aprendizagem por áreas temáticas e desafios gamificados.**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📖 Sobre o Projeto

O **CUBO** é uma aplicação educacional multiplataforma (Android, iOS e Web) criada para apoiar estudantes desde o ensino infantil até ao ensino médio. A plataforma organiza conteúdos didáticos por áreas de conhecimento e oferece questionários interativos (*quizzes*) com sistema de pontuação em tempo real, armazenando dados de utilizadores, matérias e desafios na nuvem através do **Cloud Firestore**.

---

## ✨ Funcionalidades

- **Splash Screen & Identidade Visual:** Ecrã inicial (`StartScreen`) com tipografia personalizada (`Squada One`) e redirecionamento automático para o fluxo de autenticação.
- **Autenticação e Registo de Utilizadores:** Criação de conta (`CadastroScreen`) com seleção de nível de escolaridade (*Infantil*, *Fundamental 1*, *Fundamental 2* e *Ensino Médio*) e início de sessão (`LoginScreen`) com encaminhamento diferenciado para perfis de estudante (`Home`) e administração (`AdmHome`).
- **Gestão de Perfil:** Visualização e edição de dados pessoais, nível de escolaridade e palavra-passe diretamente na aplicação (`ProfileScreen`).
- **Exploração por Áreas de Conhecimento:** Listagem dinâmica de disciplinas/áreas (`HomeScreen` e `AreaScreen`) com ícones, cores personalizadas e acesso aos respetivos materiais de estudo (`ConteudoScreen`).
- **Desafios Gamificados (Quizzes):** Sistema de perguntas de escolha múltipla (`DesafioScreen`) com acompanhamento de progresso, cálculo de pontuação final e opção de reiniciar o desafio.

---

## 🛠️ Tecnologias Utilizadas

- **Core & Multiplataforma:** React Native, Expo, React Native Web
- **Navegação:** React Navigation (`@react-navigation/native`)
- **Interface & Componentes:** React Native Elements, `@expo/vector-icons` (AntDesign, FontAwesome6), `@react-native-picker/picker`, `expo-font`
- **Base de Dados (BaaS):** Firebase (`firebase/app` e Cloud Firestore)

---

## 📂 Estrutura de Ecrãs e Módulos

```text
├── firebase.js              # Configuração e inicialização do Firebase / Firestore
├── StartScreen.js           # Ecrã de abertura (Splash) com redirecionamento temporizado
├── LoginSignUpScreen.js     # Ecrã inicial de escolha entre
