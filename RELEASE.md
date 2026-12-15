## NEXORA Globe 1.3.0 for Windows x64

Explore 25 destinations with a custom pilot. Follow seven workers, inspect their decisions in the Mind Sphere and hear a daily briefing from Boss Man. Scout collects team reviews for changes that you can approve or undo in replay.

### Install and try it
1. Choose **Exit NEXORA** in any previous version.
2. Download **NEXORA-Setup.exe** or extract **NEXORA-Globe-Portable.zip** completely and open NEXORA.exe. Keep the _internal folder beside it. These Windows builds are unsigned. SHA-256 checksums are attached.
3. Open **Money setup**, set a simulated budget and choose **Replay**. The bundled SPY archive covers selected sessions from December 2019 through October 2021. No broker is needed for local replay.
4. Open **Enter globe** and select **Place me**. Use WASD, drag to look and press F to fly. Ctrl+K opens Boss Man.

### Before connecting an account
The connected desk supports Alpaca SPY. Broker paper sends simulated orders to an external service. Live can place real orders and requires separate activation. Keep Live off while evaluating the app. Simulated results cannot predict future returns.

### Compatibility and verification
Tested on Windows with Edge. The globe requires WebGL 2. Windows speech uses installed voices. Optional Ollama and Claude require separate setup. Claude requests may use paid credits.

107 Python tests passed. Packaged checks covered local replay, crew replies, audio controls, navigation and rollback. External brokerage, paid AI calls and full installation on a clean machine remain unverified.

Home → Trading desk → **Start paper test** starts a continuing SPY session on Alpaca Paper using the saved simulation budget. Select Alpaca data and save paper credentials in Broker setup first. The button can send simulated orders externally. It never selects Live. Check Risk & orders after starting. Use Exit NEXORA to shut down the service. Review any outstanding orders separately with the broker.

Ask Boss Man “SPY chart”, “Training report” or “What has Vega learned?” The seven workers have local JSON memory for completed replays. Four strategy workers can switch between predefined variants or cash in private training. This never changes broker strategies or automatically promotes a rule to your replay.
