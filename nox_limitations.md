# NOX limitasyon raporu

**Tarih** 11 Aralık 2026 · **Kapsam** Obsidian’ı etkileyen public NOX API’leri ve derleyici davranışları

## Güncel durum — NOX 2.9.0

Denetim kurulu macOS ARM64 derleyicisiyle LLVM ve QBE üzerinde yapıldı. `v2.9.0` kaynak revizyonu `cb2ce843d2161ad12b8f2fc0193de20fbdeaebca`. [Resmî yayın](https://github.com/mburakmmm/nox-lang/releases/tag/v2.9.0) · [Sürüm aralığı ve entegrasyonlar](docs/compatibility.md#nox-290-audit)

| Durum | 2.9.0 kanıtı | Obsidian’daki karar |
|---|---|---|
| Çözüldü · `trace` metot adı | 2.8.1 çakışmayı giderdi. `TraceProbe.trace()` iki backend’de derlendi ve `7` döndürdü. | 2.1.0 ile uyumlu `trace_event` ve `log(TRACE, …)` API’leri kullanılıyor. |
| Çözüldü · task zaman aşımı | `nox.tasks.with_timeout` iki backend’de `TaskTimeoutError` verdi ve kanal sonraki değeri taşıdı. | Task düzeyinde destek var. Worker tamamlanma süresi ayrı bir sözleşme gerektiriyor. |
| Yeni · worker sinyalleşmesi | Düz ve nesil tabanlı `Event` beklemeleri, zaman aşımı ve worker’dan sahibine sinyal iki backend’de geçti. | Handle sahibi kaynakları worker `join()` sonrasında bırakıyor. |
| Açık · thread kuyruğu ve kapanış | `try_send`, `try_recv` ve `close` için `UndefinedMethod`. Süre alan `join` için `ArgumentCountMismatch`. Bekleyen thread receive iptalinde sonuç iki backend’de de `0`. | Async dispatcher kapalı. Taşma muhasebesi, kanalın kapanırken boşalması ve süreli worker tamamlanması hâlâ doğrulanamıyor. |
| Çözüldü · stderr | `nox.terminal.write_raw` stdout’a yazıyor. 2.2.185’te belgelenen `nox.os.write_stderr` NOX 2.9.0 LLVM ve QBE’de ayrı stderr akışına yazdı ve kapalı tanıtıcıda yakalanabilir `OsError` üretti. | İsteğe bağlı `StderrSink` text ve JSONL çıktısını stderr’e yazıyor. Maskelenen alanlar ve sanitize hata doğrulandı. |
| Açık · dosya güvenliği ve kalıcılık | 2.9.0 public API incelemesinde köke bağlı no-follow append, fsync, akışlı dizin gezintisi veya süreçler arası rotasyon sözleşmesi bulunmadı. `truncate` mevcut dosyayı küçültüyor. | Dosya sink’i güvenilir dizin ve tek süreç sahipliği gerektiriyor. `flush()` kalıcı depolama garantisi vermiyor. |

Pozitif davranışları [2.9 probu](tests/capability/nox29_event_timeout.nox), thread tanılarını `bash scripts/run-async-capability-audit.sh` tekrar üretir. Yeni stderr yolu iki backend’de [çıktı ve redaksiyon](tests/capability/nox29_stderr_sink.nox) ve [yazma hatası](tests/capability/nox29_stderr_write_failure.nox) problarıyla denetlenir. [Thread API](https://github.com/mburakmmm/nox-lang/blob/v2.9.0/docs/stdlib/thread.md) · [OS API](https://github.com/mburakmmm/nox-lang/blob/v2.9.0/docs/stdlib/os.md) · [Dosya API](https://github.com/mburakmmm/nox-lang/blob/v2.9.0/docs/stdlib/fs.md)

## Tarihsel denetim — 1 Aralık 2026

Resmî macOS ARM64 arşiviyle **NOX 2.2.132** (`d7b3ae3eb42fa90a86fae17e6274fe6c8eb07137`) LLVM ve QBE’de sınandı. Arşiv SHA-256 özeti `a19ec2e0a08bf802d05e1a28e94e7e8b74f3b1a2d6cd99b148c57b98eeee784f`. **2.2.133** kaynak etiketi de incelendi. Denetim sırasında bu etiketin yayını taslaktı ve aşağıda kullanılan thread, terminal ve dosya API’lerinin kaynakları 2.2.126’dan beri değişmemişti. Obsidian’ın üç platformlu CI kanıtı 2.2.126’ya aittir. [NOX 2.2.132 yayını](https://github.com/mburakmmm/nox-lang/releases/tag/v2.2.132) · [Kaynak karşılaştırması](https://github.com/mburakmmm/nox-lang/compare/v2.2.126...v2.2.133) · [Obsidian CI](https://github.com/mburakmmm/obsidian/actions/runs/46459829995)

## 1. Async dispatcher’ı engelleyen bulgular

| Eksiklik | 2.2.132 kanıtı | Obsidian’daki etkisi |
|---|---|---|
| Beklemeden kanal işlemleri | `try_send(value)` ve `try_recv()` için `UndefinedMethod`. `await` olmadan `send(value)` için `TypeMismatch`. | Senkron log çağrısı tek işlemle kaydın kabul edildiğini veya kuyruğun dolu olduğunu belirleyemiyor. Taşma politikaları kesin muhasebeyle uygulanamıyor. |
| Kanal kapanışı | `ThreadChannel.close()` için `UndefinedMethod`. Public API, kapanış sonrası boşaltma ve bekleyen gönderici/alıcıları uyandırma davranışı tanımlamıyor. | Dispatcher, yeni kayıtları durdurup kabul edilmiş kayıtları boşaltacak ve bekleyen worker’ı uyandıracak kanal sözleşmesine sahip değil. |
| Süreli worker tamamlanması | `ThreadHandle.join(timeout)` için `ArgumentCountMismatch: 'join' takes no arguments`. | `close(timeout)` için zaman aşımı ve gerçek worker tamamlanması ayrı ayrı gözlenemiyor. Kaynaklar tamamlanana kadar worker’a ait kalmalı. |
| Thread alıcısının iptali | Boş `ThreadChannel[int]` üzerinde bekleyen worker iptal edildiğinde prob `0` döndü. Karşılaştırma probunda `Channel[int]` task’ı `CancelledError` yakaladı ve kanal sonraki `7` değerini iletti. | `0` geçerli kanal verisi. Thread alıcısında bu değer üzerinden iptal ile kaydı ayırt etmek mümkün olmuyor. |

[NOX thread API’si](https://github.com/mburakmmm/nox-lang/blob/v2.2.132/docs/stdlib/thread.md) · [İptal sözleşmesi](https://github.com/mburakmmm/nox-lang/blob/v2.2.132/docs/language/concurrency.md#cancellation) · [Obsidian’ın async kabul koşulları](docs/decisions/0011-async-dispatch-no-go.md#upstream-acceptance-criteria)

İşlevsel kabul ölçütleri, atomik beklemesiz gönderimin başarı, dolu ve kapalı durumlarını ayırması; kapanışın bekleyenleri uyandırıp tamponun sonunu açıkça bildirmesi; süreli beklemenin ardından worker handle’ının sonraki `join()` için geçerli kalmasıdır. Testler gerçek üretici örtüşmesini, kapanış yarışlarını ve LLVM/QBE’de kesin kayıt muhasebesini kapsamalı.

### Yeniden üretme

Aşağıdaki komutları NOX 2.2.132 ile çalıştır. İlk üç kontrol her backend’de çıkış kodu `1` verir. Son üç prob çıkış kodu `0` ile sırasıyla `-1 7`, `0` ve `7` yazdırır. Son prob sınıf nesnesi taşımanın iki backend’de de çalıştığını doğrular.

```sh
for backend in llvm qbe; do
  noxc check --backend "$backend" tests/capability/async_try_send.nox
  noxc check --backend "$backend" tests/capability/async_sync_send.nox
  noxc check --backend "$backend" tests/capability/async_timed_join.nox
  noxc run --backend "$backend" tests/capability/async_task_recv_cancel.nox
  NOX_POOL_WORKERS=4 noxc run --backend "$backend" tests/capability/async_thread_recv_cancel.nox
  noxc run --backend "$backend" tests/capability/async_record_channel.nox
done
```

Kanal kapanışı ve beklemeden alma için ilk satırı iki ayrı `.nox` dosyasına yaz. Her dosyaya çağrılardan birini ekle ve `noxc check --backend llvm` veya `--backend qbe` ile kontrol et. Tanıda ilgili metot adı ve `only send/recv` görünür.

```nox
q: ThreadChannel[int] = ThreadChannel[int](1)
q.close()
q.try_recv()
```

## 2. Terminal ve dosya API’lerindeki eksiklikler

| Eksiklik | Kanıt | Obsidian’daki etkisi |
|---|---|---|
| stderr’e hedefli yazma | Denenen `nox.terminal.write_raw("probe", 2)` çağrısı LLVM ve QBE’de `ArgumentCountMismatch` verdi. Public imza tek argüman alır ve stdout’a yazar. | Logları stderr’e yönlendiren terminal sink’i kapalı. [Terminal API’si](https://github.com/mburakmmm/nox-lang/blob/v2.2.132/docs/stdlib/terminal.md) |
| Kök dizine bağlı, no-follow append | Public `open_append(path)` yalnızca yol alıyor. Belgelerde dizin tanıtıcısına göre açma, no-follow seçeneği veya `lstat` yok. Bu bulgu API incelemesine dayanıyor. | Yol kontrolü ile açılış arasındaki değişiklikleri kapsayan bir garanti verilemiyor. Dosya sink’i için uygulamanın denetimindeki güvenilir dizin gerekiyor. [Dosya API’si](https://github.com/mburakmmm/nox-lang/blob/v2.2.132/docs/stdlib/fs.md) |
| Kalıcı depolamaya eşitleme | `FileWriter` unbuffered `write` ve `close` sağlar. Public API’de `fsync` eşdeğeri belgelenmiyor. | Obsidian `flush()` işlemi kalıcı depolama garantisi vermiyor. [Dosya API’si](https://github.com/mburakmmm/nox-lang/blob/v2.2.132/docs/stdlib/fs.md#streaming-large-files) |
| Akışlı dizin listeleme | `read_dir(path) -> list[str]` dizin adlarının listesini tek çağrıda oluşturuyor. | Retention, işlediği giriş sayısını sınırlıyor. Stdlib’in ilk liste tahsisi için üst sınır koyamıyor. [Dosya API’si](https://github.com/mburakmmm/nox-lang/blob/v2.2.132/docs/stdlib/fs.md#querying) |
| Çok süreçli rotasyon için sahiplik | `write_string_atomic` sabit `.nox-tmp` son eki kullanıyor. İncelenen dosya API’si süreçler arası rotasyon sahipliği sözleşmesi tanımlamıyor. | Bir aktif log yolunu tek süreç sahipleniyor. [Dosya sink sözleşmesi](docs/operations.md) |

Stderr tanısını tekrar üretmek için `import nox.terminal` ve `nox.terminal.write_raw("probe", 2)` satırlarını bir dosyaya yazıp `noxc check` çalıştır. Dosya hata yolu için mevcut Linux/macOS probu sıfır `RLIMIT_FSIZE` ile açılış sonrası yazma reddini doğrular. Bu deneyde ENOSPC, kısmi yazma ve elektrik kesintisi sınanmadı. [Yazma hatası probu](tests/capability/file_write_limit.nox)

## 3. Dil kısıtı ve kapanan eski bulgular

**`trace` sınıf metodu çakışması (2.8.1’de düzeltildi).** 2.1.0’da LLVM sembol yeniden tanımı oluşuyordu. 2.2.132’de aşağıdaki sınıf iki backend’de tip denetiminde `DuplicateDefinition` ile reddediliyordu. Obsidian TRACE seviyesi için `trace_event` ve `log(TRACE, …)` sunuyor. [Obsidian API kararı](docs/decisions/0019-stable-api-promotion.md)

```nox
class Probe:
    def trace(self) -> int:
        return 1
print(Probe().trace())
```

| Eski bulgu | Doğrulanan durum |
|---|---|
| Varsayılan QBE derlemesinde sınıf tipli `ThreadChannel` reddi | 2.1.0’da görüldü. Sınıf taşıma probu 2.2.132’de LLVM ve QBE ile geçti. |
| Paket adıyla proje kökünden içe aktarma ve maksimum sonlu `float` literalini formatlama | 2.1.0’da hata veriyordu. Her iki prob 2.2.107 ile geçti. |
| Aynı paketin farklı takma adlarında `LogFilter` protokolünün iki kez kaydedilmesi | 2.2.107’de `DuplicateDefinition` yeniden üretildi. 2.2.126’da aynı fixture LLVM ve QBE ile geçti. [Tüketici probu](tests/fixtures/consumer_dual_alias.nox) |

Önceki denetimler, `Task.wait(ms)` sarmalayıcıları ve tarihsel tanılar için [30 Kasım raporu](https://github.com/mburakmmm/obsidian/blob/553de07/nox_limitations.md) ve [uyumluluk kaydı](docs/compatibility.md).
