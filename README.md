# Domain OSINT Aracı

Hedef alan adı için açık kaynak istihbaratı (OSINT) aramalarını ve pasif kayıt servislerini doğrudan yeni sekmede açan, tek HTML dosyalık ve sıfır bağımlılıklı araç.

## Özellikler

### Google OSINT Aramaları (5 Sorgu)
- **Alt alan adları:** `site:{domain} -inurl:www`
- **Kamuya açık belgeler (PDF, DOCX, XLSX):** `site:{domain} (filetype:pdf OR filetype:docx OR filetype:xlsx)`
- **E-posta ve iletişim kayıtları:** `intext:"@{domain}" ("e-posta" OR "e-mail" OR "email" OR "info@{domain}" OR "iletisim@{domain}" OR "contact@{domain}")`
- **Dış sitelerdeki bahisler ve haberler:** `"{domain}" -site:{domain}`
- **Sosyal medya ve platform hesapları:** `"{domain}" (site:linkedin.com OR site:github.com OR site:x.com OR site:instagram.com)`

### Doğrudan Pasif OSINT Servisleri (3 Servis)
- **Wayback Machine:** Geçmiş yıllardaki arşivlenmiş web sürümleri
- **crt.sh:** SSL sertifika şeffaflık kayıtlarından alt alan adları
- **who.is:** Alan adı WHOIS kayıt bilgileri, isim sunucuları ve DNS kayıtları

## Kullanım

Kurulum veya derleme gerektirmez. `index.html` dosyasını doğrudan tarayıcıda açıp hedef alan adını girmeniz yeterlidir; yapıştırılan URL veya e-posta adreslerinden alan adı otomatik ayıklanır.

## Uyarı

Yalnızca kamuya açık kaynaklar üzerinde pasif bilgi toplama (OSINT) ve eğitim amaçlı kullanın.
