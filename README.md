# Ofisim

Ofisim, tek Node.js dosyasından kurulan **yerel 3D yapay zeka ofisidir**. 3D ofis, **Genel Müdür + 15 çalışan**, görev kuyruğu, canlı durum, yerel API ve kendi klasörlerinde rapor yazan çalışanlar içerir. Harici npm paketi yoktur; **Node.js 20+** yeterlidir.

Tek kurulum dosyası: **`ofisim.mjs`**. Uygulama kaynak dosyaları, `kur.mjs`, `giris.mjs`, `sunucu.mjs`, `lib/`, `public/`, `test`, `test-sahte` ve 15 çalışanın `CLAUDE.md` dosyaları bu dosyanın içine gömülüdür; base64 yalnızca kaynak dosyaların paketlenmesi içindir, saklı/gizli kod değildir.

## Gerekenler

- Node.js **20 veya üstü**.
- **Claude Code** ve Claude aboneliği. `claude` komutu PATH’te olmalı; giriş için terminalde `claude` çalıştırılır. Başka konum için `claudeYolu` kullanılabilir.
- Git sadece repo indirmek için; tek dosya kurulumu için ayrıca gerekli değildir.
- İsteğe bağlı **Codex**; `codex` komutu, `codex login`, `codexYolu` ve çalışan için `"motor":"codex"`.
- **Gemini otomatik kullanılmaz**; ayrı `gemini` CLI kurulursa dışarıda ikinci kontrol olarak kullanılabilir.

