# KasBiz
Offline Business Management App

      - name: Set Android compile SDK 36
        working-directory: kasbiz
        run: |
          python3 - <<'PY'
          from pathlib import Path

          kts = Path("android/app/build.gradle.kts")
          groovy = Path("android/app/build.gradle")

          if kts.exists():
              p = kts
              old = "compileSdk = flutter.compileSdkVersion"
              new = "compileSdk = 36"
          elif groovy.exists():
              p = groovy
              old = "compileSdkVersion flutter.compileSdkVersion"
              new = "compileSdkVersion 36"
          else:
              raise SystemExit("Android app Gradle file not found")

          content = p.read_text()
          if old not in content:
              raise SystemExit("Could not find compile SDK setting")
          p.write_text(content.replace(old, new, 1))
          print("Android compile SDK set to 36")
          PY
