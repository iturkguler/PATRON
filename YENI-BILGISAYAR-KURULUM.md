# YENİ BİLGİSAYAR KURULUM — UYAP Geçidi Taşınma Talimatı

KURALLAR:
- Proje yolu: C:\PATRON\Claude\uyap-agent
- Playwright tarayıcıları MUTLAKA C:\pw-browsers'a kurulacak (Türkçe profil yolu sorununu önler).
- Eski bilgisayardaki geçit DURDURULDU; çakışma yok, rahat kur.

ADIM 1 — Node.js:

    node --version

Çıkmazsa kur:

    winget install OpenJS.NodeJS.LTS

(sonra YENİ PowerShell aç, tekrar doğrula)

ADIM 2 — Bağımlılıklar + tarayıcı:

    cd C:\PATRON\Claude\uyap-agent
    npm install
    [System.Environment]::SetEnvironmentVariable('PLAYWRIGHT_BROWSERS_PATH','C:\pw-browsers','User')
    $env:PLAYWRIGHT_BROWSERS_PATH='C:\pw-browsers'
    npx playwright install chromium

ADIM 3 — e-imza altyapısı (insana sor):

Kullanıcıya sor: "SafeNet Authentication Client ve Adalet E-imza uygulaması kurulu mu?
E-imza token takılı mı?" Değilse kurmasını/takmasını iste.

Doğrula:

    Test-NetConnection 127.0.0.1 -Port 5975

(TcpTestSucceeded True olmalı)

ADIM 4 — Gizli bilgileri YENİDEN üret (eski .dat'lar bu makinede ÇALIŞMAZ - DPAPI):

    Remove-Item C:\PATRON\Claude\uyap-agent\eimza-kod.dat,C:\PATRON\Claude\uyap-agent\le-token.dat -ErrorAction SilentlyContinue
    powershell -ExecutionPolicy Bypass -File C:\PATRON\Claude\uyap-agent\store-eimza-kod.ps1

-> kullanıcı e-imza PIN/erişim kodunu girer (ekranda görünmez)

    powershell -ExecutionPolicy Bypass -File C:\PATRON\Claude\uyap-agent\store-le-token.ps1

-> kullanıcı avukat.legalenerji.com -> Eklentiler -> "Yeni API Anahtarı" alıp girer

ADIM 5 — Elle test:

1. pencere:

    powershell -ExecutionPolicy Bypass -File C:\PATRON\Claude\uyap-agent\run-tool.ps1

2. pencere:

    Invoke-RestMethod http://127.0.0.1:17171/durum

(bagli:True olmalı) Olunca 1. pencereyi Ctrl+C ile kapat.

ADIM 6 — Otomatik başlatma (Zamanlanmış Görev) — tek seferde çalıştır:

    $taskName='LegalEnerji-UYAP-Gateway'
    $script='C:\PATRON\Claude\uyap-agent\run-tool.ps1'
    $user="$env:USERDOMAIN\$env:USERNAME"
    $action=New-ScheduledTaskAction -Execute 'powershell.exe' -Argument "-ExecutionPolicy Bypass -NoProfile -WindowStyle Hidden -File `"$script`""
    $t1=New-ScheduledTaskTrigger -AtLogOn -User $user
    $t2=New-ScheduledTaskTrigger -Once -At (Get-Date).AddMinutes(2) -RepetitionInterval (New-TimeSpan -Minutes 5) -RepetitionDuration (New-TimeSpan -Days 3650)
    $principal=New-ScheduledTaskPrincipal -UserId $user -LogonType Interactive -RunLevel Limited
    $settings=New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -MultipleInstances IgnoreNew -ExecutionTimeLimit ([TimeSpan]::Zero) -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1)
    Register-ScheduledTask -TaskName $taskName -Action $action -Trigger @($t1,$t2) -Principal $principal -Settings $settings -Description 'UYAP Baglanti Araci gecidi' -Force
    Start-ScheduledTask -TaskName $taskName

ADIM 7 — Doğrula (~2-3 dk sonra):

    Invoke-RestMethod http://127.0.0.1:17171/durum

(bagli:True) Çalışınca kullanıcıya "geçit kuruldu ve UYAP'a bağlandı" de.

YENİDEN BAŞLATMA gerekirse (zombi oturum birikmesini önler, düz Stop/Start KULLANMA):

    powershell -ExecutionPolicy Bypass -File C:\PATRON\Claude\uyap-agent\restart-tool.ps1
