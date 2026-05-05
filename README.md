<img width="1365" height="716" alt="Captura de tela 2026-05-04 212953" src="https://github.com/user-attachments/assets/49a9fabf-2d6e-471d-9204-fcca94b96a74" />
<img width="724" height="565" alt="Captura de tela 2026-05-04 212727" src="https://github.com/user-attachments/assets/04fae2d0-f946-4858-9f30-71505a2262fc" />
---

## 🧪 Testes

### Executar Testes Unitários

```bash
pnpm test
```

### Resultado Esperado

```
✓ tests/session-store.test.ts (9 tests)
Test Files  1 passed (1)
Tests  9 passed (9)
```

---

## 🚀 Build e Deployment

### Gerar APK (Android)

```bash
eas build --platform android --release
```

### Gerar IPA (iOS)

```bash
eas build --platform ios --release
```

### Publicar na Play Store

1. Crie conta no Google Play Console
2. Registre o app
3. Faça upload do APK
4. Preencha informações e publique

### Publicar na App Store

1. Crie conta no Apple Developer Program
2. Registre o Bundle ID
3. Use EAS Submit para enviar
4. Aguarde revisão

---

## 🎨 Paleta de Cores

| Cor | Claro | Escuro | Uso |
|-----|-------|--------|-----|
| **Primary** | #1565C0 | #42A5F5 | Botões, destaques |
| **Background** | #F5F7FA | #0D1117 | Fundo |
| **Surface** | #FFFFFF | #161B22 | Cards |
| **Foreground** | #1A1A2E | #E6EDF3 | Texto |
| **Muted** | #6B7280 | #8B949E | Texto secundário |
| **Success** | #16A34A | #4ADE80 | OK |
| **Error** | #DC2626 | #F87171 | Erro |

---

## 📱 Permissões Necessárias

### Android
```
CAMERA, RECORD_AUDIO, MODIFY_AUDIO_SETTINGS, POST_NOTIFICATIONS, INTERNET
```

### iOS
```
NSCameraUsageDescription: "Necessário para videoconferências"
NSMicrophoneUsageDescription: "Necessário para videoconferências"
```

---

## 🔧 Troubleshooting

### O app não carrega no Expo Go
- Verifique sua conexão de internet
- Reinicie o servidor: `pnpm dev`
- Limpe o cache: `rm -rf node_modules && pnpm install`

### Jitsi Meet não conecta
- Verifique a URL do servidor
- Confirme que o servidor está online
- Teste em outro dispositivo

### Anotações não aparecem
- Verifique se o overlay está ativado (botão ✏️)
- Tente recarregar a página
- Reinicie o app

### Histórico não salva
- Verifique permissões de armazenamento
- Limpe o cache do app
- Reinstale o app

---

## 📞 Suporte

Para dúvidas ou problemas:

1. Consulte a seção **Troubleshooting** acima
2. Verifique a documentação do [Expo](https://docs.expo.dev)
3. Verifique a documentação do [Jitsi Meet](https://jitsi.github.io/handbook/)

---

## 📄 Licença

Este projeto é licenciado sob a **Licença MIT**. Veja o arquivo `LICENSE` para detalhes.

---

## 🤝 Contribuições

Contribuições são bem-vindas! Veja `CONTRIBUTING.md` para diretrizes.

---

## 🎯 Roadmap

- [ ] Chat de texto durante a chamada
- [ ] Captura de screenshots das anotações
- [ ] Notificações push
- [ ] Integração com sistemas de ticketing
- [ ] Suporte a múltiplos usuários
- [ ] Gravação de sessões

---

## 👨‍💻 Desenvolvido com

- **Manus AI** — Geração e otimização de código
- **React Native** — Framework mobile
- **Expo** — Plataforma de desenvolvimento
- **Jitsi Meet** — Videoconferência
- **TypeScript** — Type safety

---

## 📊 Estatísticas do Projeto

- **Linhas de Código:** ~2.500
- **Componentes:** 15+
- **Testes:** 9 testes passando
- **Tecnologias:** 20+
- **Tempo de Desenvolvimento:** Otimizado com Manus AI