**API anahtarı eklenmez.** `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, `CLAUDE_AGENT_SDK_*`, `CLAUDE_CODE_*`, `CLAUDECODE`, `CLAUDE_PID` ve benzeri Claude Code iç değişkenleri alt süreçten temizlenir; `CLAUDE_CODE_OAUTH_TOKEN`, zaten varsa, Claude Code girişi için korunur. `CLAUDE_CODE_GIT_BASH_PATH` korunur. Codex kendi girişini kullanır; repoya key yazılmaz. `.env`, `secrets`, `key`, `.pem`, `.p12`, `.pfx`, `node_modules`, `.git`, `veri`, `raporlar` ve geçici test klasörleri repoya konmaz.

## Tek dosyadan kurulum

Komutları `&&` ile birleştirme; tek tek çalıştır.

```bash
node ofisim.mjs
```

Kurulum klasörü seçmek için:

```bash
node ofisim.mjs C:\yeni-klasor
```

Sadece dosyaları çıkarıp test etmek, sunucuyu başlatmamak için:

```bash
node ofisim.mjs C:\yeni-klasor --no-start
```

Kurulum çıktısı `C:\yeni-klasor\baslangic-ofisi` klasörüdür. `--no-start` ile sonra:

```bash
cd C:\yeni-klasor\baslangic-ofisi
```

```bash
npm test
```

```bash
npm start
```

**Windows PowerShell alternatifi:** `npm start` veya `npm test`, `C:\nodejs\npm.ps1` yüzünden `UnauthorizedAccess` / script execution policy hatası verirse ExecutionPolicy değiştirme; `.cmd` shim’ini kullan:

```powershell
cd C:\ofisim\baslangic-ofisi
npm.cmd test
```

```powershell
cd C:\ofisim\baslangic-ofisi
npm.cmd start
```

Komutu birleştirmek için `&&` kullanma. `npm` tamamen atlanabilir:

```powershell
cd C:\ofisim\baslangic-ofisi
node giris.mjs
```

Sadece testler için `node --test`. Hiçbir komut yönetici/administrator/sudo yetkisiyle çalıştırılmamalıdır.

3D ofis: **http://127.0.0.1:4800**

Varsayılan `host` `127.0.0.1`; `port` `4800`. Port doluysa `ofis.ayar.json` içinde `port` değiştirilir. `npm start` kapanmaz; ayrı terminal veya arka plan kullan. Hiçbir komut yönetici/administrator/sudo yetkisiyle çalıştırılmamalıdır.

## Ne yapar?

- **3D ofis:** kendi adlı çalışanlar, durum renkleri, canlı akış, tıklayıp görev verme, ekip odaları, **yatak hane**, mesai kuralları, oturma/kalkma/yürüme/yazma/uyuma pozları.
- **Genel Müdür:** her zaman **Claude**; otomatik hedefte görevi en çok **5 adıma** böler, çalışana görev verir, önceki raporu sonraki adıma aktarır; çalışan doğrudan seçilebilir.
- **Çalışanlar:** kendi `calisanlar/<id>/` klasöründe dosya okur/yazar; rapor `calisanlar/<id>/raporlar/...` klasörüne yazılır; görev kayıtları `veri/gorevler.json`.
- **Model:** `model` varsayılan **`sonnet`**; `haiku`, `opus` veya desteklenen Claude model adı kullanılabilir. `motor` varsayılan **`claude`**; **`codex`** opsiyonel. Genel Müdür Claude; Codex çalışanı Codex CLI kullanır ve kendi modeli/ayarları geçerlidir. `web:true` `WebSearch` + `WebFetch`, `web:false` internet yok.
- **Güvenlik:** çalışanlara **Bash komutu yok**; sadece `Read`, `Write`, `Edit`, `Glob`, `Grep` ve `web:true` ise `WebSearch`, `WebFetch`; kendi klasörü dışına yazamaz; soru soramaz; iş eksikse varsayım raporda belirtir; tek görev aynı anda çalışır.
- **YASAK korunur:** hiçbir şey yayınlama/paylaşma/mesaj/e-posta gönderme, ödeme/sipariş/para işi, mevcut dosya silme; gerekirse taslak + `onay gerekiyor`. `YASAK` silinmez/gevşetilmez.
- **Gizli bilgi:** API key, token, şifre, private key, kişisel gizli veri repoya koyulmaz; görev metnine/okunan dosyaya şifre, kart, kimlik bilgisi yazma; hassas dosyaları ofis klasörüne koyma; çıktıları kullanmadan önce incele.

## `ofis.ayar.json`

Kurulum `baslangic-ofisi/ofis.ayar.json` dosyasını çıkarır; istersen üzerine yazarsın.

```json
{
  "ofisAdi": "Zeka ofisim",
  "patron": "Patron",
  "port": 4800,
  "host": "127.0.0.1",
  "model": "sonnet",
  "mesai": { "baslangic": "09:00", "bitis": "18:00" },
  "claudeYolu": "claude",
  "codexYolu": "codex",
  "izinliAdresler": [],
  "calisanlar": [
    {
      "ad": "Araştırmacı",
      "rol": "Araştırmacı",
      "is": "Konuyu internette araştırır, güvenilir kaynaklardan kısa maddeli özet çıkarır.",
      "web": true,
      "ekip": "Araştırma",
      "motor": "claude"
    },
    {
      "ad": "Kodcu",
      "rol": "Yazılımcı",
      "is": "Küçük betik ve kod taslakları hazırlar; komut çalıştırmaz.",
      "web": false,
      "motor": "codex"
    }
  ]
}
```

`ad` ve `is` zorunlu; `id` addan üretilir; `Genel Müdür` rezerve; **1-15 çalışan**; `web:true` sadece internet gerekenlerde; `mesai` `HH:MM`; `null` mesai de mümkündür. Yeni çalışan eklemek için `ofis.ayar.json` ekleyip ofisi yeniden başlatmak yeterlidir. `CLAUDE.md` `İşin` kısmı zenginleştirilebilir; **`YASAK` silinmez**.

## Web girişi / login

`npm start` **`node giris.mjs`** ile ayrı login katmanını başlatır; iç uygulama sunucusu sadece `127.0.0.1`’de kalır. `sunucu.mjs`, `lib`, `izinliMi`, `temizOrtam`, `ajanArgs` ve `YASAK` korunur.

### Şifre yoksa direkt açılır

Varsayılan local kullanım `127.0.0.1:4800`. **`OFISIM_SIFRE` yazılmazsa ve `giris.ayar.json` içinde `sifreHash` yoksa direkt açılır; login sormaz.** `giris.ayar.json` otomatik üretilmez, plaintext şifre/token dosyaya yazılmaz. Localde şifre istememek için `OFISIM_LOGIN=false` kullanılabilir.

### Şifre yazılırsa şifre sorar

`npm start` öncesi environment ayarla:

```powershell
$env:OFISIM_KULLANICI='admin'
$env:OFISIM_SIFRE='kendi-uzun-sifren'
$env:OFISIM_LOGIN='true'
npm start
```

Bu komutlar repoya yazılmaz. `OFISIM_SIFRE` düz environment şifresidir; `giris.ayar.json` içindeki `sifreHash` daha temizidir. `OFISIM_LOGIN=true` şifre olmadan **hata verir**. `OFISIM_LOGIN=false` localde login’i kapatır; **public internet host ile public kullanım için `OFISIM_LOGIN=false` ile açılmaz**.

### `OFISIM_LOGIN=true / false`

- `OFISIM_LOGIN=true`: login açık; `OFISIM_SIFRE` veya `giris.ayar.json/sifreHash` zorunlu.
- `OFISIM_LOGIN=false`: localde login kapalı.
- `OFISIM_LOGIN` yazılmazsa: şifre yoksa kapalı, şifre varsa açık.
- `OFISIM_KULLANICI`: login kullanıcı adı, varsayılan `admin`.

### `giris.ayar.json`

`OFISIM_SIFRE` yerine `baslangic-ofisi/giris.ayar.json` kullanılabilir:

```json
{
  "kullanici": "admin",
  "sifreHash": "scrypt$...$..."
}
```

`sifreHash` `scrypt$salt$hash` biçimindedir. Düz şifre yazılmaz. `giris.ayar.json`, `.env`, secret dosyaları **repoya/paket payload’ına konmaz**. Dosya izinleri sıkı tutulur; Git’e eklenmez.

### Public internet

Public internet için **şifre zorunludur**. `OFISIM_HOST=0.0.0.0` veya public IP/host verirken `OFISIM_SIFRE` veya `giris.ayar.json/sifreHash` zorunludur; login’siz public host açılmaz. Varsayılan local `127.0.0.1`; public kullanım için `OFISIM_HOST` açıkça verilmelidir.

```powershell
$env:OFISIM_HOST='0.0.0.0'
$env:OFISIM_KULLANICI='admin'
$env:OFISIM_SIFRE='uzun-rastgele-sifre'
$env:OFISIM_LOGIN='true'
npm start
```

**Public internet ortamında şifre koymayan kullanıcılara açmayın.** HTTPS reverse proxy + güvenlik duvarı + rate limit + güçlü şifre kullanın; doğrudan `sunucu.mjs` dışarı açmayın. HTTPS reverse proxy arkasında `OFISIM_SECURE_COOKIE=1`, `OFISIM_TRUST_PROXY=1`; `SameSite=Strict`, `HttpOnly` session, login rate-limit korunur. `OFISIM_TRUST_PROXY=1` yalnızca güvenilir proxy arkasında kullanılır. Şifre public’e direkt GitHub’a/repoya/log’a yazılmaz.

## API

Ofis açıkken `http://127.0.0.1:4800`. **OpenAI-uyumlu `/v1/chat/completions` API değildir.** API anahtarı yok; varsayılan **sadece yerel**; `Origin`/`Host` kontrolü; başka sitelerden gelen istek reddedilir; `POST` `application/json`; gövde **64 KB** üstü 413; görev metni **20.000 karakter** üstü reddedilir; hatalı JSON 400; boş görev 400; bilinmeyen hedef 400; başarılı görev **201**.

