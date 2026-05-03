# ⚠️ Opus 6 Unavailable - Fallback Guide

## 🔄 Değişiklik Özeti

**Normal Durum:**
- Architect = Opus 6

**Opus Kullanılamadığında (timeout, rate limit, quota):**
- Architect = Gemini 3 Pro (High)
- Dosya: `/android-global/agents/architect-temporary.md`

**Otomatik Geçiş:**
- Sistem önce Opus'u dener
- Mevcut değilse otomatik olarak Gemini Pro'ya geçer
- Manuel tarih kontrolü yok, dinamik adapte olur

## 📋 Kullanım Kılavuzu

### Antigravity'ye Nasıl Söyleyeceksiniz?

**En Basit Yöntem (Sistem Otomatik Yapar):**
```
"Yüz algılama accuracy'sini artır"
```
Orchestrator otomatik olarak:
1. Architect görevi gerektiğini tespit eder
2. Önce Opus 6'yı dener
3. Mevcut değilse Gemini Pro'ya geçer
4. architect-temporary.md config'ini kullanır

**Manuel Belirtmek İsterseniz:**
```
"Opus 6 şu an mevcut değil. Architect görevleri için 
architect-temporary.md ile Gemini Pro kullan."
```

## ✅ Gemini Pro Neler Yapabilir?

**%95 İşi Halledebilir:**
- ✅ MVVM, Clean Architecture, Repository pattern
- ✅ Offline-first sync tasarımı
- ✅ Performans optimizasyonu
- ✅ Kütüphane seçimleri (Retrofit vs Ktor)
- ✅ Coroutine/Flow yapılandırması
- ✅ Modül yapısı ve sınırları
- ✅ Refactoring stratejileri

**Örnek: Burun Estetiği Uygulamanız İçin Yapabilir:**
- ✅ MediaPipe vs ML Kit seçimi
- ✅ 3D rendering optimizasyon stratejisi
- ✅ Yüz analizi mimarisi
- ✅ Caching stratejisi

## ⚠️ Ne Zaman Dikkatli Olmalı?

**Çok Nadir Durumlar (%5):**
- Daha önce hiç yapılmamış algoritma tasarımı
- 7+ bileşenin etkileştiği ultra-karmaşık concurrency
- 5+ yıl etkisi olan kararlar

