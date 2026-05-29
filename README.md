# AWS Dağıtık ve Ölçeklenebilir E-Ticaret Mimarisi

Bu depo, **BLM3522 - Bulut Bilişim** dersi kapsamında hazırlanan "Proje 3: E-Ticaret Uygulaması" baz alınarak yapılmış bir bulut projesidir.

## Proje Özeti
Bu projede, yerel ortamda (WordPress/WooCommerce tabanlı) geliştirilen bir e-ticaret platformu, AWS bulut altyapısına taşınmış ve yüksek erişilebilir bir mimari ile yeniden yapılandırılmıştır. Sistem, gelen trafik yüküne göre otonom olarak kendi kendini ölçekleyebilen bir kapasiteye sahiptir.

## Kullanılan Teknolojiler ve AWS Servisleri
* **İşlem İş Yükü:** AWS EC2 (Ubuntu, Apache, PHP)
* **Veritabanı Katmanı:** AWS RDS (MySQL)
* **Yük Dengeleme:** AWS Application Load Balancer (ALB)
* **Otomatik Ölçeklendirme:** AWS Auto Scaling Group (ASG) & Launch Templates
* **Güvenlik:** AWS Security Groups 

## Mimari Özellikler
1. **Otonom Ölçeklendirme:** Ortalama CPU kullanımı %50'yi aştığında, sistem otomatik olarak AMI üzerinden yeni EC2 sunucuları üreterek Load Balancer hedeflerine ekler. Yük azaldığında ise fazla sunucuları güvenli bir şekilde sonlandırır.
2. **Ağ İzolasyonu:** RDS veritabanı dış internete kapatılmış, sadece e-ticaret sunucularının bulunduğu Güvenlik Grubu üzerinden erişime izin verilerek veri güvenliği maksimize edilmiştir.
3. **Kesintisiz Erişim:** Tüm ziyaretçi trafiği tek bir sunucu IP'si yerine, trafiği birden fazla erişilebilirlik alanına dağıtan Application Load Balancer üzerinden karşılanmaktadır.

## Bağlantılar
* **Canlı Sistem (Load Balancer DNS):** http://ec2-3-133-100-67.us-east-2.compute.amazonaws.com/
* **Proje Sunum Videosu:** https://drive.google.com/drive/u/0/folders/1WNYOpuxZn-Ga60_xAiZYIOVon6rZ9hwY

