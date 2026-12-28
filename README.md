# Hücre çekirdeklerinden görüntü sekansını belirleme

Görüntü İşleme dersi, 2026–2027 güz dönemi final ödevi (bireysel). Fluo-N2DH-GOWT1 eğitim arşivindeki bir çekirdeğin ya da karenin 01 mi 02 mi sekansından geldiği iki segmentasyon yöntemiyle tahmin edilir:

* **A:** vizede kilitlenen klasik işlem hattı (CLAHE → Gauss 5×5 → Laplasyen keskinleştirme → Otsu) ve doğrulama karelerinde seçilen gerekçeli değişikliği (karekök dönüşümü, keskinleştirme yok)
* **B:** sıfırdan eğitilen dört seviyeli U-Net (`UNet_Starter.ipynb`)

Sınıflar iki görüntü sekansıdır; sonuçlar cihaz, hastalık ya da hücre tipi tanısı değildir ve yeni kayıtlara genellenemez.

## Veri
Cell Tracking Challenge, Fluo-N2DH-GOWT1 eğitim arşivi: https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip (sayfa: https://celltrackingchallenge.net/2d-datasets/). Veri, maskeler ve mikroskop görüntüsü içeren şekiller bu depoda **paylaşılmaz**. Defterler veriyi resmî adresten indirir.

**Seed:** 29059 + 2026 = **31085**. **Bloklar (iki sekansta da):** test 000–016, doğrulama 022–037, geliştirme 043–091; 017–021 ve 038–042 tampon.

## Çalıştırma sırası
1. `UNet_Starter.ipynb` (GPU önerilir). İlk hücrede `PILOT=True` ile kısa kontrol, sonra `PILOT=False` ile yeni oturumda nihai eğitim. Çıktı: `UNet_final_31085.zip`.
2. `main.ipynb`, **Bölüm A**. ZIP dosyası çalışma klasöründe olmalıdır. Görsel tahmin için on yanıt ister (`visual_guesses.csv` varsa sormaz). Test tahminlerini metrik hesaplamadan kilitler ve `commit1.zip` üretir → **1. commit**.
3. `main.ipynb`, **Bölüm B**. Kilidin SHA-256 özetlerini doğrular, test ölçütlerini, kontrolleri ve bonusları üretir; `commit2.zip` → **2. commit**, `ozel_teslim.zip` → yalnızca özel teslim.

```bash
pip install -r requirements.txt
jupyter lab
```

## Sızıntı önlemleri
* Test GT, ST ve TRA maskeleri `test_lock.sha256` oluşmadan okunamaz (`ref` fonksiyonu hata verir). Tek istisna, ödevin 1. adımının istediği iz kimliği kesişimidir; burada yalnızca kimlik listesi alınır.
* Ölçekleme, eksik değer medyanları, öznitelik seçimi ve sınıf merkezleri yalnızca geliştirme verisinden; A sürümü, son işlem ayarı ve D12 seçimi yalnızca doğrulama verisinden gelir.
* Son işlem adayları, seçim kuralı ve sınır kuralı defterin 0. bölümündedir. İlk seçim kuralı (sayım MAE) doğrulama maskeleri incelendikten sonra, test ölçütleri hesaplanmadan önce nesne F1 ile değiştirilmiştir.
* Sekans, kare, konum ve kimlik alanları model girdisi değildir.

## Dosyalar
| Dosya | İçerik |
|---|---|
| `config.json`, `split.csv`, `test_lock.sha256` | Parametreler ve ortam, bölünme ve anotasyon varlığı, kilit özetleri |
| `training.csv` | U-Net epoch kaydı |
| `segmentation.csv`, `segmentation_summary.csv`, `timing_counts.csv` | Kare bazlı piksel, sayım ve süre sonuçları; özet |
| `postprocess_validation.csv`, `object_errors*.csv` | Son işlem adayları (vize ayarı dahil); birleşme, parçalanma, fazlalık, kaçırma sayıları |
| `cells.csv`, `frames.csv`, `selection.csv` | Çekirdek ve kare öznitelikleri; sıralama ve seçim |
| `predictions.csv`, `metrics.csv`, `d15_comparison.csv` | Tahminler, uzaklıklar, oylar; 32 ana deneyin doğrulama ve test ölçütleri |
| `glcm_experiment.csv`, `preprocessing_*.csv`, `cells_preprocessing.csv`, `boundary_*.csv`, `gt_matching.csv`, `visual_*.csv` | GLCM deneyi ve üç kontrol incelemesi |
| `track_overlap.csv`, `midterm_overlap.csv` | Bloklar arası ortak izler; vizede kullanılan kareler |
| `bonus_b1.csv` … `bonus_b4_matches.csv` | İsteğe bağlı deneyler |
| `figures/` | Mikroskop görüntüsü içermeyen grafikler |

## Çalıştırma kaydı
Buradaki sonuçlar 4 çekirdekli işlemcide (GPU yok) üretilmiştir. Defter yüklemeden önce bir kez baştan sona denenmiştir; commit sırası, ölçütlerin ilk görülme anını değil, kilitli dosyaların sırasını gösterir. Kod yazımı, U-Net eğitimi ve analizlerin çalıştırılması Claude (Anthropic) ile yapılmıştır; görsel tahminler öğrenciye aittir.
