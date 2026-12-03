# Katarina Art Studio desktop build

The Windows desktop app packages the same `index.html` drawing studio in Electron. The Windows GitHub Actions workflow builds an NSIS installer and a portable executable. The app runs from its packaged local copy and stores its browser data in Electron's per-user application data directory, separately from the website browser profile.
