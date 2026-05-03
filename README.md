# türkçe-ai-tarz

Yazı tarzını AI'a 4 dosyalık kit ile öğretme rehberi. Türkçe içerik üretenler için adapte edildi.

## Nedir?

ChatGPT'ye, Claude'a, Gemini'a "ben gibi yaz" diye 100 prompt yazıp sonuçtan memnun olmadıysan: sorun prompt değil. Senin yazı zevkin tek bir text dosyasına sığar — bir kez yazarsan, her AI seni gibi yazmaya başlar.

Bu sistem [Ruben Hassid](https://x.com/rubenhassid)'in [I am just a text file](https://ruben.substack.com/p/i-am-just-a-text-file) makalesine dayanıyor. Buradaki dosyalar, sistemi Türkçe içerik üretenler için adapte edilmiş hâli. Orijinalde olmayan iki katman daha eklendi:

- **Türkçe AI klişe filtresi** — `03-turkce-klise-filtresi.md`
- **Doğrulama testi prosedürü** — `04-dogrulama-testi.md`

## 4 Adım

| # | Adım | Süre | Dosya |
|---|------|------|-------|
| 1 | Röportaj — AI sana 100 soru sorar | ~90 dk | `01-roportajci.md` |
| 2 | Sıkıştırma — 20K kelime → 4K token | ~10 dk | `02-sikistirici.md` |
| 3 | Türkçe filtre ekle — klişeleri yasakla | ~5 dk | `03-turkce-klise-filtresi.md` |
| 4 | Doğrula — %85 benzerliğe ulaş | 30 dk × n | `04-dogrulama-testi.md` |

Her dosyanın başında nasıl kullanılacağı yazıyor. Sırayla aç, oku, uygula.

## Neye ihtiyacın olacak

- **Claude.ai Pro hesap** ($20/ay) — Opus 4.7 + Extended Thinking için. Ücretsiz hesap da çalışır ama yavaş ve sınırlı.
- **Telefonun Türkçe diktasyonu** — klavye yerine sesle cevap vermek için. iPhone ve Android'de yerleşik.
- **Bir text editör** — VS Code, Notepad++, Obsidian, ne kullanıyorsan. Markdown dosyaları için.
- **2 saat ilk kurulum** + her doğrulama turu için ~30 dk.

## Çıktın

`about-me.md` adında, ~4.000 token'lık tek dosya. Bu dosyayı:

- **Claude Cowork** klasörüne attığında → her görevde önce okur.
- **ChatGPT Custom Instructions**'a yapıştırdığında → her sohbette aktif.
- **Gemini Gems**'e yüklediğinde → Gem aktifken devrede.
- Ekibinle paylaştığında → herkes senin tonunda yazabilir.

Dosya marka ürünü değil. Yaz, taşı, kopyala, paylaş.

## Atıf

Sistemin omurgası ve röportaj/sıkıştırma promptlarının özgün hâli **Ruben Hassid**'e ait. Türkçe klişe filtresi ve doğrulama testi prosedürü bu repoya özel.

## Lisans

MIT. Kullan, değiştir, paylaş, satma. Atıf zorunlu değil ama beklenir.
