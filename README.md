# 🏋️‍♂️ IAFit - Sistema de Análise Biomecânica Inteligente

O **IAFit** é uma solução de engenharia de software e visão computacional voltada à avaliação postural, contagem automatizada de repetições e monitoramento de exercícios físicos em tempo real. O sistema adota a arquitetura de **Edge Computing (Computação de Borda)** integrada a uma **API Matemática Back-end**, proporcionando alta precisão, baixa latência e preservação da privacidade dos dados.

A extração de pontos articulares ocorre localmente no dispositivo do usuário (Edge AI com Google ML Kit Pose e Flutter), eliminando a necessidade de transmissão contínua de vídeo pela rede. As coordenadas cinemáticas normalizadas são enviadas à API em Python, responsável pelos cálculos trigonométricos tridimensionais, detecção de fadiga e persistência de dados local e em nuvem.

---

## 🏛️ Arquitetura do Monorepo

O projeto utiliza a estrutura de **Monorepo**, promovendo separação de responsabilidades, versionamento unificado e boas práticas de *Clean Code*:

```text
iafit_projeto/
├── backend/                      # Motor Matemático e API Biomecânica (Python)
│   ├── core/
│   │   ├── analise_biomecanica.py  # Geometria vetorial 3D, ângulos e gasto calórico
│   │   ├── config_exercicios.py    # Catálogo parametrizado de 30 exercícios e METs
│   │   ├── firebase_client.py      # Integração e persistência em nuvem (Firestore)
│   │   ├── math_utils.py           # Filtros de suavização temporal e contadores
│   │   ├── motor_ia.py             # Máquina de estados, calibração e biomecânica
│   │   ├── ponte_flutter.py        # API HTTP local (POST /analisar_pose, /finalizar)
│   │   └── voz_client.py           # Síntese e feedback sonoro assíncrono (gTTS)
│   ├── main.py                     # Servidor HTTP da API matemática
│   ├── baixar_videos.py            # Coletor automatizado de vídeos de QA (yt-dlp)
│   ├── testador_lote.py            # Validação em lote da inferência biomecânica
│   ├── dataset_qa/                 # Repositório de vídeos curtos para testes de QA
│   └── requirements.txt            # Dependências Python
│
├── mobile/                       # Aplicação Cliente (Flutter + Google ML Kit)
│   ├── lib/
│   │   ├── models/                 # Modelos de dados e mapeamento do catálogo
│   │   ├── screens/                # Telas (Treinos, Exercícios, Histórico, Câmera)
│   │   ├── services/               # Rastreamento ML Kit, API Engine e SQLite
│   │   └── widgets/                # Componentes visuais e sobreposição do esqueleto
│   ├── test/                       # Testes de unidade, integração e interface
│   └── pubspec.yaml                # Dependências do ecossistema Flutter
│
└── docs/                         # Documentação Técnica e Artefatos do Projeto
    ├── ESTRUTURA_FIREBASE.md       # Modelagem de dados no Firestore
    ├── INTEGRACAO_FLUTTER.md       # Especificação do protocolo e rotas HTTP
    ├── relatorios_qa/              # Logs históricos gerados pelos testes em lote
    └── *.mp4                       # Vídeos e gravações de validação
```

### Divisão de Responsabilidades
* **`backend/`**: Implementa o servidor de cálculo vetorial tridimensional, máquinas de estado para exercícios, detecção algorítmica de fadiga concêntrica, calibração biomecânica, persistência remota no Firebase Firestore e rotinas automatizadas de Quality Assurance (QA).
* **`mobile/`**: Responsável pela captura de vídeo no dispositivo, inferência de visão computacional na borda (extração de 33 *landmarks* corporais via Google ML Kit), interface responsiva, persistência *offline-first* com SQLite e renderização do esqueleto articular em tempo real.
* **`docs/`**: Centraliza a documentação de arquitetura, guias de integração, especificações de banco de dados, relatórios de testes automatizados e mídias de validação.

---

## 🛠️ Tecnologias Utilizadas