### Görev gönder

`POST /api/gorev`

```json
{
  "metin": "Bu konuyu araştır ve kısa rapor hazırla.",
  "hedef": "otomatik"
}
```

`hedef`: `otomatik`, `genel-mudur`, veya çalışan `id`. `genel-mudur` `otomatik` gibi işlenir. `GET /api/durum` çalışan `id` listesini verir. Otomatik hedefte Genel Müdür planlar; doğrudan hedefte tek adım çalışana verilir.

PowerShell:

```powershell
Invoke-RestMethod -Method Post `
  -Uri 'http://127.0.0.1:4800/api/gorev' `
  -ContentType 'application/json' `
  -Body '{"metin":"Bu konuyu araştır ve kısa rapor hazırla.","hedef":"otomatik"}'
```

Windows `curl.exe`:

```cmd
curl.exe -X POST http://127.0.0.1:4800/api/gorev ^
  -H "Content-Type: application/json" ^
  -d "{\"metin\":\"Bu konuyu araştır ve kısa rapor hazırla.\",\"hedef\":\"otomatik\"}"
```

JavaScript / Node / tarayıcı local API:

```js
const r = await fetch('http://127.0.0.1:4800/api/gorev', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({
    metin: 'Bu konuyu araştır ve kısa rapor hazırla.',
    hedef: 'otomatik'
  })
});
if (!r.ok) throw new Error(await r.text());
const task = await r.json();
console.log(task.id);
```

### Durum / canlı akış / sonuç

```http
GET /api/durum
GET /api/akis
GET /api/gorev/<id>
GET /api/gorev/<id>/rapor/<adim-no>
```

`GET /api/durum`: ofis, mesai, `Genel Müdür` + çalışanlar, durumlar, son görevler, loglar, Claude Code durumu. `GET /api/akis`: SSE; `gorev`, `durum`, `log`. `GET /api/gorev/<id>`: görev. Rapor endpoint’i sadece çalışan klasöründeki ilgili `rapor.md`/`ofis-ozeti.md` dosyasını verir. `setInterval` yalnızca yerel SSE canlı mesajı içindir; sürekli dış istek yok. `spawn` yerel `node`/`claude`/`codex` içindir. `fetch` panel local `/api` içindir. Uygulama kendi başına zamanlanmış dış agent çalıştırmaz; görev gelince seçili model CLI çağrılır.

### Durdur

```http
POST /api/gorev/<id>/durdur
Content-Type: application/json

