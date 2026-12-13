# SAÜ Atama Puan Takibi

Sakarya Üniversitesi **Öğretim Üyeliğine Yükseltilme ve Atanma Ölçütleri Yönergesi** (Senato 26.02.2026, 2026/735) ve Ek-1 puanlama tablosuna göre yayın, proje ve diğer faaliyetlerin puanını takip eden, tek dosyalık statik bir web sayfasıdır.

- 7 alan grubu, Dr. Öğr. Üyesi (ilk / yeniden atama), Doçent ve Profesör kadroları
- Faaliyetleri Ek-1 tablosuna ya da 1–4. Atama Bölümü'ne göre ekleme
- Planlanan faaliyetler, bölüm yayın ortalaması (alan koşulu), yabancı dil ve diğer koşullar
- Veriler yalnızca kullanıcının tarayıcısında (`localStorage`) saklanır; **Yedekle / Yedeği yükle** ile JSON olarak taşınabilir

> Bu sayfa bir ön değerlendirme aracıdır; kesin karar Rektörlük ön değerlendirmesi ve jüri raporlarıyla verilir.

## GitHub Pages ile yayımlama

1. GitHub'da yeni bir depo oluştur (örn. `atama-takip`).
2. Bu klasördeki dosyaları depoya yükle (`index.html`, `README.md`, `.nojekyll`).
3. Depoda **Settings → Pages → Build and deployment** bölümünde *Source: Deploy from a branch*, *Branch: `main` / `(root)`* seç ve kaydet.
4. Birkaç dakika sonra sayfa `https://<kullanici-adi>.github.io/atama-takip/` adresinde yayında olur.

Derleme adımı yoktur; yerelde denemek için `index.html` dosyasını tarayıcıda açmak yeterlidir.

## Notlar

- Yazı tipleri Google Fonts'tan yüklenir; erişilemezse sistem yazı tipleri kullanılır.
- Puan tablosu ve kurallar `index.html` içindeki `ITEMS`, `GROUPS` ve `compute` bölümlerindedir; yönerge değişirse buradan güncellenir.
