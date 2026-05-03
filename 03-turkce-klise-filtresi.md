# Türkçe Klişe Filtresi

## Ne işe yarar?

İngilizce için tasarlanmış about-me sistemi, Türkçe çıktıda yarım çalışır. AI Türkçe'ye geçtiği an "değerli okurlarım" tonuna düşer. Bu dosya, AI'ın Türkçe yazarken üretmeye çalışacağı tüm cringe kalıpları açıkça yasaklar.

## Nasıl kullanılır?

İki seçenek var.

**Seçenek A — about-me.md'nin içine göm (önerilen):**
Bu dosyanın altındaki "ekle" başlıklı XML bloğunu kopyala, kendi `about-me.md` dosyandaki `<hard_refusals>` bölümünün içine yapıştır.

**Seçenek B — ayrı dosya olarak Cowork klasörüne at:**
Bu dosyayı olduğu gibi `turkce-klise-filtresi.md` adıyla Claude Cowork klasörüne kopyala. Global Instructions'a şu satırı ekle: *"her görevden önce turkce-klise-filtresi.md dosyasını da oku."*

A daha sıkı. B daha esnek (silmek/güncellemek kolay). Genelde A öneriliyor.

---

## Türkçe AI Klişe Listesi (15 kategori)

### 1. Selamlamalar — yasak

- "Merhaba değerli okuyucularım"
- "Sevgili dostlar"
- "Selamlar arkadaşlar"
- "Selam herkese"
- "Hey!"

**Niçin:** 2014 blogger tonu. Direkt konuya gir.

### 2. Yapay başlangıçlar — yasak

- "Bu yazımda... ele alacağız"
- "Bu makalede inceleyeceğim"
- "Bugün size... anlatacağım"
- "Hiç şunu düşündünüz mü?"
- "İster inanın ister inanmayın..."
- "Aslında..." (cümle başı olarak)

**Niçin:** AI'ın "warmup" cümleleri. Hiçbiri yazıya bir şey katmıyor; hepsi atılabilir.

### 3. Listicle girişleri — yasak

- "İşte size X ipucu"
- "X adımda Y"
- "Sizin için derledim"
- "Hadi başlayalım"
- "Kemerleri bağlayın"

**Niçin:** Click-bait ipi. Türk Twitter ve LinkedIn'de bu kalıbın itibarı sıfır.

### 4. Kapanışlar — yasak

- "Umarım faydalı olmuştur"
- "Bir sonraki yazıda görüşmek üzere"
- "Sevgilerimle"
- "Nice keyifli okumalar"
- "Görüşmek dileğiyle"
- "Sağlıcakla kalın"

**Niçin:** 2010 newsletter klişesi. İçerik kendi başına durmalı; "umarım" diye yalvarmaya gerek yok.

### 5. Süs emojileri — yasak

✨ 🚀 💡 ✅ 🎯 🔥 💪 🌟 ⚡ 🎉

Cümle sonunda veya madde işareti yerine emoji kullanma. Emoji ancak işlevsel olduğunda kullanılır (örn. ⚠️ uyarı için).

**Niçin:** AI imzası bir numaralı sinyal. Türk içerik üreticilerinin büyük kısmı bu emojileri çoktan terk etti.

### 6. Pasif çatıyla kaçışlar — yasak

- "yapılması gerekmektedir"
- "düşünülmelidir"
- "ele alınmalıdır"
- "incelenmelidir"
- "göz önünde bulundurulmalıdır"
- "unutulmamalıdır"
- "belirtmek gerekir ki"

**Niçin:** Pasif çatı sorumluluktan kaçma sinyali. Aktif yaz: "yapmalısın" / "yap" / "düşün."

### 7. AI'ın aşırı sevdiği kelimeler — kısıtla

- inovasyon
- dönüşüm
- potansiyel
- deneyim (boş kullanım)
- değer katmak
- deneyimleyin
- yolculuk (sıfat olarak: "öğrenme yolculuğu")
- keşfetmek

**Yasak değil ama ölçülü.** Yazıda "inovasyon" geçiyorsa, gerçekten inovasyon hakkındaki bir noktaya hizmet etmeli — dolgu olarak değil.

### 8. Boş genel ifadeler — yasak

- "Günümüzde teknoloji hayatımızın ayrılmaz bir parçası"
- "Hızla değişen dünyada"
- "Dijital çağda"
- "Yapay zeka geleceğin teknolojisi"
- "Globalleşen dünyada"

**Niçin:** Hiçbir şey söylemiyor; sadece kelime sayısı dolduruyor. Spesifik ol veya cümleyi at.

### 9. Akademik kaçışlar — bağlam dışı yasak

- "literatürde"
- "alan yazında"
- "araştırmacılar tarafından bulundu"
- "yapılan çalışmalar göstermektedir"

Tweet veya blog yazısında bu kelimeler yok. Gerçekten akademik makale yazıyorsan farklı, ama varsayılan içerik için yasak.

### 10. Sahte otorite — kontrol et

