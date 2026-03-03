## 1. 前提条件：Ansibleのインストール

Linux環境（Ubuntu/Debian系）にAnsibleをインストールし、制御の準備をします。

### SSHの設定 (必要に応じて)

Ansibleは対象サーバーにSSH経由で接続するため、公開鍵認証の設定が必要です。

### インストール手順

以下のコマンドを実行してAnsibleをインストールします。

**標準リポジトリを使用する場合:**

```bash
sudo apt update
sudo apt install ansible
ansible --version
```

**最新版をインストールする場合 (PPAを利用):**

```bash
sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
ansible --version
```

---

## 2. 自動更新プレイブックの作成

`update_os.yml` という名前のファイルを作成し、パッケージを最新の状態に更新して、必要に応じてOSのアップグレードを行うスクリプトを記述します。

### `update_os.yml`

```yaml
---
- hosts: all
  become: true
  tasks:
    - name: パッケージキャッシュを更新し、全パッケージをアップグレード
      # 日々のパッチ適用はこれだけで十分です
      ansible.builtin.apt:
        update_cache: yes
        upgrade: dist
        autoremove: yes  # 不要になった古いパッケージを削除
        autoclean: yes

    - name: 再起動が必要か確認 (Debian/Ubuntu特有のファイル)
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_required_file

    - name: 再起動が必要な場合のみ実行
      ansible.builtin.reboot:
        msg: "カーネル更新等のためAnsibleにより再起動します"
      when: reboot_required_file.stat.exists

```

---

## 3. 自動実行の設定 (Cron)

LinuxやWSLの `cron` 機能を利用して、このプレイブックを定期的に実行するように設定します。

### 手順

1. **crontabの編集:**
```bash
crontab -e

```


2. **スケジュールの追加:**
毎日午前3時にアップデートを実行し、ログを記録するには以下の行を追加します。
```bash
0 3 * * * /usr/bin/ansible-playbook /path/to/update_os.yml >> /var/log/ansible-update.log 2>&1

```



---

### 💡 補足アドバイス

* **パスの指定:** `/path/to/update_os.yml` は、実際にファイルを保存したフルパスに置き換えてください。
* **権限の注意:** ログファイル `/var/log/ansible-update.log` への書き込み権限があることを確認してください。
* **OSアップグレードの頻度:** `do-release-upgrade` はOSのバージョン自体を上げる大きな変更です。本番環境ではこのタスクをコメントアウトし、慎重に行うことをお勧めします。

この構成で、特定の設定（特定のパッケージを除外するなど）を追加したい部分はありますか？

2. do-release-upgrade のリスク（重要）
do-release-upgrade はOSのメジャーバージョン（例: Ubuntu 22.04 → 24.04）を上げるコマンドです。これを自動（非対話）で実行するのは非常に危険です。
設定ファイルの競合が発生した際、自動で上書きされてサービスが動かなくなる可能性があります。
通常、日々の運用では apt upgrade（セキュリティパッチ適用）までにとどめ、OS自体のアップグレードは手動で計画的に行うのが一般的です。