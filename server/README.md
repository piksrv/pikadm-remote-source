# Сервер подключения PIKADM — изменения

Сервер подключения PIKADM Remote (`hbbs`) собран из открытого
[rustdesk-server](https://github.com/rustdesk/rustdesk-server) **1.1.16**, коммит
[`73523b3`](https://github.com/rustdesk/rustdesk-server/commit/73523b3) («bump version»), с двумя нашими изменениями.
Лицензия — GNU AGPL-3.0, как у rustdesk-server.

`pikadm-server-changes.patch` — оба изменения в формате `git format-patch`:

1. **Защищённое TCP-подключение для клиентов, прошедших проверку** (`src/rendezvous_server.rs`).
2. **Смена ID устройства** (`src/database.rs`, `src/peer.rs`, `src/rendezvous_server.rs`).

## Как собрать

```bash
git clone https://github.com/rustdesk/rustdesk-server.git
cd rustdesk-server
git checkout 73523b3
git submodule update --init --recursive
git am /путь/к/pikadm-server-changes.patch
cargo build --release
```

Ключи сервера, адреса и настройки конкретной установки в репозиторий не входят.
