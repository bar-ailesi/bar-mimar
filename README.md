# Bar Mimar

Tarayıcıda çalışan, Türkçe, ücretsiz bir mimari çizim uygulaması. Kareli kâğıda planını çiz, evin 3D olarak yükselsin, içinde yürü. Çatını dört fotoğraftan ölç ya da planına çatı tak. Ya da bir sokak fotoğrafı yükle; Bar dağınıklığı temizlesin, buraya hangi mimarinin yakışacağını birkaç modelle göstersin.

**Hemen dene:** https://bar-ailesi.github.io/bar-mimar/

Kurulum yok, hesap yok, reklam yok. Çizdiğin planlar ve yüklediğin fotoğraflar senin cihazından çıkmaz. Tek istisna, Claude içindeki sürümde **Çatıyı ölç** düğmesidir: basarsan çatı fotoğrafların ölçülmek üzere Claude'a gönderilir.

![Plan ve 3D](ekran/plan-3d.jpg)

## Neler var?

### Plan ve 3D
- **Oda, duvar, kapı, pencere:** Her kare yarım metre. Odayı sürükleyerek çiz, alanı m² olarak hemen görünür.
- **Eşya:** Yatak, kanepe, masa, dolap, mutfak tezgâhı, küvet, saksı bitki, merdiven.
- **Katlar:** En fazla 4 kat. Üst katı çizerken alt katın duvarları silik görünür.
- **Boya:** Odalara parke, fayans, mermer, halı ya da beton; duvarlara 6 renk.
- **Ölçüler:** Her duvarın uzunluğu metre olarak.
- **3D:** Evi çevir, yaklaş; **İçinde yürü** ile ok tuşlarıyla ya da düğmelerle gez. **Tavan** ve **Çatı** açılıp kapanır.
- **Kaydet / aç:** Planını `.json` dosyası olarak indir, sonra geri aç ya da başkasına gönder. PNG olarak da indirilebilir.

![Katlar ve çatı](ekran/katlar-cati.jpg)

### Teknik çizim araçları
CAD programlarındaki çalışma düzeninden esinlenildi:
- **Komut satırı:** `DUVAR`, `ODA`, `OLCU`, `YAZI`, `MESAFE`, `SIGDIR`, `GERIAL`… ya da kısaltmaları (`D`, `O`, `Y`, `M`, `Z`, `U`). Plana bakarken harf yazmaya başlaman yeter. `YARDIM` tüm komutları listeler.
- **Sayıyla çizim:** Duvar çizerken `4` (imleç yönünde 4 m), `@3,2` (son noktaya göre), `5<90` (5 m, 90°), `3,5` (mutlak nokta).
- **Zincir duvar:** Noktalara art arda tıkla; Enter, Esc ya da sağ tık bitirir.
- **Yardımcılar:** KENET (F9, ızgaraya oturt), ORTO (F8, yalnız yatay/dikey), YAKALA (F3, duvar uçlarına ve ortalarına yapış), IZGARA (F7). Alt çubukta imlecin X/Y koordinatı.
- **Ölçü, yazı, mesafe:** Ölçü çizgisi koy, plana not yaz, iki nokta arası uzunluk ve açıyı öğren.
- **Katmanlar:** Duvar, kapı/pencere, eşya, oda adları, ölçü, yazı ve duvar uzunluklarını ayrı ayrı göster/gizle.
- **Yakınlaş / kaydır:** Tekerlek ile yakınlaş, orta tuş ya da Boşluk+sürükle ile kaydır, **Sığdır** ile tüm planı gör.
- **Geri al / ileri al:** Ctrl+Z, Ctrl+Y.
- **Pafta:** Plan, proje adı, alan, tarih ve ölçek yazan antetli bir PNG olarak iner.

![Antetli pafta](ekran/pafta.jpg)

### Çatı ölçümü
- **Planıma çatı tak:** Beşik, kırma ya da tek eğimli çatı seç; eğimi ve saçağı kaydırarak ayarla, tek düğmeyle evine tak. Çatı, planı çevreleyen dikdörtgeni örter.
- **Fotoğraftan ölç:** Evin dört drone fotoğrafını yükle, kapılı ön duvarın uzunluğunu yaz. Claude çatıyı 3D kurar.
- **Sonuç:** Her yüzeyin eğimi (derece ve yüzde), alanı, toplam m² ve yaklaşık kiremit sayısı. **Plana aktar** ile duvarlar ve çatı plana geçer.
- **Örnek evler:** Gerçek ölçüsü bilinen dört hayalî ev; ölçümün ne kadar tuttuğunu burada görebilirsin.

![Çatı ölçümü](ekran/cati-olcumu.jpg)

**Sınırı:** Fotoğraftan ölçüm yalnızca [Claude içindeki sürümde](https://claude.ai/artifact/NozAU15bF1EWoyerFZVQof), Claude hesabınla oturum açıkken çalışır ve kendi kullanım hakkından harcar. Buradaki sürümde örnek evler ve "Planıma çatı tak" çalışır. Ölçüler tahminîdir; malzeme almadan önce yerinde ölçtür.

### Önce / Sonra
1. **Fotoğraf:** Sokak, köy ya da bina fotoğrafı yükle (ya da örnek köy fotoğrafıyla dene).
2. **Temizle:** Çöpü, kabloyu, lekeyi, tabelayı fırçayla boya; Bar o yerleri çevresine bakarak doldurur.
3. **Model seç:** Binaların cephesini 4 köşesinden işaretle. Bar altı modeli "Buraya bu olur" diye gösterir: Taş köy evi, Karadeniz ahşap, Tarihi İstanbul, Ege beyazı, Modern sade, Yeşil sokak.
4. **Çiz:** Bar pencereleri bulup panjur ve çiçek koyar, kapılara fener asar, sarmaşık, ağaç, ışık zinciri ekler. İstediğin süsü kendin de eklersin.
5. **Karşılaştır:** Çizgiyi kaydırarak önce ve sonrayı gör, yan yana PNG indir.

![Önce / Sonra](ekran/once-sonra.jpg)

**Sınırı:** "Sonra" görseli bir taslaktır, fotoğraf gerçekçiliğinde değildir. Uygulama, seçtiğin modele göre bir yapay zekâ görsel aracına verilecek Türkçe ve İngilizce bir komut da hazırlar. Bu çizimler temsilîdir; gerçek bir yapı projesi, ruhsat ya da mühendislik hesabı yerine geçmez.

## Kendi bilgisayarında çalıştırma

Depoyu indir ve `index.html` dosyasını tarayıcıda aç. İnternet gerekmez (fotoğraftan çatı ölçümü hariç); 3D için gereken three.js `lib/` klasöründe durur.

## Katkı

Hata bulursan ya da fikrin varsa bir [issue](https://github.com/bar-ailesi/bar-mimar/issues) aç. Kod tek bir `index.html` dosyasında, derleme adımı yok.

## Lisans

- Bar Mimar kodu: **GPL-3.0-or-later** (bkz. `LICENSE`). Değiştirip paylaşabilirsin; paylaştığın sürüm de aynı lisansla açık kalır.
- three.js r128: MIT lisansı (bkz. `lib/three-LICENSE`).
- "Bar" ve "Bar Mimar" adları lisansın dışındadır; kendi sürümünü yayınlarsan farklı bir ad kullan.

Hazırlayan: Bar Ailesi
