# LinguChat

Assistente de tradução em tempo real (Kotlin, Jetpack Compose, Material 3) com modo flutuante
sobre outras apps (WindowManager + AccessibilityService) e tradução via MyMemory (Retrofit + Coroutines).

## Compilar
- **GitHub Actions**: faz push para `main` → separador *Actions* → *Build APK* → Artifact `app-debug-apk`.
- **Local**: abrir no Android Studio (JDK 17) ou `gradle assembleDebug`
  (opcional: `gradle wrapper --gradle-version 8.9` para gerar o `gradlew`).

## Primeira utilização do modo flutuante
1. Ativar «Ativar Tradutor Flutuante» e conceder «Sobreposição sobre outras apps».
2. Ativar o serviço «LinguChat» em Definições → Acessibilidade.
   - Android 13+ com APK instalado fora da Play Store: Definições → Apps → LinguChat → ⋮ →
     «Permitir definições restritas», e só depois ativar o serviço.
3. Abrir Instagram/TikTok/WhatsApp, tocar na bolha 🌐.

## Limites
A API pública MyMemory tem quota diária por IP (~5000 caracteres sem chave) e 500 caracteres por pedido.
