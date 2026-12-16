# Partenon no iPhone (iOS) — o que já está pronto e o que falta

## Já preparado neste projeto

- Workflow `ios-unsigned` no `codemagic.yaml`: compila o app iOS em
  Mac mini M2 no Codemagic, **sem assinatura**, e gera
  `Partenon-unsigned.ipa` só para validar que o código compila para iOS.
- Bundle ID: `br.com.partenon.jornada`
- Nome exibido no iPhone: **Partenon**
- iOS mínimo: 13.0; tela cheia; retrato e paisagem.
- Permissões mínimas: **nenhuma** (sem câmera, microfone, localização,
  fotos ou rede — o jogo roda local de `assets/jogo.html`).
- Jogo sem alteração: o mesmo `assets/jogo.html` da versão Android aprovada.

> Importante: o IPA **sem assinatura não instala** num iPhone comum.
> Diferente do Android, a Apple só permite instalar app assinado com
> certificado de desenvolvedor, via TestFlight ou App Store.

## O que falta (depende do Renato)

1. **Conta Apple Developer** — US$ 99/ano, em developer.apple.com,
   com o Apple ID dele (pessoa física basta para começar).
2. **Registrar o Bundle ID** `br.com.partenon.jornada` no portal da Apple
   (Certificates, Identifiers & Profiles) e criar o app no App Store Connect.
3. **Certificado de distribuição + provisioning profile** — o Codemagic
   gera e gerencia isso automaticamente depois de conectar a conta:
   Codemagic → Teams → Integrations → App Store Connect (chave de API
   criada no App Store Connect) e Code signing identities.
4. **Ícone do app** 1024×1024 sem transparência (hoje o build usa o
   ícone padrão do Flutter; para TestFlight/App Store precisa do ícone
   definitivo do Partenon).
5. Trocar o workflow para build assinado e envio ao TestFlight
   (modelo abaixo), rodar, e convidar testadores pelo e-mail/Apple ID.

## Modelo do workflow assinado (ativar quando houver conta)

```yaml
  ios-testflight:
    name: Partenon Jogo - iOS TestFlight
    instance_type: mac_mini_m2
    max_build_duration: 60
    environment:
      flutter: stable
      xcode: latest
      cocoapods: default
      ios_signing:
        distribution_type: app_store
        bundle_identifier: br.com.partenon.jornada
      vars:
        APP_STORE_APPLE_ID: 0000000000  # id numerico do app no App Store Connect
    integrations:
      app_store_connect: codemagic  # nome da integracao criada no Codemagic
    scripts:
      # mesmos passos de gerar a pasta ios e ajustar bundle id/nome
      # do workflow ios-unsigned, depois:
      - name: Aplicar perfis de assinatura
        script: xcode-project use-profiles
      - name: Compilar IPA assinado
        script: flutter build ipa --release --export-options-plist=$HOME/export_options.plist
    artifacts:
      - build/ios/ipa/*.ipa
    publishing:
      app_store_connect:
        auth: integration
        submit_to_testflight: true
```

## Resumo

Sem conta Apple Developer: só dá para validar a compilação
(workflow `ios-unsigned`). Com a conta e a integração no Codemagic,
o mesmo projeto gera o IPA assinado e sobe para o TestFlight,
onde o Renato e quem ele convidar instalam no iPhone.
