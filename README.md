# AudioBridge

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D4?style=flat-square&logo=windows)](https://www.microsoft.com/windows)
[![Altyapı](https://img.shields.io/badge/.NET%20Framework-4.x%20(Yerleşik)-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)
[![Ses API](https://img.shields.io/badge/Ses-WASAPI%20Loopback-00b894?style=flat-square)](#nasil-calisir)
[![Bağımlılık](https://img.shields.io/badge/Ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-S%C4%B1f%C4%B1r%20Harici%20DLL-success?style=flat-square)](#gereksinimler)
[![Kaynak](https://img.shields.io/badge/Geli%C5%9Ftirildi-%C3%9C%20Toolbox-00d2d3?style=flat-square)](https://github.com/obteknoloji/u-toolbox)
[![Lisans: GPL v3](https://img.shields.io/badge/Lisans-GPLv3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/gpl-3.0)
[![English](https://img.shields.io/badge/Language-Read%20in%20English-e74c3c?style=flat-square)](README.en.md)

**AudioBridge**, Windows sistem sesini varsayılan çıkış aygıtından alıp aynı anda bir veya birden fazla ikincil ses çıkışına gerçek zamanlı olarak kopyalayan hafif, tek dosyalık bir C# komut satırı (CLI) aracıdır. Doğrudan yerel **WASAPI Loopback** ve **COM Interop** kullanır; NAudio veya sanal ses kablosu (VB-Cable) gibi **hiçbir harici bağımlılığa ihtiyaç duymaz**.

İlk olarak [**Ü Toolbox**](https://github.com/obteknoloji/u-toolbox) uygulamasının çoklu ses çıkışı motoru olarak geliştirilen AudioBridge, Windows'un yerleşik C# derleyicisi (`csc.exe`) ile yaklaşık **18 KB** boyutunda bağımsız bir `.exe` dosyasına derlenir.

---

## Öne Çıkan Özellikler

- **Sıfır Harici Bağımlılık:** Doğrudan Windows Core Audio COM arayüzlerini (`IMMDeviceEnumerator`, `IAudioClient`, `IAudioCaptureClient`, `IAudioRenderClient`, `IAudioEndpointVolume`) kullanan saf C# mimarisi.
- **Düşük Gecikmeli Çoklu Ses Yayını:** `AUDCLNT_STREAMFLAGS_LOOPBACK` ile sistem sesini yakalayıp kulaklık, hoparlör, HDMI/DisplayPort monitör veya USB ses aygıtlarına eşzamanlı aktarır.
- **Donanım Tabanlı Cihaz Bilgisi:** `PKEY_AudioEndpoint_FormFactor` ve `PKEY_DeviceInterface_FriendlyName` özelliklerini doğrudan Windows'tan okuyarak cihazların doğru ikon/kategoriyle tanınmasını sağlar.
- **Bağımsız Ses Seviyesi & Sessize Alma:** Donanım ses seviyesini (`IAudioEndpointVolume`) yönetir; desteklenmeyen cihazlarda güvenli PCM ölçeklendirmeye geçerek çift sönümleme (double-attenuation) sorununu önler.
- **Canlı Etkileşimli Kontrol (`stdin`):** Electron, Node.js, Python veya PowerShell gibi üst uygulamalardan yayın sırasında ses seviyesini, sessize alma durumunu veya durdurma komutunu anlık iletebilirsiniz.
- **Yerleşik Güvenlik Korumaları:**
  - **Geri besleme (feedback) engeli:** Varsayılan yakalama aygıtı hedef olarak verilirse otomatik atlanır.
  - **Mükerrer hedef filtresi:** Aynı cihaza çift akış açılmasını büyük/küçük harf duyarsız `HashSet` ile engeller.
  - **Yetim süreç (orphan process) koruması:** `stdin` kapandığında (ör. üst uygulama çöktüğünde) arka planda takılı kalmadan temizce kapanır.
  - **Format & buffer güvenliği:** Hem 32-bit float hem 16-bit PCM formatlarını `GetBufferSize()` sınır kontrolü ve `volatile` thread-safe alanlarla destekler.
- **Yerleşik Test Sesi:** Herhangi bir çıkışta 700 ms uzunluğunda kısa bir test tonu çalarak bağlantıyı doğrulamanızı sağlar.

---

## Gereksinimler

- **İşletim Sistemi:** Windows 10 veya Windows 11 (x64)
- **Çalışma Zamanı:** .NET Framework 4.x (Windows 10/11'de yerleşik gelir)
- **Derleyici (kaynak koddan derlemek için):** Yerleşik `csc.exe` (Visual Studio kurulumu gerekmez)

---

## Kaynak Koddan Derleme

`AudioBridge.cs` dosyasının bulunduğu klasörde PowerShell açıp şu komutu çalıştırın:

```powershell
& "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe" `
  /nologo /platform:x64 /unsafe /optimize+ `
  /out:AudioBridge.exe AudioBridge.cs
```

### Derleyici Parametreleri

| Parametre | Açıklama |
| :--- | :--- |
| `/platform:x64` | 64-bit Windows hedefler |
| `/unsafe` | Hızlı işaretçi tabanlı PCM ses ölçekleme ve test tonu üretimini açar |
| `/optimize+` | Ses döngüsünde düşük CPU tüketimi için derleyici optimizasyonlarını açar |
| `/out:AudioBridge.exe` | Bağımsız çalıştırılabilir dosyayı oluşturur |

---

## CLI Kullanım Kılavuzu

```text
AudioBridge.exe --list
AudioBridge.exe --stream <hedef1> [hedef2 ...]
AudioBridge.exe --set-volume <hedef> <0-100>
AudioBridge.exe --set-mute <hedef> <0|1>
AudioBridge.exe --chime <hedef>
```

> `<hedef>` olarak `"default"`, tam Windows **Aygıt ID'si** (otomasyon/yazılım için önerilen, ör. `"{0.0.0.00000000}.{...}"`) veya büyük/küçük harf duyarsız **cihaz adı / parça eşleşmesi** verilebilir.

### 1. Aktif Ses Çıkış Aygıtlarını Listeleme (`--list`)

Aktif tüm çıkış aygıtlarını UTF-8 JSON olarak döndürür:

```powershell
.\AudioBridge.exe --list
```

**Örnek Çıktı:**

```json
[
  {
    "id": "{0.0.0.00000000}.{2c20fd65-f9a3-4e5d-a00b-ac92aec62e01}",
    "name": "LG ULTRAGEAR",
    "isDefault": false,
    "volume": 100,
    "isMuted": false,
    "formFactor": 9,
    "interfaceName": "NVIDIA High Definition Audio"
  },
  {
    "id": "{0.0.0.00000000}.{d8f46428-6b30-4a2a-b867-a75bf9fb1b81}",
    "name": "Studio USB Headset",
    "isDefault": true,
    "volume": 85,
    "isMuted": false,
    "formFactor": 5,
    "interfaceName": "USB Audio Device"
  }
]
```

#### Yaygın `formFactor` Değerleri (`EndpointFormFactor`)

| Değer | Windows Türü | Tipik Cihaz |
| :---: | :--- | :--- |
| `1` | `Speakers` | Masaüstü hoparlör |
| `2` | `LineLevel` | Hat çıkışı / AUX |
| `3` | `Headphones` | Kablolu / Bluetooth kulaklık |
| `4` | `Microphone` | Mikrofon dinleme / USB mikrofon |
| `5` | `Headset` | Oyuncu / USB / BT kulaklık (mikrofonlu) |
| `6` | `Handset` | El tipi / kulak içi |
| `7` | `UnknownDigitalPassthrough` | Dijital geçiş |
| `8` | `SPDIF` | Optik / dijital çıkış |
| `9` | `DigitalAudioDisplayDevice` | HDMI / DisplayPort monitör veya TV |
| `10` | `UnknownFormFactor` | Sınıflandırılmamış / genel çıkış |

---

### 2. Çoklu Ses Yayını Başlatma (`--stream`)

Sistemin **varsayılan ses çıkış aygıtını** loopback modunda yakalar ve sesi belirtilen tüm hedef cihazlara aktarır. **Cihaz adı** (boşluk içeriyorsa tırnak içinde), kısmi isim veya **tam Aygıt ID'si** kullanabilirsiniz:

```powershell
# Cihaz adıyla (manuel kullanım için en pratik)
.\AudioBridge.exe --stream "LG ULTRAGEAR"
.\AudioBridge.exe --stream "LG ULTRAGEAR" "ASUS VG27A"

# Tam Aygıt ID'si ile (script ve uygulamalar için en kesin)
.\AudioBridge.exe --stream "{0.0.0.00000000}.{device-id-1}" "{0.0.0.00000000}.{device-id-2}"
```

#### `stdout` Durum Mesajları

| Mesaj | Anlamı |
| :--- | :--- |
| `STATUS: RUNNING` | Yakalama ve hedef çıkışlar hazır; canlı yayın başladı |
| `STATUS: STOPPED` | Yayın temiz şekilde sonlandırıldı |
| `WARN_INIT_TARGET: ...` | Belirli bir hedef açılamadı, mükerrerdi veya varsayılan cihazla eşleşti |
| `FATAL_ERROR: ...` | Yakalama veya tüm hedefler başlatılamadı |

#### Canlı `stdin` Komutları (`--stream` çalışırken)

Satır sonu (`\n`) ile ayrılmış komutlar gönderilebilir:

| Komut | Örnek | Açıklama |
| :--- | :--- | :--- |
| `VOL <hedef> <0-100>` | `VOL default 75` veya `VOL LG ULTRAGEAR 50` | Hedef ses seviyesini ayarlar (`0–100%`) |
| `MUTE <hedef> <0\|1>` | `MUTE {0.0.0...} 1` veya `MUTE LG ULTRAGEAR 1` | Sessize alır (`1`) veya sesi açar (`0`) |
| `STOP` / `QUIT` | `STOP` | Yayını durdurur ve temizce çıkar |

> **Önemli Not:** Canlı `stdin` komutlarında boşluklu cihaz adlarını **tırnak içine almayın** (`VOL "LG ULTRAGEAR" 50` yerine `VOL LG ULTRAGEAR 50` yazın). AudioBridge her satırı ilk ve son boşluktan ayırır.

---

### 3. Tekil Ses Seviyesi Ayarı (`--set-volume`)

`"default"`, cihaz adı (boşluk varsa tırnaklı) veya Aygıt ID'si ile çalışır:

```powershell
.\AudioBridge.exe --set-volume default 60
.\AudioBridge.exe --set-volume "LG ULTRAGEAR" 40
.\AudioBridge.exe --set-volume "{0.0.0.00000000}.{device-id-1}" 75
```

Başarılıysa `OK_VOL`, hata varsa `ERROR_VOL: <mesaj>` döndürür.

---

### 4. Tekil Sessize Alma / Açma (`--set-mute`)

`"default"`, cihaz adı (boşluk varsa tırnaklı) veya Aygıt ID'si ile çalışır:

```powershell
.\AudioBridge.exe --set-mute default 1             # Varsayılanı sessize al
.\AudioBridge.exe --set-mute "LG ULTRAGEAR" 1      # İsimle sessize al
.\AudioBridge.exe --set-mute "LG ULTRAGEAR" 0      # İsimle sesi aç
```

Başarılıysa `OK_MUTE`, hata varsa `ERROR_MUTE: <mesaj>` döndürür.

---

### 5. Test Sesi Çalma (`--chime`)

Hedef ses çıkışında 700 ms uzunluğunda üç notalı kısa bir test tonu çalar (`"default"`, cihaz adı veya Aygıt ID'si desteklenir):

```powershell
.\AudioBridge.exe --chime "LG ULTRAGEAR"
.\AudioBridge.exe --chime "{0.0.0.00000000}.{device-id-1}"
```

Başarılıysa `CHIME_OK`, hata varsa `ERROR: <mesaj>` döndürür.

---

## Nasıl Çalışır?

1. **Aygıt Listeleme:** `MMDeviceEnumerator` (`BCDE0395-E52F-467C-8E3D-C4579291692E`) başlatılır ve aktif çıkışların (`eRender`, `DEVICE_STATE_ACTIVE`) `IPropertyStore` meta verileri (`FriendlyName`, `FormFactor`, `DeviceInterface_FriendlyName`) okunur.
2. **Loopback Yakalama:** Varsayılan çıkış aygıtında `IAudioClient` `AUDCLNT_STREAMFLAGS_LOOPBACK` bayrağıyla açılır ve `IAudioCaptureClient` alınır.
3. **Paylaşımlı Mod (Shared-Mode) Çıkışlar:** Her hedef cihaz `AUDCLNT_STREAMFLAGS_AUTOCONVERTPCM | AUDCLNT_STREAMFLAGS_SRC_DEFAULT_QUALITY` ile başlatılır (gerekirse standart shared mode'a düşer); böylece örnekleme hızı ve kanal dönüşümlerini Windows otomatik yönetir.
4. **Kopyalama & Kontrol Döngüsü:** Yakalanan paketler yaklaşık 5 ms aralıklarla okunur, sessiz paketler `AUDCLNT_BUFFERFLAGS_SILENT` ile atlanır, donanım ses kontrolü aktifken veri doğrudan `RtlMoveMemory` (`CopyMemory`) ile kopyalanır.

---

## Node.js / Electron Entegrasyon Örneği

```javascript
const { spawn, execFile } = require('child_process');

// Aygıtları listele
execFile('AudioBridge.exe', ['--list'], { windowsHide: true, encoding: 'utf8' }, (err, stdout) => {
  if (err) throw err;
  const devices = JSON.parse(stdout);
  console.log(devices);
});

// Canlı çoklu ses yayını başlat
const bridge = spawn('AudioBridge.exe', ['--stream', targetId1, targetId2], {
  windowsHide: true
});

bridge.stdout.on('data', (chunk) => {
  const line = chunk.toString().trim();
  if (line === 'STATUS: RUNNING') {
    console.log('Eşzamanlı ses yayını aktif!');
    // Sesi canlı ayarla
    bridge.stdin.write(`VOL ${targetId1} 80\n`);
  }
});

// Temizce durdur
// bridge.stdin.write('STOP\n');
```

---

## Bilinen Sınırlamalar

- **Saat Kayması (Uzun Oturumlar):** Farklı donanım saatlerine sahip cihazlar (ör. USB kulaklık + HDMI monitör) saatlerce kesintisiz çalışırsa yazılımsal resampler olmadığı için hafif zaman kayması oluşabilir; Windows buffer'ları çökmeden kendini toparlar.
- **Yayın Ortasında Cihaz Sökme:** Aktif yayın sırasında varsayılan çıkış aygıtı çıkarılır veya değiştirilirse yeni cihaza bağlanmak için yayının yeniden başlatılması gerekir.

---

## Kaynak & Lisans

AudioBridge, açık kaynaklı Windows 11 optimizasyon ve araç paketi olan [**Ü Toolbox**](https://github.com/obteknoloji/u-toolbox) için geliştirilmiştir.

Bu proje [**GNU General Public License v3.0 (GPLv3)**](LICENSE) ([tam metin](https://www.gnu.org/licenses/gpl-3.0)) altında lisanslanmıştır.

- AudioBridge'i **kullanmakta, incelemekte, değiştirmekte ve Pull Request ile katkıda bulunmakta** özgürsünüz.
- AudioBridge'in tamamını veya bir parçasını içeren her türev çalışma / yazılım **GPLv3 altında açık kaynak olarak yayınlanmak zorundadır** (kapalı kaynaklı/ticari dağıtıma izin verilmez).
