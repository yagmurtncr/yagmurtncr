<h1 align="center">Merhaba 👋, ben Nur Yağmur Tuncer</h1>
<h3 align="center">Bilgisayar Mühendisi · Yapay Zekâ / NLP · Konuşma Tanıma (ASR) · LLM</h3>

<p align="center">
  <a href="https://linkedin.com/in/nuryağmurtuncer"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://huggingface.co/yagmurtuncer"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-FFD21E?style=for-the-badge&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://medium.com/@y.tuncer1004"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="mailto:y.tuncer1004@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>Türkçe</b></p>

---

### 👋 Kısaca

**Türkçe konuşmayı ve metni** anlayan, özellikle **sağlık** alanına odaklanan yapay zekâ sistemleri geliştiriyorum. Projelerim doktorların dikte ettiklerini yazıya döküyor, hasta verisi hastaneden çıkmadan tahlil raporlarını açıklıyor, sahte videoları yakalıyor ve yarın İstanbul metrosuna kaç kişinin bineceğini tahmin ediyor. Her repoda kısa bir "Bu nedir?" bölümü ve basit görseller var; böylece herkes bir dakikada ne işe yaradığını görebilir.

![Ne geliştiriyorum, bir bakışta](docs/images/project_map_tr.svg)

---

### 👩‍💻 Hakkımda

Yapay zekâ, NLP, konuşma tanıma (ASR) ve büyük dil modelleri (LLM) alanlarında uzmanlaşan
**Marmara Üniversitesi Bilgisayar Mühendisliği mezunuyum**. Python, FastAPI, Kafka, Elasticsearch,
MongoDB ve Docker ile **üretime hazır, gerçek zamanlı yapay zekâ sistemleri** geliştiriyorum.

- 🔬 **TÜBİTAK 2209-A** destekli **Türkçe Tıbbi ASR** araştırmasını yürüttüm (bitirme projesi)
- 🏥 Çalışmalarım tıbbi yapay zekâ, çok kipli deepfake tespiti ve gizliliği koruyan LLM mimarilerini kapsıyor
- 🤗 [Hugging Face](https://huggingface.co/yagmurtuncer) üzerinde Türkçe **NLP ve konuşma veri setleri ve modelleri** yayımladım
- 🚀 Sağlık teknolojisi girişimi **PulsarMetric**'in kurucu ortağıyım (EKG analizi ve eğitimi)
- 📫 Bana **y.tuncer1004@gmail.com** adresinden ulaşabilirsiniz

---

### 🧠 Odak Alanları

| Alan | Neler geliştiriyorum |
|------|----------------------|
| 🎙️ **Konuşma Tanıma (ASR)** | Türkçe ve tıbbi konuşmadan metne, konuşmacı ayrıştırma, ses analizi akışları (WhisperX, NeMo) |
| 📝 **Türkçe NLP** | NER, metin normalizasyonu, ince ayarlı BERT, ASR sonrası düzeltme |
| 🏥 **Tıbbi Yapay Zekâ** | Gizliliği koruyan tıbbi LLM'ler, kardiyovasküler risk, sağlık takip sistemleri |
| 🤖 **LLM ve Bilgisayarlı Görü** | Dağıtık/güvenli LLM çıkarımı, çok kipli deepfake tespiti |

---

### 🚀 Öne Çıkan Projeler

| Proje | Açıklama |
|-------|----------|
| **[turkmedstt](https://github.com/yagmurtncr/turkmedstt)** | Türkçe tıbbi ASR (TÜBİTAK 2209-A). İki aşamalı LoRA ile ince ayarlı Whisper Large V3; temel modele göre **WER %34,7, CER %58,6 daha düşük**; 20 modellik karşılaştırma + HF sıralama tablosu/demo |
| **[TurnTurk-GPT](https://huggingface.co/tugrulbayrak/TurnTurk-Gpt)** | Ortak yazar · Sesli asistanlar için ilk Türkçe kelime düzeyinde konuşma sırası bitişi tahmin modeli; Türkçe GPT-2 üzerinde TurnGPT, sentetik ön eğitim + gerçek veriyle ince ayar ([arXiv:2610.42010](https://arxiv.org/abs/2610.42010)) |
| **[kdho](https://github.com/yagmurtncr/kdho)** | Türkçe ASR için daha adil bir hata puanı; anlamı değiştiren hataları (ör. düşen bir olumsuzluk eki) küçük ek kaymalarından daha ağır sayar |
| **[istanbul-transit-demand](https://github.com/yagmurtncr/istanbul-transit-demand)** | 701,7 milyon satırlık açık veriden İstanbul toplu taşıması için saat saat yolcu tahmini; [canlı demo](https://huggingface.co/spaces/yagmurtuncer/istanbul-transit-demand) |
| **[secure-clinical-llm](https://github.com/yagmurtncr/secure-clinical-llm)** | Hasta verisi hastane ağının içinde kalırken tahlil raporlarını bir LLM ile açıklar |
| **[multimodal-deepfake-detection](https://github.com/yagmurtncr/multimodal-deepfake-detection)** | FakeAVCeleb üzerinde çok görevli deepfake tespiti; geç füzyonla Xception + Wav2Vec 2.0 + dudak senkronu (any-AUC **0,9994**) |
| **[privacy-preserving-medical-llm](https://github.com/yagmurtncr/privacy-preserving-medical-llm)** | Kardiyovasküler risk için güvenli tıbbi LLM; Llama 3.1 8B, split learning, AES-256-GCM / RSA-4096, JWT, denetim kaydı |
| **[Speech-to-Text-Api](https://github.com/yagmurtncr/Speech-to-Text-Api)** | Kurumsal ASR API'si; WhisperX / NeMo / Parakeet, konuşmacı ayrıştırma, duygu, Kafka + MongoDB + Elasticsearch |
| **[Ner-Ai-Project](https://github.com/yagmurtncr/Ner-Ai-Project)** | Üretime hazır Türkçe NER + sentetik veri, ince ayarlı BERT, FastAPI arayüzü |
| **[MediGuard-ESP32](https://github.com/yagmurtncr/MediGuard-ESP32)** | IoT akıllı ilaç hatırlatıcı ve kullanım takipçisi (ESP32, Wokwi) |

---


### 🛠️ Teknolojiler

**Diller**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
</p>

**AI / ML**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logoColor=black" />
  <img src="https://img.shields.io/badge/WhisperX-ASR-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/NVIDIA%20NeMo-76B900?style=flat-square&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/LoRA%2FPEFT-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white" />
</p>

**Backend ve Veri**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
</p>

**Altyapı ve Güvenlik**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/AES--256--GCM-528?style=flat-square" />
  <img src="https://img.shields.io/badge/RSA--4096-006?style=flat-square" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

---

<p align="center"><i>Birlikte anlamlı bir şeyler üretelim. 🚀</i></p>
