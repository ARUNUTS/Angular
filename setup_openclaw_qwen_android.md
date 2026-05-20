# Setup OpenClaw with Qwen API on Android (Oppo)

This guide will walk you through setting up OpenClaw on your Android Oppo mobile device and configuring it with a Qwen API key. Please note that I cannot physically interact with your device or create accounts for you, so follow these step-by-step instructions.

## Step 1: Install OpenClaw on Android

You have two main options to install OpenClaw on your Android device based on the open-source community implementations (e.g., AidanPark's openclaw-android):

### Option A: The Standalone App (Claw App)
A standalone Android app is available that bundles a terminal emulator and a WebView-based UI into a single APK. This does not require setting up a separate Termux environment.

1. On your Oppo phone, go to the GitHub repository: `https://github.com/AidanPark/openclaw-android/releases`
2. Download the latest APK file.
3. Install the APK (you may need to allow "Install from unknown sources" in your Android settings).
4. Open the app and follow the built-in one-tap setup to configure the OpenClaw Gateway directly.

### Option B: The Termux Installation (CLI approach)
If you prefer running it via a terminal, you can install OpenClaw inside Termux using a specialized script that does not require a full Linux `proot` installation.

1. **Install Termux:** Download and install Termux from **F-Droid** (the Google Play version is discontinued).
2. **Initial Setup:** Open Termux and run:
   ```bash
   pkg update -y && pkg install -y curl
   ```
3. **Install OpenClaw:** Paste the following command:
   ```bash
   curl -sL myopenclawhub.com/install | bash && source ~/.bashrc
   ```
4. **Onboard:** Run `openclaw onboard` and follow the instructions.
5. **Start Gateway:** Run `openclaw gateway` in a new Termux session.

## Step 2: Obtain a Qwen API Key

To use the Qwen model for free, you can acquire an API key from various providers:

### Option A: Alibaba Cloud (90 Days Free)
1. Go to the **Alibaba Cloud** website and create an account.
2. Navigate to the Model Studio.
3. They often offer a free trial or free tier (e.g., free access for 90 days for certain models) to generate an API key.

### Option B: Puter.js
1. You can access the Qwen models for free via **Puter.js** (`https://developer.puter.com/`).
2. Follow their tutorials on how to interact with their Qwen integration without strict rate limits or traditional API keys.

### Option C: Third-Party API Platforms (OpenRouter / Fireworks AI)
1. Go to platforms like **OpenRouter** (`openrouter.ai`) or **Fireworks AI** (`fireworks.ai`).
2. Create an account.
3. Generate an API key. While these platforms charge for usage, they often provide free credits upon signup or offer free tiers for smaller/older open-source models.

## Step 3: Configure OpenClaw

Once you have your OpenClaw Gateway running (either via the App or Termux) and your API key:

1. Access the OpenClaw dashboard or settings (in the App, use the built-in dashboard UI; for Termux, access the local dashboard port).
2. Look for the AI Provider configuration.
3. Select "Custom Endpoint" or the specific provider (like OpenRouter).
4. Enter your chosen **API Key**.
5. Set the model name to the appropriate Qwen model (e.g., `qwen/qwen-turbo` or similar based on your provider).
6. Save your settings.

You can now use OpenClaw powered by Qwen on your Android device!
