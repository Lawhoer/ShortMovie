# Short Movie

Kısa filmleri keşfetmek ve izlemek için ASP.NET Core MVC ile geliştirilmiş bir web sitesi. Ziyaretçiler filmlere kategori, yönetmen veya ruh haline göre ulaşır; içerik ayrı bir admin panelinden yönetilir.

![Ana sayfa](screenshots/home.jpg)

## Tanıtım videosu

https://github.com/user-attachments/assets/d7bca2e4-782f-4d5a-b163-69cbe30cea6d

## Özellikler

**Site**

- Öne çıkan, ödüllü, önerilen, yeni, kısa ve uzun filmlerin listelendiği ana sayfa
- Kategori ve yönetmen sayfaları
- Seçilen ruh haline göre rastgele film öneren "Mood" sayfası
- Film sayfasında video oynatma ve yorum yapma
- İletişim formu ve bülten aboneliği
- Responsive tasarım

**Admin paneli**

- Film, kategori ve yönetmen ekleme, güncelleme, silme
- Yorumları ve gelen mesajları yönetme
- Arama, sayfalama ve kategori dağılım grafiği
- Cookie tabanlı oturum açma

## Ekran görüntüleri

| Kategoriler | Mood |
| --- | --- |
| ![Kategoriler sayfası](screenshots/categories.jpg) | ![Ruh haline göre film önerisi](screenshots/mood.jpg) |
| **Film sayfası** | **Admin paneli** |
| ![Film sayfası](screenshots/movie.jpg) | ![Admin panelinde film listesi](screenshots/admin.jpg) |

## Teknolojiler

- .NET 8, ASP.NET Core MVC
- Entity Framework Core 8 (Code First), MS SQL Server
- HTML, CSS, JavaScript, Bootstrap, Chart.js

## Mimari

Proje katmanlı mimari ve Repository Design Pattern ile yazıldı.

| Katman | Görevi |
| --- | --- |
| `EntityLayer` | Veritabanı varlıkları |
| `DataAccessLayer` | EF Core context, repository'ler, migration'lar |
| `BusinessLayer` | Servis arayüzleri ve iş kuralları |
| `ShortMovieUI` | Controller, view ve view component'ler |

## Kurulum

Gerekenler: [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), SQL Server ve `dotnet-ef` aracı (`dotnet tool install --global dotnet-ef --version 8.0.4`).

1. Repoyu klonla:

   ```bash
   git clone https://github.com/Lawhoer/ShortMovie.git
   cd ShortMovie
   ```

2. `DataAccessLayer/Concrete/Context.cs` içindeki bağlantı cümlesinde `Server` değerini kendi SQL Server adınla değiştir.

3. Veritabanını oluştur:

   ```bash
   dotnet ef database update --project DataAccessLayer --startup-project ShortMovieUI
   ```

4. Uygulamayı çalıştır:

   ```bash
   dotnet run --project ShortMovieUI --launch-profile http
   ```

5. `http://localhost:5159/MovieHome` adresini aç.

Veritabanı boş oluşur. Admin paneline (`/Admin/Login`) girmek için önce `Admins` tablosuna bir kullanıcı eklemen gerekir; filmleri panelden ekleyebilirsin.

> Bu proje öğrenme amaçlıdır. Admin şifreleri veritabanında düz metin olarak tutulduğundan, bu haliyle canlı ortamda kullanılmamalıdır.

## Geliştirenler

- [Eren Akıncı](https://github.com/Lawhoer)
- [Yunus Emre Maral](https://github.com/yunusemremaral)

Admin panelinin arayüzünde BootstrapDash'in [PolluxUI](https://www.bootstrapdash.com/product/polluxui/) şablonu kullanıldı.