{}
```

### API kaynak kodu

API kaynak kodu `ofisim.mjs` içinde gömülüdür. Kurulumdan sonra `baslangic-ofisi/sunucu.mjs` çıkar; endpoint `POST /api/gorev` `sunucu.mjs`, görev kuyruğu `lib/gorevler.mjs`, model çağrısı `lib/motor.mjs`, kurallar `lib/kurallar.mjs`, ayar doğrulama `lib/ayar.mjs`. **Hiçbir API anahtarı koda/ repoya eklenmemiştir.**

## Güvenlik taraması

Tek dosya `git diff --cached --check`, `node --check`, `npm test`, `node ofisim.mjs ... --no-start`, payload decode + secret/binary/GIF/hidden-content scan ile kontrol edilir. `origin/main` sadece `ofisim.mjs`; `git status` temiz; `.gitignore` gerekmez. Bulunan **GIF yok**, **ikili dosya yok**, **API key/token/secret yok**, **saklı ek kod yok**, **açık kaynak olmayan dosya yok**, **sürekli dışarı istek yapan ajan tanımı yok**. `test-sahte/sahte-claude.mjs` ve `sahte-codex.mjs` testler için sahte CLI; dış servis çağırmaz. Three.js vendor `public/vendor/three.module.min.js`, `OrbitControls.js` **MIT**; `three.module.min.js` SPDX `MIT`. Uygulama paketi `"license":"MIT"`, `"private":true`; `private` npm yayınlamayı engeller, kaynak açık kaynak değildir anlamına gelmez. Kaynak uygulama `kendi-ofisini-kur` **MIT**. **Sır değerleri GitHub’a konmaz.**

## Donate

Bu projeyi beğendiysen ve sürdürülebilirliğe destek olmak istersen: [Donate / NOWPayments](https://nowpayments.io/donation/tapsin). Hiçbir API key, token, wallet secret key veya özel bilgi GitHub'a koyma.

## Lisans

MIT. Tam metin `LICENSE`. Three.js vendor dosyaları kendi MIT lisansını korur.

## Kaynak

Ofisim tek dosya `ofisim.mjs`, **kendi-ofisini-kur / baslangic-ofisi** kaynağından üretilmiştir. Orijinal kurulum talimatı `KURULUM-TALIMATI.md`; güvenlik `rehber/5-guvenlik.md`; model/Codex/Gemini `rehber/3-codex-ve-gemini.md`; orijinal README `C:\ofisim\README.md`. GitHub repo: `https://github.com/tapsin/ofisim`.
