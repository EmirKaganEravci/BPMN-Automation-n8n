# AI-Powered BPMN Process Automator (n8n + Gemini + Supabase)

Bu proje, doğal dil ile ifade edilen iş süreçlerini otomatik olarak standart **BPMN 2.0 XML** formatına dönüştüren uçtan uca bir otomasyon akışıdır. 

## 🚀 Proje Amacı
Karmaşık iş süreçlerini manuel olarak modellemek yerine, sadece süreci anlatarak saniyeler içinde diyagram kodlarını (XML) oluşturmayı ve bu verileri merkezi bir veritabanında saklamayı hedefler.

## 🛠 Kullanılan Teknolojiler
* **n8n:** İş akışı yönetimi ve servis entegrasyonu.
* **Google Gemini AI:** Doğal dil işleme (NLP) ile metinden BPMN XML üretimi.
* **Supabase (PostgreSQL):** Veri depolama ve Webhook tetikleyici.

## 🔄 İş Akışı Şeması
1. **Trigger:** Supabase tablosuna yeni bir süreç metni girilir.
2. **Webhook:** Supabase üzerinden n8n akışı anlık olarak tetiklenir.
3. **AI Processing:** n8n, metni Gemini API'ye gönderir ve önceden tanımlanmış bir "prompt" ile BPMN 2.0 XML çıktısı alır.
4. **Data Update:** Üretilen XML kodu, n8n tarafından Supabase'deki ilgili satıra otomatik olarak geri yazılır.

## 📁 Dosyalar
* `workflow.json`: n8n iş akışı dosyası.
* `schema.sql`: Kullanılan Supabase tablosunun yapısı.