* **[Python 3.11+](https://www.python.org/):** Núcleo matemático, processamento trigonométrico vetorial e servidor HTTP assíncrono.
* **[Flutter](https://flutter.dev/) (Dart):** Framework multiplataforma para desenvolvimento de interface nativa (Android, iOS e Desktop).
* **[Google ML Kit Pose Detection](https://developers.google.com/ml-kit/vision/pose-detection):** Módulo de Visão Computacional embarcado para extração em tempo real de 33 marcos anatômicos sem dependência de rede.
* **[Firebase Firestore](https://firebase.google.com/docs/firestore):** Banco de dados NoSQL em nuvem para histórico de sessões, métricas agregadas e persistência distribuída.
* **[SQLite](https://www.sqlite.org/) (`sqflite`):** Banco de dados relacional local integrado ao aplicativo móvel, garantindo operação offline e consulta imediata de métricas.

---

## 🚀 Execução do Back-end (API Python)

O Back-end opera como uma API REST local dedicada ao processamento cinemático das coordenadas articulares.

### 1. Acessar o Diretório do Back-end
```bash
cd backend
```

### 2. Configurar o Ambiente Virtual
```bash
# Criação do ambiente virtual
python -m venv venv

# Ativação no Linux/macOS
source venv/bin/activate

# Ativação no Windows (PowerShell)
# .\venv\Scripts\Activate.ps1
```

### 3. Dependências do Sistema (Linux / Ubuntu)
Em distribuições Linux, instale as bibliotecas de desenvolvimento de áudio necessárias:
```bash
sudo apt-get update
sudo apt-get install portaudio19-dev python3-pyaudio
```

### 4. Instalar as Dependências Python
```bash
pip install -r requirements.txt
```

### 5. Configurar Credenciais do Firebase (Opcional)
Para habilitar a sincronização em nuvem, adicione o arquivo de credenciais da conta de serviço em:
```text
backend/firebase_key.json
```
*(Na ausência deste arquivo, o sistema utiliza automaticamente o armazenamento local em `backend/treinos_locais.jsonl`).*

### 6. Iniciar o Servidor da API
```bash
python main.py
```
O serviço ficará disponível em `http://127.0.0.1:8765`, aguardando requisições `POST /analisar_pose` e comandos de controle de sessão.

---

## 📱 Execução do Front-end (Mobile)

A aplicação Flutter suporta execução em emuladores, dispositivos físicos (Android/iOS) e ambientes Desktop.

### 1. Acessar o Diretório Mobile
```bash
cd mobile
```

### 2. Instalar Dependências
```bash
flutter pub get
```

### 3. Executar em Modo de Desenvolvimento
Conecte o dispositivo móvel com a depuração USB habilitada (ou inicie um emulador) e execute:
```bash
flutter run
```

> 💡 **Notas de Conexão:**
> * Em **Linux Desktop**, a aplicação inicializa o motor Python em segundo plano automaticamente caso a API local não esteja ativa.
> * Em **dispositivos móveis físicos**, certifique-se de que o smartphone e o computador estejam na mesma rede local e configure o endereço da API nas **Configurações** do aplicativo com o IP do host (ex.: `http://192.168.1.X:8765`).

### 4. Gerar Pacote de Instalação (APK Android)
Para compilar o binário de produção para Android:
```bash
flutter build apk --release
```
O pacote final será gerado em `mobile/build/app/outputs/flutter-apk/app-release.apk`.

---

## 🔌 Conexão Direta via Cabo USB (ADB Reverse)

Em ambientes com redes Wi-Fi instáveis, isolamento de clientes (*AP Isolation*) ou *firewalls* restritivos, recomenda-se estabelecer o tunelamento direto via cabo USB utilizando **ADB Reverse**:

1. Habilite as **Opções do Desenvolvedor** e a **Depuração USB** no dispositivo Android.
2. Conecte o dispositivo ao computador via cabo USB e autorize a chave RSA exibida na tela.
3. No terminal do computador, execute:
   ```bash
   adb reverse tcp:8765 tcp:8765
   ```

O comando redireciona a porta `8765` do dispositivo móvel diretamente para a porta `8765` do computador pelo barramento USB. Dessa forma, o aplicativo se comunica com a API Python por meio do endereço padrão (`http://127.0.0.1:8765`), assegurando **latência mínima e independência de rede externa**.

---

## ⚡ Guia de Implantação Rápida (Ambiente Limpo — Windows/Linux)

Procedimento resumido para configurar e iniciar o Back-end em uma nova estação de trabalho (requisito mínimo: **Python 3.10+**):

### 1. Obter o Código-Fonte
Clone o repositório ou extraia o pacote compactado do projeto:
```bash
git clone https://github.com/<usuario>/iafit_projeto.git
cd iafit_projeto
```

### 2. Acessar o Diretório do Back-end
```bash
cd backend
```

### 3. Criar o Ambiente Virtual Isolado
```bash
python -m venv venv
```

### 4. Ativar o Ambiente Virtual

* **Windows (Prompt de Comando / CMD):**
  ```cmd
  venv\Scripts\activate
  ```
* **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
* **Linux / macOS:**
  ```bash
  source venv/bin/activate
  ```

### 5. Instalar as Dependências
```bash
pip install -r requirements.txt
```

### 6. Iniciar o Servidor
```bash
python main.py
```
Ao exibir o endereço de escuta (`http://127.0.0.1:8765`), o motor matemático estará pronto para receber conexões do cliente mobile via `adb reverse tcp:8765 tcp:8765` ou rede local.

---

## 🧪 Pipeline de Quality Assurance (QA)

Para validar a precisão biomecânica de forma reprodutível, o repositório disponibiliza scripts automatizados de teste em lote:

* **Download do Dataset de Validação:**
  ```bash
  python backend/baixar_videos.py
  ```
* **Execução dos Testes em Lote:**
  ```bash
  python backend/testador_lote.py
  ```
Os relatórios consolidados de precisão, contagem de repetições e consistência postural são gerados automaticamente em `docs/relatorios_qa/`.