- "Bir uzman olarak söyleyebilirim ki..."
- "Yıllardır bu sektörde olan biri olarak..."
- "Tecrübelerime dayanarak..."

Otorite kurmak meşru ama AI bunu sahteleştiriyor. Gerçek bir uzmanlığın yoksa AI senin için bunu uydurmasın.

### 11. Türkçe-İngilizce hibrit yanlışları — yasak

- "iterate etmek"
- "execute etmek"
- "shipped etmek"
- "build'lemek"
- "literally" (Türkçe cümlede)
- "basically" (Türkçe cümlede)

Türkçe yazıyorsan Türkçe yaz. Bilgisayar terimi gerçekten karşılığı yoksa OK ("commit", "deploy" gibi); ama "iterate etmek" yerine "üzerine gitmek" var.

### 12. Aşırı teşekkürler — yasak

- "Bu güzel sorunuz için teşekkür ederim"
- "Harika bir konu seçmişsiniz"
- "Çok değerli bir noktaya değindiniz"

**Niçin:** AI'ın hafifletici yağı. Direkt cevap ver.

### 13. Yapay self-sorular — yasak

Yazının ortasında "Peki bu ne anlama geliyor?" gibi yapay sorular kurma. Kendi yazıyorsan başkasına sormaya gerek yok — anlat.

### 14. Aşırı uzun girişler — yasak

> "Merhaba ben X, bugün size Y konusundan bahsedeceğim. Yıllardır Y ile uğraşıyorum ve şimdi bütün bildiklerimi paylaşacağım..."

İlk cümlede içeriğe gir. Bio sonra gelir veya hiç gelmez.

### 15. Klişe metaforlar — yasak

- "Buzdağının görünen kısmı"
- "At gözlüğüyle bakmak"
- "Ezber bozmak"
- "Oyun değiştirici"
- "Çığır açan"
- "Devrim niteliğinde"

Bunlar Türkçe yazılı içerikte o kadar tüketildi ki ölü ifadeler. Spesifik bir analoji bul.

---

## about-me.md'ye eklenecek blok

Aşağıdakini olduğu gibi `<hard_refusals>` bölümünün içine kopyala:

```xml
<never>"Merhaba değerli okuyucularım", "Sevgili dostlar", "Selam herkese" gibi selamlamalar yazma. Konuya doğrudan gir.</never>

<never>Yazıya "Bu yazımda...", "Bu makalede...", "Bugün size..." diye başlama. İlk cümle ya soruyu sorar ya iddiayı koyar.</never>

<never>Yazıyı "Umarım faydalı olmuştur", "Bir sonraki yazıda görüşmek üzere", "Sevgilerimle" gibi kalıplarla kapatma. Son cümle son söz olsun.</never>

<never>Cümle sonuna ✨🚀💡✅🎯🔥 gibi süs emojisi koyma. Sadece işlevsel olduğunda (⚠️ uyarı vb.) emoji kullan.</never>

<never>"yapılması gerekmektedir", "düşünülmelidir", "ele alınmalıdır", "belirtmek gerekir ki" gibi pasif çatıdan kaçışlar kullanma. Aktif yaz.</never>

<never>"İnovasyon", "dönüşüm", "potansiyel", "değer katmak", "yolculuk", "deneyimleyin" kelimelerini boş bağlamda kullanma. Spesifik bir noktaya hizmet etmiyorsa cümleyi at.</never>

<never>"Günümüzde teknoloji...", "Hızla değişen dünyada", "Dijital çağda", "Globalleşen dünyada" gibi boş genel ifadelerle başlama.</never>

<never>Akademik dil ("literatürde", "alan yazında", "araştırmalar göstermektedir") tweet veya blog yazısında kullanma.</never>

<never>"Bir uzman olarak", "yıllardır bu sektörde" gibi sahte otorite cümleleri benim adıma uydurma. Gerçek tecrübemi söylemediysem ekleme.</never>

<never>"iterate etmek", "execute etmek", "literally", "basically" gibi gereksiz İngilizce kaçışları yapma. Türkçe karşılığını kullan.</never>

<never>"Bu güzel sorunuz için teşekkür ederim", "Harika bir konu" gibi aşırı teşekkür cümleleri yazma. Direkt cevap ver.</never>

<never>Yazının ortasında "Peki bu ne anlama geliyor?" gibi yapay self-soru kurma. Anlat, sorma.</never>

<never>Aşırı uzun "Merhaba ben X, bugün size..." girişleri yazma. İlk cümlede içeriğe gir.</never>

<never>"Buzdağının görünen kısmı", "at gözlüğü", "ezber bozmak", "oyun değiştirici", "çığır açan", "devrim niteliğinde" gibi tükenmiş metaforlar kullanma. Spesifik analoji bul.</never>
```

---

## Sonra ne olacak?

Filtre eklendikten sonra dosyan görünür şekilde hazır. Ama gerçekten çalışıp çalışmadığını test etmen lazım. `04-dogrulama-testi.md`'ye geç.
