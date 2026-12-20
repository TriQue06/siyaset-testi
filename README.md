# Siyasi Eksen Testi — veri ve editör

Türkiye şartlarına göre bir politik eksen testi. Kullanıcının görüşlerini eksenlerde gösterecek ve hangi partiye yakın olduğunu hesaplayacak.
Şu an projede yalnızca **veri dosyası** (`test.json`) ve onu düzenleyen **editör** (`editor.html`) var; test arayüzü sonra yazılacak.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `test.json` | Eksenler, sorular ve partiler — testin tek veri kaynağı |
| `editor.html` | `test.json`'u düzenleme arayüzü |
| `party_icons/` | Parti logoları (SVG) |

## Editörü açmak

- **Çift tıklayarak:** `editor.html`'i açın, "JSON Yükle" ile `test.json`'u seçin. (Logolar bu modda görünmeyebilir.)
- **Yerel sunucuyla:** proje klasöründe bir statik sunucu başlatıp (ör. `npx serve` ya da `python -m http.server 8080`) `editor.html`'i açın; `test.json` otomatik yüklenir.

Editör değişiklikleri tarayıcıda otomatik saklar, ama **kalıcı kayıt için "JSON İndir" ile indirip `test.json`'un üzerine yazın.**

## `test.json` biçimi

```json
{
  "version": 2,
  "axes": [
    { "id": "ekonomi", "name": "Ekonomi", "negative": "Devletçi / Sosyal devlet", "positive": "Serbest piyasa",
      "group": "ideoloji", "weight": 1 }
  ],
  "questions": [
    { "id": "q1", "text": "Enerji şirketleri kamulaştırılmalıdır.", "axis": "ekonomi", "weight": -2 }
  ],
  "parties": [
    { "id": "chp", "name": "CHP", "color": "#DE1F2F", "icon": "party_icons/chp_icon.svg", "estimated": false,
      "answers": { "q1": 1 } }
  ]
}
```

### Eksen (`axes`)
- `id`: benzersiz kimlik (küçük harf, Türkçe karakter yok). Sorular bu kimlikle eksene bağlanır.
- `negative` / `positive`: eksenin − ve + uçlarının adı.
- `group`: `ideoloji` (düşünce eksenleri) ya da `gundem` (Türkiye'ye özgü gündem eksenleri).
- `weight`: parti eşleşmesinde bu eksenin ağırlığı (1 = normal).

### Soru (`questions`)
- `axis`: sorunun ait olduğu eksenin `id`'si.
- `weight`: **işaret = yön, büyüklük = güç.** "Katılıyorum" cevabı puanı `weight` işaretinin gösterdiği uca çeker.
  - `-2` → katılan kişi eksenin **negatif** ucuna 2 kat güçle çekilir.
  - `1` → katılan kişi **pozitif** uca normal güçle çekilir.
  - Önerilen güçler: 1 (ılımlı ifade), 2 (belirgin), 3 (uç görüş). Her eksende iki yöne de soru olmalı.

### Parti (`parties`)
- `answers`: partinin sorulara cevabı; `-2` (kesinlikle katılmıyor) … `2` (kesinlikle katılıyor). Cevabı bilinmeyen soru yazılmaz, hesaba katılmaz.
- `estimated`: `true` ise cevaplar henüz doğrulanmamış demektir.

## Puan hesabı

Bir eksen için (kullanıcı ve partiler aynı formülle):

```
eksen puanı = Σ(cevap × weight) / Σ(2 × |weight|)     → −1 … +1
```

Yalnızca cevaplanan sorular sayılır. Parti eşleşmesi, eksen puanları arasındaki uzaklığın eksen `weight`'leriyle ağırlıklandırılmasıyla hesaplanacak.

## Soru yazarken (ör. ChatGPT ile)

Editördeki **"Toplu Soru Ekle"** düğmesi şu biçimleri kabul eder ve soruları listenin sonuna ekler:

```
ekonomi | -2 | Enerji, maden ve ulaşım gibi stratejik sektörler devlet elinde olmalıdır.
goc | 1 | Sığınmacıların ülkelerine dönüşü için takvim belirlenmelidir.
```

ya da JSON:

```json
[{ "axis": "ekonomi", "weight": -2, "text": "…" }]
```

Mevcut eksen kimlikleri: `ekonomi`, `din_devlet`, `degerler`, `otorite`, `kimlik`, `dis_politika`, `yonetim`,
`iktidar`, `kurt`, `goc`, `sistem`, `kemalizm`, `islam`, `kibris`.
