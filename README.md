<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img width="100%" src="assets/hero-light.svg" alt="Emre Üçbudak. Yazılım mühendisliği öğrencisi, .NET backend geliştirici. Altta bir isteğin FlashMediator içindeki yolu: Send, Behavior, HybridCache, Handler, PostgreSQL.">
</picture>

<br>

<p align="center">Karadeniz Teknik Üniversitesi'nde Yazılım Mühendisliği okuyorum. Ağırlıklı olarak .NET ile backend geliştiriyorum: API'ler, mikroservisler, modüler monolitler ve bunları birbirine bağlayan mesaj kuyrukları. Arayüz gerektiğinde React, .NET MAUI ve Flutter kullanıyorum.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/emre-%C3%BC%C3%A7budak-1b5587304/"><img width="48" height="48" src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" title="LinkedIn"></a>
  &nbsp;
  <a href="https://medium.com/@emreucbudak1905"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/medium-dark.svg"><img width="48" height="48" src="assets/medium-light.svg" alt="Medium" title="Medium"></picture></a>
  &nbsp;
  <a href="mailto:emreucbudak87@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=gmail&theme=dark"><img width="48" height="48" src="https://skillicons.dev/icons?i=gmail&theme=light" alt="E-posta" title="E-posta"></picture></a>
  &nbsp;
  <a href="https://www.instagram.com/emreucbudak/"><img width="48" height="48" src="https://skillicons.dev/icons?i=instagram" alt="Instagram" title="Instagram"></a>
</p>

<h2 align="center">FlashMediator</h2>

<p align="center">
  <a href="https://www.nuget.org/packages/FlashMediator"><img src="https://img.shields.io/nuget/v/FlashMediator?style=flat-square&label=NuGet&color=D9431E" alt="NuGet sürümü"></a>
  <a href="https://www.nuget.org/packages/FlashMediator"><img src="https://img.shields.io/nuget/dt/FlashMediator?style=flat-square&label=indirme&color=59636E" alt="NuGet indirme sayısı"></a>
</p>

CQRS tarzı .NET uygulamaları için yazdığım mediator kütüphanesi. NuGet'te yayında; aşağıdaki Licit ve TaskFlow projeleri de onu kullanıyor. 2.0.3 sürümünde pipeline daha az bellek ayırıyor: tek behavior'lı bir query'de 432 B yerine 184 B.

```bash
dotnet add package FlashMediator
```

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/benchmark-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/benchmark-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/benchmark-dark.svg">
  <img width="100%" src="assets/benchmark-light.svg" alt="İstek başına süre, 2.0.1 ve 2.0.3 karşılaştırması. Query, behavior yok: 154 ns yerine 80 ns. Query, 1 behavior: 282 yerine 93. Query, 3 behavior: 374 yerine 169. Command, 1 behavior: 325 yerine 119. L1 cache hit, 1 behavior: 333 yerine 174.">
</picture>

<sub>BenchmarkDotNet, .NET 10, tek makinede ölçüldü. Bellek değerleri ve ayrıntılar <a href="https://github.com/emreucbudak/FlashMediator#benchmark-201-vs-203">FlashMediator README'sinde</a>.</sub>

