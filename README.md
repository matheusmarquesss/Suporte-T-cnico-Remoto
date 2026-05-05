

📱 Aplicativo de Suporte Técnico Remoto com IA
🎯 Objetivo

Desenvolver um aplicativo Android original que integra Inteligência Artificial generativa com comunicação em tempo real, utilizando:

Jitsi Meet para videoconferência
Manus AI para assistência no desenvolvimento

O foco do projeto é resolver a dificuldade de suporte técnico remoto para usuários leigos.

💡 Proposta da Solução

O aplicativo permite que usuários recebam suporte técnico remoto através de videoconferência, com recursos que facilitam a comunicação e resolução de problemas.

Diferencial

O diferencial do projeto está no contexto de uso:

✏️ Anotações visuais em tempo real (overlay)
🧠 Apoio de IA no desenvolvimento e lógica do sistema
📂 Histórico de sessões
📱 Interface simplificada
🛠️ Tecnologias Utilizadas
React Native
Expo
TypeScript
Jitsi Meet
Manus AI
⚙️ Funcionalidades
Videoconferência em tempo real
Sistema de anotações durante a chamada
Armazenamento de histórico
Interface responsiva
🧪 Testes
Executar testes
pnpm test
Resultado esperado
✓ tests/session-store.test.ts (9 tests)
Test Files  1 passed (1)
Tests       9 passed (9)
🚀 Execução do Projeto
Instalar dependências
pnpm install
Rodar o projeto
pnpm dev
📦 Build (Android)
eas build --platform android --release
📱 Permissões Necessárias (Android)
CAMERA
RECORD_AUDIO
MODIFY_AUDIO_SETTINGS
POST_NOTIFICATIONS
INTERNET
🎨 Interface

<img width="783" height="576" alt="Captura de tela 2026-05-04 212750" src="https://github.com/user-attachments/assets/52b98aff-65de-4ec6-97fc-0c1c6f529ff7" />
<img width="1365" height="716" alt="Captura de tela 2026-05-04 212953" src="https://github.com/user-attachments/assets/77a97784-8b3e-4e87-86bf-a060865e5448" />
<img width="780" height="604" alt="Captura de tela 2026-05-04 212835" src="https://github.com/user-attachments/assets/74b4392c-9f00-4988-ae1c-1742cde967e4" />


🔧 Problemas Conhecidos
Instabilidade em redes lentas
Dependência do servidor de videoconferência
Possíveis falhas no overlay
🗺️ Melhorias Futuras
Chat em tempo real
Gravação de sessões
Integração com sistemas de ticket
Notificações push
📄 Licença

MIT

👨‍💻 Considerações Finais

O projeto demonstra a integração entre IA generativa e ferramentas open-source para criação de uma solução prática de suporte técnico remoto.
