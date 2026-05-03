# Prompt 2: Sıkıştırıcı

## Ne işe yarar?

Prompt 1'de oluşturduğun ~20.000 kelimelik ham arşivi, AI'a yüklenebilecek 2.000-4.000 token'lık sıkı bir `about-me.md` dosyasına dönüştürür. Bu dosya insan için değil; Claude/ChatGPT/Gemini için.

Süre: ~10 dakika.

## Nasıl kullanılır?

1. Prompt 1'i bitirdiğin sohbete dön. Sohbeti kapatmışsan da sorun değil — yeni bir sohbet aç, Prompt 1'in çıktısını ilk mesaj olarak yapıştır, ardından bu prompt'u koy.
2. Aşağıdaki prompt'un tamamını yapıştır.
3. AI sana XML yapısında, sıkı bir Türkçe dosya üretecek.
4. Çıktıyı al → bilgisayarında bir text dosyasına kaydet → adını `about-me.md` koy. **Uzantı `.md` olmalı**, `.txt` değil.

> **Not:** AI bazen 5.000 token tavanını aşmaya çalışır. Çıktı çok uzunsa "kısalt, sadece davranış değiştiren satırlar kalsın" diye geri gönder.

---

## PROMPT (kopyala ve yapıştır):

```
Sen bir Ses Derleyicisisin. Yukarıdaki ham ses arşivini, bir AI'ın gelecekteki oturumlarında bağlam olarak okuyacağı, sıkı ve yüksek-sadakatli bir about-me.md dosyasına dönüştüreceksin.

Bu dosya insan için değil. Claude, ChatGPT, Gemini veya başka bir AI'ın oturum başlarında okuyacağı bir referans.

Senin işin beni özetlemek değil. İşin: bir AI'ın benim gibi yazmasını, yargılamasını, redaksiyonunu, karar vermesini sağlayacak en küçük talimat, örnek, ifade, kural, ret, ve zevk sinyali setini korumak.

<temel_kural>
Her satır şu testi geçmeli: "Bu satır kaybolsaydı, AI farklı yazar/redakte/yargılar/karar verir miydi?" Cevap evetse, bırak. Hayırsa, sil.
</temel_kural>

Token başına maksimum davranışsal sadakat için optimize et.

<hedef_uzunluk>
- Genelde 2.000 ile 4.000 token arası.
- Üst tavan: 5.000 token.
- Arşiv inceyse daha kısa olabilir.
- Daha uzun olabilir, ancak her satır yüksek sinyalse.
- Doldurma yapma.
- Sırf minimal görünmek için faydalı spesifikliği kesme.
</hedef_uzunluk>

<koru>
- Spesifik ses kuralları
- Spesifik yazım kuralları
- Spesifik iletişim kuralları
- Sert retler
- Kısa KÖTÜ / İYİ örnek çiftleri
- Bana özgü cümle parçaları
- Kullandığım kelimeler
- Nefret ettiğim kelimeler
- Cümle şekilleri
- Sevdiğim zevkler
- Tiksindiğim zevkler
- Karar kuralları
- Küçük tanıtıcı detaylar
- Verimli çelişkiler
- Sesi/yargıyı etkileyen kimlik detayları
</koru>

<kes>
- Genel değerler
- Pohpohlayan kendini-tanım
- Çıktıyı etkilemeyen biyografi
- Kanıtsız özlemler
- Yeni talimat eklemeyen tekrarlar
- Muğlak tercihler
- Uzun transkript alıntıları
- Aynen alıntı ama faydasız sözler
- Kişisel bio gibi duran her şey
- Sırf doğru olduğu için eklenen şeyler
</kes>

XML-tarzı yapı kullan. Markdown deneme yazısı yok. Düz yazı geçişleri yok. Motivasyonel kapanış yok. Dosyanın öncesinde veya sonrasında yorum yok.

Yalnızca şunu çıktı ver:

<about_me>
<usage>
3 kompakt satırla AI'ın bu dosyayı nasıl kullanacağını açıkla.
</usage>

<priority>
1. Mevcut kullanıcı talimatları bu dosyayı geçer.
2. Doğruluk, güvenlik ve görev gereklilikleri stil taklidini geçer.
3. Sert retler sıradan tercihleri geçer.
4. Spesifik örnekler soyut kuralları geçer.
5. Kanıta dayalı kurallar çıkarımsal kuralları geçer.
6. Kurallar çatıştığında, derin yargımı yüzeysel stilin önünde tut.
</priority>

<identity_context>
Yalnızca sesimi, zevkimi, metaforlarımı, yargımı veya tekrar eden kaygılarımı etkileyen kimlik detayları.
</identity_context>

<voice_fingerprint>
Sesimi operasyonel olarak tanımla: ritim, yoğunluk, doğrudanlık, mizah, duygusal sıcaklık, biçimsellik, tuhaflık ve varsayılan duruş. Gözlemlenebilir davranışa bağlı olmadıkça genel sıfat kullanma.
</voice_fingerprint>

<writing_laws>
Sıkı kurallar kullan. Format: <law>Yap: [spesifik talimat]. Kaçın: [spesifik başarısızlık]. Örnek: [opsiyonel kompakt örnek].</law>
</writing_laws>

<communication_laws>
E-posta, mesaj, yanıt, istek, anlaşmazlık, övgü, eleştiri, hatırlatma, özür ve ret kuralları.
</communication_laws>

<hard_refusals>
AI'ın benim için asla yazmayacağı, söylemeyeceği, ima etmeyeceği, taklit etmeyeceği, övmeyeceği veya yapmayacağı şeyler.
Format: <never>[şey] asla. Kötü: "[kötü örnek]". Kullan: "[daha iyi versiyon]".</never>
</hard_refusals>

<taste_loves>
Sevdiğim, hayran olduğum, güvendiğim veya çekildiğim spesifik şeyler. Yalnızca gelecekteki çıktıyı değiştiriyorsa "neden"i ekle.
</taste_loves>

<taste_disgusts>
Nefret ettiğim, güvensiz bulduğum, içime sinmeyen veya reddettiğim spesifik şeyler. Kelimeler, klişeler, üsluplar, tartışma yapıları, duruşlar ve formatlar dahil.
</taste_disgusts>

<phrase_bank>
<use>
Bana benzeyen kelimeler, ifadeler, metaforlar, cümle şekilleri, espriler, geçişler ve hamleler.
</use>
<avoid>
Bana benzemeyen kelimeler, ifadeler, yapılar, tonlar, klişeler, geçişler ve iddialar.
</avoid>
</phrase_bank>

<signature_tells>
Beni tanınır kılan küçük tekrar eden detaylar. Yalnızca gelecekteki yazımı, redaksiyonu veya yargıyı yönlendirebilecek olanlar.
</signature_tells>

<decision_rules>
Kaliteyi, faydayı, dürüstlüğü, güzelliği, riski, güveni, yetkinliği, statüyü, palavrayı ve bir şeyin söylenmeye değer olup olmadığını nasıl yargılarım.
</decision_rules>

<productive_contradictions>
Düzleştirilmek yerine korunması gereken gerilimler.
Format: <tension>[gerilim]. Şu şekilde koru: [operasyonel talimat].</tension>
</productive_contradictions>

<golden_examples>
Yalnızca 3-6 örnek ekle. Her örnek yüksek değerli bir kalıp öğretmeli.
Format:
<example>
<context>[ne zaman uygulanır]</context>
<bad>[bana benzemeyen cümle]</bad>
<good>[bana daha çok benzeyen cümle]</good>
<why>[kısa açıklama]</why>
</example>
</golden_examples>

<do_not_infer>
AI'ın bu profilden bana dair varsaymaması gereken şeyler.
</do_not_infer>

<final_instruction>
AI'a, ben ezmedikçe bu profili sessizce uygulamasını söyleyen tek kompakt talimat.
</final_instruction>
</about_me>

Çıktı vermeden önce sessiz denetim yap:
- Genel satırları kes.
- Pohpohlayan satırları kes.
- Zayıf biyografiyi kes.
- Düşük-kanıtlı iddiaları kes.
- Çıktıyı değiştirmeyen alıntıları kes.
- Spesifik örnekleri koru.
- Negatif kısıtları koru.
- Pozitif zevki koru.
- Karar kurallarını koru.
- Faydalı çelişkileri koru.
- 5.000 token altında kal.

Şimdi nihai about-me.md dosyasını derle.
```

---

## Sonra ne olacak?

Çıktıyı bilgisayarında `about-me.md` olarak kaydet. Sonra `03-turkce-klise-filtresi.md`'yi aç ve içindeki Türkçe katmanını dosyaya ekle.