**Bu Durumlarda Gemini Pro:**
1. Yine de iyi bir tasarım yapar
2. Güven seviyesini belirtir ("85% güvenliyim")
3. Opus review önerir (19 Şubat'tan sonra)

## 🎯 Pratik Örnekler

### Örnek 1: Yüz Algılama Accuracy İyileştirme

**Task:**
```
"Yüz algılama accuracy'sini %40'tan %85'e çıkar"
```

**Orchestrator şöyle yapacak:**
1. Researcher (Gemini Fast): MediaPipe vs ML Kit araştırır
2. Architect (Gemini Pro - temporary): Kütüphane seçer, mimari tasarlar
3. Engineer (Gemini Pro): Implementasyon yapar
4. Worker (Gemini Fast): Test eder

**Sonuç:** ✅ Gemini Pro bunu mükemmel yapar, Opus'a gerek yok

---

### Örnek 2: 3D Rendering Optimizasyonu

**Task:**
```
"3D mesh rendering'i optimize et, 60 FPS hedefle"
```

**Architect (Gemini Pro) yapacak:**
- LOD (Level of Detail) stratejisi
- Mesh simplification
- Caching yaklaşımı
- Memory management

**Sonuç:** ✅ Standard performans optimizasyonu, Gemini Pro yeterli

---

### Örnek 3: Burun Şekli Sınıflandırma Algoritması

**Task:**
```
"Burun şekli sınıflandırma algoritması tasarla (Roman, Greek, Nubian, vb.)"
```

**Architect (Gemini Pro) yapacak:**
- Landmark-based measurement approach
- Rule-based classification
- Machine learning alternative (gelecek için)

**Gemini Pro söyleyecek:**
```
"İşte rule-based bir tasarım:
- Bridge height ratio
- Nostril width ratio  
- Tip angle measurement
[Detaylı algoritma]

Güven: 85%

Not: Bu domain-specific bir problem. Implementasyonu test et,
edge case'leri topla. Opus 6 aktif olduğunda (Feb 19) bu edge 
case'leri review edelim ve algoritma refinement yapalım."
```

**Sonuç:** ✅ İyi bir başlangıç, sonra refine edilebilir

## 💡 Stratejiler

### 1. İki Aşamalı Yaklaşım

**Şimdi (Gemini Pro ile):**
- İyi bir tasarım yap
- Implement et
- Test et
- Edge case'leri dokümante et

**Sonra (Opus 6 aktif olunca - 19 Şubat+):**
- Edge case'leri review et
- Optimizasyon fırsatları bul
- Uzun vadeli refinement

### 2. Daha Fazla Research

Gemini Pro'nun eksikliğini research ile kapatın:
- Researcher agent'ı bolca kullanın
- Existing solutions araştırın
- Best practices dokümanları tarayın
- Open source implementasyonları inceleyin

### 3. Validation Loop

```
Architect (Gemini Pro) tasarlar
    ↓
Engineer review eder
    ↓
Belirsiz noktalar flag edilir
    ↓
Architect clarify eder
    ↓
Tekrar review
    ↓
İmplement
```

## 🔄 Dinamik Çalışma

**Opus Mevcut:**
- Sistem Opus 6 kullanır
- En yüksek kalite mimari kararlar

**Opus Mevcut Değil:**
- Sistem otomatik Gemini Pro'ya geçer
- %95 kalite korunur
- Confidence level belirtilir

**Opus Tekrar Mevcut Olunca:**
- Sistem otomatik geri döner
- Critical kararlar için Opus review opsiyonel

## 🚀 Burun Estetiği Uygulamanız İçin Action Plan

**Şimdi Yapılabilecekler (Gemini Pro Yeterli):**

1. ✅ **Face detection library seçimi**
   - MediaPipe vs ML Kit comparison
   - Gemini Pro kesinlikle yapabilir

2. ✅ **3D rendering optimization**
   - LOD implementation
   - Mesh simplification
   - Gemini Pro standard performans optimizasyonu

3. ✅ **Photo validation logic**
   - Lighting check
   - Angle validation
   - Face detection confirmation
   - Gemini Pro basit business logic

4. ⚠️ **Nose classification algorithm (novel domain)**
   - Gemini Pro iyi bir başlangıç yapar (%85 confident)
   - Test et, edge case topla
   - Opus mevcut olunca refine et (opsiyonel)

**Öncelik Sırası:**
1. Face detection (en kritik, Gemini Pro yeterli)
2. 3D optimization (performans, Gemini Pro yeterli)
3. Photo validation (basit, Gemini Pro yeterli)
4. Classification algorithm (novel, şimdi başla, sonra refine)

## 🎯 İlk Task Önerisi

En kritik ve Gemini Pro'nun kesinlikle yapabileceği işle başlayın:

```
"Yüz algılama accuracy'sini artırmak için MediaPipe ve ML Kit'i karşılaştır. 
Burun estetiği uygulamam için hangisi daha uygun? Mimari tasarım da yap."
```

**Not:** Opus yoksa sistem otomatik olarak Gemini Pro kullanır. Manuel belirtmenize gerek yok!

**Beklenen Sonuç:**
- Detaylı karşılaştırma
- Açık recommendation
- Implementasyon planı
- %90+ güven seviyesi
- Opus review gerekmez

## ❓ SSS

**S: Her taskta "Opus yok" demem gerekir mi?**
C: Hayır! Sistem otomatik algılar ve adapte olur. Gerek yok.

**S: Gemini Pro gerçekten yeterli mi?**
C: %95 durumda evet. Mobil app mimarisi well-documented bir alan. Opus ancak çok edge case'lerde gerekir.

**S: Opus tekrar mevcut olunca ne olur?**
C: Sistem otomatik geri döner. İsterseniz kritik kararları review ettirirsiniz.

**S: Burun estetiği uygulamam için sorun olur mu?**
C: Hayır! Tüm kritik kararlar (face detection, 3D optimization, architecture) Gemini Pro ile yapılabilir.

## ✅ Özet

**Kısaca:**
- ✅ Gemini Pro %95 işi yapar
- ✅ Burun estetiği uygulamanız için yeterli
- ✅ Standard mobile architecture patterns
- ⚠️ Çok nadir edge case'lerde flag eder
- 🔄 Opus tekrar mevcut olunca otomatik döner
- 🤖 Sistem dinamik adapte olur - manuel müdahale yok

**Endişelenmeyin, çalışmaya başlayın!** 🚀

---

**Konfigürasyon Tipi:** Dinamik / Otomatik Fallback  
**Dosya:** `/android-global/agents/architect-temporary.md`