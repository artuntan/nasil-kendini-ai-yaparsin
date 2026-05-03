# Doğrulama Testi

## Ne işe yarar?

Sıkıştırılmış about-me dosyan iyi mi, yoksa "kulaktan benziyor" mu? "Kulak benziyor" veri değil, varsayım. Bu test, dosyanın AI'ı sen-gibi-yazmaya ne kadar yaklaştırdığını sayısal olarak ölçer.

## Mantığı

Geçmişte yazdığın gerçek bir metni al. AI'a sadece dosyanı + başlığı ver. Yeniden yazmasını iste. Çıktıyı orijinalle yan yana koy. Benzerliği ölç.

| Skor | Anlam |
|------|-------|
| < %60 | Dosya zayıf — somut örnek eksik. Geri dön, iyileştir. |
| %60–%85 | Yolda. En düşük puanlı boyutu güçlendir. |
| %85+ | Çalışıyor. Yayına al. |
| %95+ | Aşırı sıkı. Sen değiştikçe AI eski seninle takılır — biraz esneklik bırak. |

## Adım adım

### 1. Üç örnek seç

Geçmişte yazdığın 3 metin seç. Çeşitlilik için:

- Biri kısa olsun (tweet veya kısa post — 100-300 kelime)
- Biri orta uzunlukta (LinkedIn post veya kısa blog — 500-800 kelime)
- Biri uzun olsun (newsletter veya makale — 1000+ kelime)

Her birinin yalnızca **başlığını** veya **konu özetini** bir yere not et. Tam metni ayrı dosyada sakla.

### 2. Yeniden yazdır

Boş bir Claude (veya ChatGPT) sohbeti aç. Sırayla:

1. `about-me.md` dosyanı yükle.
2. Şu prompt'u kullan:

```
Yüklediğim dosya, yazı tarzımı tanımlıyor. Önce baştan sona oku.

Sonra şu başlıkta bir metin yaz: "[BAŞLIK BURAYA]"

Hedef uzunluk: yaklaşık [SAYI] kelime.

Talimat:
- Sadece dosyaya bak, başka kaynak kullanma.
- Kendi yorumunu katma; sadece bana benzemeye çalış.
- Çıktıyı tek seferde tamamla, soru sorma.
```

AI'ın çıktısını kaydet. Üç örnek için tekrarla.

### 3. Yan yana karşılaştır

Her örnekte orijinal metni ve AI çıktısını yan yana aç (Notion, Google Docs iki sütun, vs.). Şu 5 boyutta puanla:

#### A. Ses tonu (0-20)
Cümleler aynı sıcaklıkta mı? Espri varsa aynı yerde mi? Ciddiyet derecesi tutuyor mu?

#### B. Kelime seçimi (0-20)
Senin sevdiğin kelimeler çıktıda var mı? Yasak listendeki kelimeler kaçmış mı?

#### C. Cümle uzunluğu ve ritim (0-20)
Sen kısa cümlelerle mi yazıyorsun, AI uzun mu kurmuş? Vurguları nereye koyuyor? Paragraf bölümleri sana benziyor mu?

#### D. Yapı ve akış (0-20)
Sen önce iddiayı mı koyup sonra örnek mi veriyorsun, yoksa hikayeyle mi başlıyorsun? AI bu yapıyı yakalamış mı?

#### E. Klişe yokluğu (0-20)
"Türkçe klişe filtresi"ndeki yasaklı kalıplar çıktıda görünüyor mu? Görünüyorsa puan kırıl.

**Toplam: 0-100. Bu senin benzerlik skorun.**

### 4. İterasyon

| Skor | Yapılacak |
|------|-----------|
| < %60 | `about-me.md`'yi aç. En düşük puanlı boyut hangisiyse, o kategoride 5-10 ek satır yaz. Spesifik örnek koy. Tekrar test et. |
| %60–%85 | İyileşiyor. En düşük skor aldığın boyutu bul, o satırları kalınlaştır. Tekrar test et. |
| %85+ | Çalışıyor. Yayına al, kullan. |
| %95+ | Aşırı sıkı. Kuralları yumuşat — örn. "her zaman" yerine "genellikle". |

### 5. Üç ayda bir tekrarla

Yazı zevkin değişir. Üç ayda bir bu testi yeni bir örnekle tekrarla. %85 altına düştüyse dosyayı güncelle.

---

## AI'a yaptırarak hızlandır

Karşılaştırmayı kendin yapmak istemiyorsan, AI'a yaptır. Şu prompt'u kullan:

```
Sana iki metin vereceğim. İlki gerçek bir insanın yazdığı orijinal. İkincisi, başka bir AI'ın aynı insanı taklit etmeye çalışırken yazdığı.

İkinci metnin birinci metne yakınlığını şu 5 boyutta puanla (her biri 0-20):
1. Ses tonu
2. Kelime seçimi
3. Cümle uzunluğu/ritim
4. Yapı/akış
5. Klişe yokluğu

Her boyut için spesifik kanıt göster (orijinalden ve kopyadan alıntı).

Toplam puanı ver. Hangi boyutta en zayıf olduğunu söyle. AI taklidini iyileştirmek için about-me dosyasına eklenebilecek 3 spesifik kuralı öner.

ORİJİNAL:
[buraya yapıştır]

AI KOPYASI:
[buraya yapıştır]
```

Bu sana hem skor hem iyileştirme önerileri verir. Önerileri değerlendir, faydalı olanları about-me'ye ekle.

---

## Sıkça yapılan hata

İlk turda %60 alıyor olman normal. Çoğu insan burada vazgeçer ve "AI beni anlamıyor" der. Vazgeçme — testin asıl amacı dosyanın eksiklerini sana göstermek. 3-4 tur gerek; her turda dosya somutlaşır.

%85'e ulaştığında, sıkıştırma fazından şüphe etme. Dosyan artık çalışıyor. Bütün AI'larda kullan, ekibinle paylaş, ghostwriter'a ver.
