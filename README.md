# minishell

**minishell**, 42 İstanbul projesi kapsamında geliştirilmiş, basit bir Unix shell uygulamasıdır.

## Proje Amacı

Bu proje, temel Unix shell komutlarının kendi başına nasıl çalıştığını anlamak ve temel sistem çağrılarını kullanarak bir shell uygulaması geliştirmek amacıyla hazırlanmıştır.

## Özellikler

- Temel Unix komutlarını çalıştırabilme
- Komutları ardışık olarak çalıştırma (pipeline)
- Çevresel değişkenlerle çalışma (environment variables)
- Girdi/Çıktı yönlendirme (input/output redirection)
- Hata yönetimi ve basit sinyal yakalama

## Kurulum

1. Depoyu klonlayın:
   ```sh
   git clone https://github.com/keyiflerolsun/minishell.git
   cd minishell
   ```

2. Derleyin:
   ```sh
   make
   ```

## Kullanım

Derleme işlemi tamamlandıktan sonra:
```sh
./minishell
```
Shell içinde kendi komutlarınızı yazabilir ve çalıştırabilirsiniz.

## Gereksinimler

- gcc
- make
- Unix tabanlı işletim sistemi (Linux veya macOS tavsiye edilir)

