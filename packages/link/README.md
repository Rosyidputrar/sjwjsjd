# link

Yang menyambungkan `griphub` dengan perangkat lain. Tanpa tampilan, jadi bisa diuji tanpa terminal.

| Bagian | Isi |
|---|---|
| `src/hp` | Protokol antara [layanan server](../server/README.md) dan [app Android](../../app/README.md): bentuk pesan, kode galat, versi, pairing dengan empat kata, dan tautan QR. App memakai salinannya di Dart, dan keduanya diperiksa dengan contoh yang sama di `test/fixtures/hp` |
| `src/client.ts`, `frame.ts`, `wire.ts`, `ssh.ts` | Sambungan ke agent GripHub di server untuk `griphub attach`: aliran JSONL, sambung ulang, dan SSH dengan identitas server yang dipin |
| `src/session.ts`, `project.ts`, `handoff.ts`, `helper.ts` | Serah terima chat untuk `griphub pull` dan `send`: membandingkan salinan per pesan, mengenali proyek di tiap perangkat, dan mencari rahasia sebelum dikirim |

Perintahnya sendiri ada di `packages/cli/src/link`. Rancangan dan buktinya di [rencana Tahap 3](../../docs/rencana-tahap-3.md). `core` dan `link` tidak boleh memakai `cli`.
