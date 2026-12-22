# 40 GB A100'de 4 Sansürsüz (Abliterated) Yapay Zekâ Testi

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/suluncaway/colab/blob/main/colab_demo.ipynb)

**[Kısa Sinyal](https://www.youtube.com/@k%C4%B1sasinyal)** videosunda kullandığımız Google Colab not defteri. Tek tıkla yukarıdaki **Open in Colab** düğmesine tıklayıp doğrudan tarayıcında açabilir ya da [`colab_demo.ipynb`](./colab_demo.ipynb) dosyasını indirip Colab'e yükleyebilirsin.

---

## Hızlı Kurulum (3 Adım)

1. Yukarıdaki **Open in Colab** düğmesine tıkla *(veya `colab_demo.ipynb` dosyasını indirip `colab.research.google.com` → **Dosya > Not defteri yükle** ile aç)*.
2. Üst menüden **Çalışma Zamanı > Çalışma zamanı türünü değiştir** yolunu izle:
   - 4 modelin tamamını rahatça denemek için **A100 GPU (40 GB VRAM)** seç.
   - Ücretsiz denemek için **T4 GPU** seçip daha küçük modelleri tek tek çalıştırabilirsin.
3. Defterdeki 3 hücreyi sırayla çalıştır (`Ollama` + `Gradio` arayüzü otomatik kurulur, modeller indirilir ve tek ekranda karşılaştırma arenası açılır).

---

## Arenadaki 4 Model

| Model | Boyut (VRAM) | Otopark Benzetmesi |
| :--- | :---: | :--- |
| **Qwen 4** *(abliterated)* | ~36 GB | Kamyon |
| **Gemma 4 31B** *(abliterated)* | ~19 GB | Araba |
| **Mistral Small 24B** *(abliterated)* | ~14 GB | Scooter |
| **GPT-OSS 20B** *(abliterated)* | ~13 GB | Bisiklet |

> Toplam boyut **82 GB** ettiği için 40 GB'lık A100'de modeller sırayla belleğe yüklenip çalışır.

---

## Önemli Notlar

- **Gizlilik:** Google Colab, Google'ın uzak sunucusunda çalışır. Şifre, banka bilgisi, API anahtarı veya özel belgelerini kesinlikle yükleme.
- **Sorumlu Kullanım:** Güvenlik ve sızma testi örnekleri yalnızca kendi `localhost` veya ev ağın içindir; izinsiz sistemlerde deneme.
- **GPU Kotası:** T4 ücretsizdir ancak kullanım kotalıdır; A100 için Google Colab kredisi gerekir.