<h2 align="center">Projeler</h2>

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>Vettingo</h3>
      <p>Aday, işveren ve İK için işe alım platformu. İlan, başvuru, online sınav, mülakat ve teklif tek bir akışta ilerliyor. Backend, YARP gateway arkasında sekiz .NET mikroservisinden oluşuyor; web tarafı Next.js, mobil tarafı React Native.</p>
      <p>Geliştirmesi sürüyor, kaynak kodu kapalı.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/emreucbudak/LicitAPI">Licit</a></h3>
      <p>Mikroservis mimarili açık artırma platformu. Yedi servis bir YARP gateway'in arkasında çalışıyor; teklifler SignalR ile canlı akıyor, teklif ve cüzdan servisleri gRPC ile konuşuyor.</p>
      <p><a href="https://github.com/emreucbudak/LicitAPI">API</a> · <a href="https://github.com/emreucbudak/licit-frontend">Frontend</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/emreucbudak/TaskFlowAPI">TaskFlow</a></h3>
      <p>Şirket içi görev ve takım yönetimi için SaaS MVP. Sekiz modüllü bir monolit: plan bazlı özellikler, canlı sohbet, Stripe ile abonelik ve pgvector destekli bir asistan.</p>
      <p><a href="https://github.com/emreucbudak/TaskFlowAPI">API</a> · <a href="https://github.com/emreucbudak/TaskFlowApp">MAUI uygulaması</a> · <a href="https://github.com/emreucbudak/TaskFlow-Landing-Page">Web</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/emreucbudak/DefneAI">DefneAI</a></h3>
      <p>Terminalde çalışan AI asistanı. Ollama'dan OpenAI'a farklı sağlayıcılarla konuşuyor, dosya ve komut araçlarını kullanıyor; istersen uygulamadan önce onay istiyor, istersen tek başına ilerliyor.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/emreucbudak/ApiWar">ApiWar</a></h3>
      <p>Kendi API'lerini ve web uygulamalarını test etmek için komut satırı aracı. Yük, rate limit, form ve JWT oturum testlerini çalıştırıp raporluyor. Geliştirmesi sürüyor.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/emreucbudak/HotelReservationApi">Hotel Reservation</a></h3>
      <p>Onion mimaride otel rezervasyon API'si. Kupon ve puan sistemi, e-posta ile iki adımlı giriş, ödeme sonrası PDF fatura.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/emreucbudak/AssassinBullet">AssassinBullet</a></h3>
      <p>C# ve Avalonia ile yazdığım masaüstü uygulaması. HTTP isteği, yanıt kontrolü ve veri ayrıştırma adımlarını görsel editörde bloklarla birleştirip eşzamanlı çalıştırıyor.</p>
    </td>
  </tr>
</table>

<h2 align="center">Teknolojiler</h2>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs%2Cdotnet%2Cpostgres%2Credis%2Crabbitmq%2Cdocker%2Cgit%2Cpostman%2Cts%2Cjs%2Creact%2Cnextjs%2Ctailwind%2Cbootstrap%2Cflutter%2Cdart&perline=8&theme=dark">
  <img width="400" src="https://skillicons.dev/icons?i=cs%2Cdotnet%2Cpostgres%2Credis%2Crabbitmq%2Cdocker%2Cgit%2Cpostman%2Cts%2Cjs%2Creact%2Cnextjs%2Ctailwind%2Cbootstrap%2Cflutter%2Cdart&perline=8&theme=light" alt="C#, .NET, PostgreSQL, Redis, RabbitMQ, Docker, Git, Postman, TypeScript, JavaScript, React, Next.js, Tailwind CSS, Bootstrap, Flutter, Dart">
</picture>
</p>

<h2 align="center">GitHub aktivitesi</h2>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=emreucbudak&locale=tr&hide_current_streak=true&hide_border=true&background=00000000&ring=F0633F&fire=F0633F&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=F0633F&sideLabels=E6EDF3&dates=9198A1&stroke=3D444D">
  <img width="495" src="https://streak-stats.demolab.com?user=emreucbudak&locale=tr&hide_current_streak=true&hide_border=true&background=00000000&ring=D9431E&fire=D9431E&currStreakNum=1F2328&sideNums=1F2328&currStreakLabel=D9431E&sideLabels=1F2328&dates=59636E&stroke=D1D9E0" alt="GitHub katkı serisi">
</picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/emreucbudak/emreucbudak/output/snake.svg">
  <img width="100%" src="https://raw.githubusercontent.com/emreucbudak/emreucbudak/output/snake-light.svg" alt="Katkı grafiğinde ilerleyen yılan animasyonu">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/quote-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/quote-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/quote-dark.svg">
  <img width="100%" src="assets/quote-light.svg" alt="It's only after we've lost everything that we're free to do anything.">
</picture>
