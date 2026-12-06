# LNX Stat sürümleri

LNX Stat'ın kurulum dosyaları: Windows kurulum sihirbazı ve Linux paketleri (`.deb`, `.tar.gz`). İndirmek için [Releases](https://github.com/LNX92/LNX-Stat-Releases/releases/latest) sayfasına gidin.

LNX Stat, SPSS kullananların tanıdığı düzende çalışan, Türkçe arayüzlü ücretsiz bir istatistik analiz uygulamasıdır. .NET veya başka bir çalışma zamanı kurmanız gerekmez; gerekenler pakettedir.

## Doğrulama

Her sürümde `SHA256SUMS.txt` dosyası vardır:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Bu depodaki "Build and release" iş akışıyla GitHub'da derlenen dosyalar için derleme kanıtı (artifact attestation) da kaydedilir:

```sh
gh attestation verify LnxStat-Setup-0.3.0.exe -R LNX92/LNX-Stat-Releases
```

## Windows SmartScreen

Kurulum dosyası henüz bir kod imzalama sertifikasıyla imzalı değildir. Bu yüzden Windows ilk açılışta "Windows kişisel bilgisayarınızı korudu" uyarısı gösterebilir. Dosyayı bu sayfadan indirdiyseniz **Ek bilgi › Yine de çalıştır** ile devam edebilirsiniz.
