# Tricky Doors · Team Orin

Tricky Doors’ta bir odayı keşfetmek için nereye tıklayacağına, bir bulmacayı çözmek için de hangi hamleyi yapacağına karar vermen gerekir. Bu BLG 521E projesinde aynı kararları farklı yapay zekâ modellerine ve arama algoritmalarına verebiliyoruz.

**Başlangıç dosyası `main.py`.** Steam’de açık olan oyunu bir modele bağlamak için `live` komutunu kullan. Program oyunun görüntüsünü alır, modele gönderir ve önerdiği hamleyi gösterir. `--apply` eklersen hamleyi oyunda uygular, ardından sonucu yeniden okur.

**Hazır olanlar** oyun bağlantısı, örnek modeller ve bulmaca çözücüleri. Öğrenilmiş model ağırlıkları depoda yok. Varsayılan iki model, ekibin dolduracağı şablonlar. İlk denemeyi oyunsuz örnekle yapabilirsin.

[Kurulum](#kurulum) · [İlk deneme](#ilk-deneme) · [Model bağlama](#model-bağlama) · [Girdiler ve çıktılar](#girdiler-ve-çıktılar) · [PDF rehberi](docs/Tricky_Doors_Model_Baglantisi.pdf)

## Kurulum

Windows’ta Git ve Python 3.10 veya üzerini kur. PowerShell’i açıp aşağıdaki komutları sırayla çalıştır. Steam yalnızca gerçek oyunla çalışırken gerekli.

```powershell
git clone https://github.com/frkngry/tricky-doors-team-orin.git
cd tricky-doors-team-orin
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
$env:PYTHONUTF8 = "1"
& $py -m pip install -r requirements.txt
```

Yeni bir terminal açtığında proje klasörüne dönüp `$py` ve `$env:PYTHONUTF8` satırlarını yeniden çalıştır. Kendi modelinin ek paketlerini aynı sanal ortama kur.

## İlk deneme

### 1. Oyun olmadan bağlantıyı dene

```powershell
& $py main.py live --mock --policy models.demo:decide
```

Terminalde `PREVIEW`, görüntü boyutu ve bir `tap` önerisi görürsün. Örnek model, simüle edilen odadaki ilk aday noktayı seçer. Gerçek oyunda karar vermez. Simülasyonun görüntüsü 1600 × 900’dür.

### 2. Steam’de açık olan sahneyi oku

Tricky Doors’u aç, istediğin bölüme gir ve Steam katmanını kapat. **Tam ekranda oynayabilirsin.** Oyun penceresi görünür olmalı. Başka bir pencere görüntüyü kapatmamalı.

```powershell
& $py main.py live --episode 1
```

Program oyunu öne getirir, fareyle hamle yapmaz. 1920 × 1080 tam ekranda şu satırı görmelisin.

```text
BGR: (1080, 1920, 3) size: [1920, 1080]
```

`abstain` görürsen bağlantı kurulmuş, ancak hiçbir model hamle önermemiştir. Şablonları doldurmadan önce bu beklenen sonuçtur. `--episode 1` yalnızca kayda bölüm numarasını yazar. Bölümü açmaz veya baştan başlatmaz.

## Model bağlama

### 1. Bir karar fonksiyonu yaz

Aşağıdaki örneği `models/benim.py` adıyla kaydet. Örnek, ilk aday noktayı yalnızca simülasyonda seçer. Gerçek oyunda kullanmak için bu seçim kuralını kendi modelinle değiştir.

```python
def decide(obs, bgr):
    if not obs["simulated"] or not obs["candidates"]:
        return None
    x, y = obs["candidates"][0]
    return {"id": obs["id"], "op": "tap", "xy": [x, y]}
```

Ağırlıklarını modül yüklenirken bir kez oku. `decide` her turda yeniden çağrılır. Modelin fareyi kullanmasına veya oyundan görüntü almasına gerek yok.

| Modelin ne yapıyor? | Nereden başlamalısın? |
|---|---|
| Olası tıklama noktalarını sıralıyor | [ranker.py](models/ranker.py) dosyasını kopyala. `score(obs, rgb)` içinde her aday için aynı sırada bir sayısal puan döndür. En yüksek puanlı aday seçilir. |
| Işık bulmacasının tahtasını tanıyor | [lights.py](models/lights.py) dosyasını kopyala. `locate(obs, bgr)` içinde `((x, y, genişlik, yükseklik), satır, sütun)` döndür. Program hücreleri okur, çözücüyü çağırır ve ilk hamleyi seçer. |
| Hedefi doğrudan buluyor | `decide` içinde hedefin merkezini hesaplayıp `tap` döndür. Noktanın adaylar arasında olması gerekmez. |

### 2. Önce tek başına dene

```powershell
& $py main.py live --mock --policy models.benim:decide
& $py main.py live --episode 1 --policy models.benim:decide
```

`models.benim` dosyanın Python modül adı, `decide` çağrılacak fonksiyondur. Modelin gerçek bir sahne için doğru noktayı önerdiğini gördüğünde tek hamle uygula.

```powershell
& $py main.py live --episode 1 --policy models.benim:decide --apply --steps 1 --split train
```

### 3. Takımın model listesine ekle

[models/__init__.py](models/__init__.py) içindeki `POLICIES` listesine `"models.benim:decide"` ekle. Belirli bir bulmacayı tanıyan modelleri önce, genel keşif modelini en sona koy. Her turda ilk karar veren model seçilir. Sahne kapsamın dışındaysa `None` döndür.

`--policy` yazmazsan takım listesi kullanılır. Bir veya daha fazla `--policy` yazarsan yalnızca belirttiğin modeller sırayla çağrılır. Önizleme ve uygulama aynı sırayı izler.

## Girdiler ve çıktılar

### Model ne görür?

`decide(obs, bgr)` aynı ana ait bir görüntü ve bir gözlem sözlüğü alır. **Görüntü küçültülmez.** Boyutu monitörün ayarından değil, oyunun çizildiği pencere alanından alınır.

| Girdi | Anlamı |
|---|---|
| `bgr` | NumPy uint8 dizisi. Boyut sırası yükseklik, genişlik, 3 renk kanalıdır. Pikseli `bgr[y, x]` ile oku. RGB için `bgr[:, :, ::-1].copy()` kullan. |
| `obs["size"]` | `[genişlik, yükseklik]`. 1920 × 1080 tam ekranda `[1920, 1080]`. |
| `obs["id"]` | Oturum ve adım kimliği. Döndürdüğün karara aynen kopyala. |
| `candidates`, `candidates_uv` | Aynı aday noktaların piksel ve 0–1 aralığındaki koordinatları. Hepsinin tıklanabilir olduğu garanti edilmez. |
| `inventory`, `scene` | Tahmini eşya yuvaları ve sahnenin görsel özeti. Eşyalara oturum içinde kimlik verilir. |
| `previous` | İlk turda `None`. Sonraki turlarda önceki model, hamle ve değişen piksellerin oranı. |
| `version`, `episode`, `split`, `simulated` | Arayüz sürümü 2, bölüm, veri grubu ve simülasyon bilgisi. |

### Model ne döndürür?

Aşağıdaki örneklerde `k = obs["id"]`. Bir turda yalnızca bir seçeneği döndür.

| Çıktı | Sonuç |
|---|---|
| `{"id": k, "op": "tap", "xy": [x, y]}` | Noktaya bir kez tıklar. |
| `{"id": k, "op": "drag", "xy": [x, y], "to": [a, b]}` | İlk noktadan ikinciye sürükler. |
| `{"id": k, "op": "wait"}` | Sırayı kullanır, yeni görüntüyü bekler. |
| `None` | Sırayı sonraki modele verir. Tüm modeller pas geçerse oturum biter. |
| `{"id": k, "op": "stop"}` | Oturumu bitirir. |

**Koordinatları görüntü üzerinde seç.** Sol üst köşe `(0, 0)`, sağ alt köşe `(W-1, H-1)`. Değerler Python `int` olmalı. 1920 × 1080 görüntüde merkez `(960, 540)`. Pencerenin masaüstündeki konumunu ekleme. Model görüntüyü kendi içinde küçültüyor veya kırpıyorsa tahminini orijinal görüntüye geri taşı.

```python
from bridge.schema import pixels

# Modelin 0–1 aralığında verdiği konumu piksele çevir.
xy = pixels(0.5, 0.5, obs["size"])
```

Eski modelinde 1600 × 900 sabitleri varsa bunları `W, H = obs["size"]` ile değiştir. [Yerleşim dosyasındaki](bridge/layout.json) ölçüler 1600 × 900 referansına göredir. Program envanter ve engellenen bölgeleri pencereye göre ölçekler. Farklı en-boy oranlarında yerleşimi ve şablonları yeniden kontrol et.

## Kayıtları nasıl okurum?

Her oturum `data/live/` altında ayrı bir JSONL dosyası oluşturur. Simülasyon kayıtları `mock/` altındadır. Her satır bir olaydır.

- `observation` modelin aldığı gözlemdir. Görüntüyü de kaydetmek için `--frames` ekle. PNG dosyasının yolu `observation.frame` alanına yazılır.
- Önizlemede `proposal` önerilen hamledir. `decision` yalnızca bekleme veya durma kararıdır.
- Uygulamada `decision` seçilen hamledir. Sonraki gözlemin `previous.action.id` değeriyle eşleştir. Sonucu olmayan hamleleri eğitimden çıkar.

`--split train` ve `--split eval` için bölüm numarası ve `--apply` gerekir. `probe` deneme etiketidir. **Fare kullanımını belirleyen seçenek `--apply`dır.** Acil durdurma için Ctrl+C kullan. Odağı veya pencere boyutunu değiştirirsen oturumu yeniden başlat.

## Hazır yöntemler ve testler

| Klasör | Görevi |
|---|---|
| `models/` | Takımın karar fonksiyonları ve çağrı sırası |
| `bridge/`, `interface/` | Oyun bağlantısı, hamle denetimi ve kayıt |
| `perception/` | Sahne, envanter ve bulmaca tahtası okuma |
| `solvers/` | Kaydırmalı bulmaca, boru, ışık, labirent, Hanoi, şifre ve sekiz vezir algoritmaları |
| `agent/`, `vlm/` | Ayrı keşif ve otopilot sistemi, isteğe bağlı görsel dil modeli |
| `tests/`, `evaluation/` | Oyunsuz testler ve bölüm başarısının değerlendirilmesi |

```powershell
& $py -m unittest discover
& $py tests/test_solvers.py
& $py main.py solve lights "[[1]]"
& $py main.py --help
```

İlk iki komut toplam 20 testi çalıştırır. Üçüncü komut tek hücreli bulmacanın çözümü olarak `[(0, 0)]` döndürür. Bir çözücünün bulunması, oyundaki tahtanın otomatik tanındığı anlamına gelmez.

**Otopilot ayrı çalışır.** `main.py autopilot` kendi ajanını ve 1600 × 900 yerleşimini kullanır. `--apply` beklemeden oyunu kontrol eder. Takım modelleri ve orijinal çözünürlük için `main.py live` kullan.

Steam’de 1. bölüm *Locked Apartment* geliştirme için kullanıldı. Bölüm tamamlanmadı. Envanterde yedi yuva varsayımı ve açılır pencere şablonları kalibrasyon bekliyor. Başarıyı farklı test bölümlerinde oyunun gösterdiği tamamlanma yüzdeleriyle ölç. Görüntü değişimi ilerleme puanı değildir.

Katkı göndermek için kendi dalında modelini ve testini ekleyip bir pull request aç. Model ağırlıklarını, API anahtarlarını ve oyun kayıtlarını depoya ekleme.
