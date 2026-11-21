---
date:
  created: 2026-12-05
slug: i-use-nixos-and-nix-btw
---
# I use Nix/NixOS btw

これは[mstdn.maud.io Advent Calendar 2026](https://adventar.org/calendars/12809) 5日目の記事です  

一年早すぎます......

今年の5月から使い始めた、Nix/NixOSについて書きます。

<!-- more -->

<figure markdown="span">

![NixOS with KDE Plasma](../../assets/images/i-use-nixos-and-nix-btw/thinkpad-e14-gen-6.webp)

<figcaption>NixOS with KDE Plasma</figcaption>

</figure>

<figure markdown="span">

![Nix on Ubuntu](../../assets/images/i-use-nixos-and-nix-btw/eq12.webp)

<figcaption>Nix on Ubuntu</figcaption>

</figure>

この壁紙は、スクリーンショットを撮るために収録されているものから選んだのですが、26.04に収録されている壁紙はこれまでより好みです。

<div class="grid cards" markdown>
- [Resolute Raccoon 26.04 Wallpaper Competition](https://discourse.ubuntu.com/t/resolute-raccoon-26-04-wallpaper-competition/73131/151)

    ---

    ![](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/3/b/3b3270dae598331eb89196b642730222e803b24f.jpeg){: style="height:350px; width: 700px"}

    CC BY-SA 4.0 Category : Mascot Theme Name : Ask a friend

    ![](https://ubuntucommunity.s3.dualstack.us-east-2.amazonaws.com/optimized/3X/b/e/be7e4cc6ef7ce95e285337634be009b70561d719_2_32x32.png){: style="height:30px; width:30px"}
</div>

## 出会い

2024/11にdotfiles盆栽を始めた時に[Home Manager](https://home-manager.dev/)を知ったことです  
しかし、その時はmiseとShell scriptというシンプルな構成を採用しました。  
続くか分からない盆栽に、学習曲線が高いことで名高いNixを採用する胆力がなかったのだと思います。

2025年になり、同僚が社内WikiにNixについて記載していることを知りました。  
話を聞き、それ以来どこか気になる存在になりました。

2026年になり、Linux laptopが欲しいとなり、全く触ったことがないDistributionにしようと考え、NixOSを使い始めました。  
VMなどを経由せずにいきなり実機で入門したわけで、上述の同僚からは「ぶっ飛んでいますね！」と言われました。  
Linux laptopは平日に使用しているのですが、使わざるを得ない環境に身を置くことで、普段使いするのに困らないぐらいの理解に到達したと思います。

## 構成

以下のように[Flakes](https://wiki.nixos.org/wiki/Flakes)を使用した、おそらく定番の`hosts/` + `home(s)/` + `modules/`を採用しています。  
`homes/`ではなく`home/`なのは、複数マシンでもユーザーは私しかいないためです。

```zsh
◎ nix shell nixpkgs#tree                                                                       □ dotfiles △⎪●◦◌◦◃◈⎥ 68% ↓ 16:04

[ekishoutv@thinkpad-e14-gen-6:~/dotfiles]$ tree
.
├── flake.lock
├── flake.nix
├── home
│   ├── default.nix # Distributionを問わない共通の定義
│   └── ubuntu.nix # Distribution固有の定義
├── hosts
│   └── thinkpad-e14-gen-6
│       ├── default.nix # マシン固有のシステムレベルの定義
│       └── hardware-configuration.nix # NixOSが生成する
├── mise.toml # Package更新などのTask
├── modules # 設定込みのPackage。設定不要なものは`home/*.nix`で定義する。
│   ├── bitwarden.nix
│   ├── ghostty.nix
│   ├── mise.nix
│   ├── obsidian.nix
│   ├── starship.nix
│   ├── zed.nix
│   └── zsh.nix
├── nix-apparmor # AppArmorが使用されている環境でElectronアプリをSandboxなしで起動できるようにする
└── setup-nix-on-non-nixos.sh
```

詳細は以下から確認できます

<div class="grid cards" markdown>
- [ekishouTV/dotfiles](https://github.com/ekishouTV/dotfiles)

    ---

    ![](https://opengraph.githubassets.com/398f7a991beac403847c74e2e240c78e480972a08f175e405938d353137daa57/ekishouTV/dotfiles){: style="height:350px; width: 700px"}

    Nix · ★ 0

    ![](https://github.com/favicon.ico){: style="height:30px; width:30px"}
</div>

## 嬉しいところ

### 再現性

NixのPackageは以下の通り、Git repositoryとして管理されています。

<div class="grid cards" markdown>
- [GitHub - NixOS/nixpkgs at nixos-unstable](https://github.com/NixOS/nixpkgs/tree/nixos-unstable)

    ---

    ![](https://repository-images.githubusercontent.com/4542716/db161f80-7b49-11e9-9814-cf4d7cae408c){: style="height:350px; width: 700px"}

    Nix Packages collection & NixOS. Contribute to NixOS/nixpkgs development by creating an account on GitHub.

    ![](https://github.githubassets.com/favicons/favicon.svg){: style="height:30px; width:30px"}
</div>

Flakesでは`flake.lock`により、任意のCommit（rev）をHEADにすることができます。

```nix
    "nixpkgs": {
      "locked": {
        "lastModified": 1794619344,
        "narHash": "sha256-WVPEUiLTynpn2quV5A9tM/PNRpJzcxWY0nyOTjkb8zM=",
        "owner": "NixOS",
        "repo": "nixpkgs",
        "rev": "6f173c330b0fe1a22fd15cf5528538103f0b0a08",
        "type": "github"
      },
      "original": {
        "owner": "NixOS",
        "ref": "nixpkgs-unstable",
        "repo": "nixpkgs",
        "type": "github"
      }
    },
```

この仕組みによって、Buildが成功する場合はすべてのPackageが完全に同一であることが保証されます。

### システムやアプリの設定が定義できる

#### システムレベル

[hosts/thinkpad-e14-gen-6/default.nix](https://github.com/ekishouTV/dotfiles/blob/main/hosts/thinkpad-e14-gen-6/default.nix)には以下のような設定が定義されています。

- systemd service
- Timezone
- Locale
- Input method
- フォント
- 生体認証

[home/ubuntu.nix](https://github.com/ekishouTV/dotfiles/blob/main/home/ubuntu.nix)には以下のような設定が定義されています

- GNOME
- GNOME Extensions（まだ移行できていないためコメントアウトされています）
- Dockにピン留めするアプリ

#### アプリレベル

!!! info  
	アプリレベルの設定の多くはHome Managerが提供しています

アプリには関してはNixで直接設定しているもの、[アプリ固有の設定ファイルをHome Managerでシンボリックリンクを生成しているもの](https://github.com/ekishouTV/dotfiles/blob/24680fa140cfd0219851afc5b0324434d08a67e8/home/default.nix#L26)とこれらを組み合わせているものがあります。  
CLIツールは引き続きmiseで管理しているため、その設定ファイルなどがシンボリックリンクされています。

---

Nixで直接設定している代表はZshです

```zsh
{
  programs.zsh = {
    enable = true;
    autosuggestion.enable = true;
    syntaxHighlighting.enable = true;
    initContent = "stty -ixon";
  };
}
```

上記の設定と[mise](https://github.com/ekishouTV/dotfiles/blob/main/modules/mise.nix)と[Starship](https://github.com/ekishouTV/dotfiles/blob/main/modules/starship.nix)の`enableZshIntegration = true;`のみで以下のような`~/.zshrc`が生成されます

```zsh
typeset -U path cdpath fpath manpath
for profile in ${(z)NIX_PROFILES}; do
  fpath+=($profile/share/zsh/site-functions $profile/share/zsh/$ZSH_VERSION/functions $profile/share/zsh/vendor-completions)
done

HELPDIR="/nix/store/5axmk0j6cvnl62lwzr91by3ymxjdpriz-zsh-5.9.2/share/zsh/$ZSH_VERSION/help"

autoload -U compinit && compinit
source /nix/store/zf3101i4gzkbr36jzdrrw831n6cl8x7f-zsh-autosuggestions-0.7.1/share/zsh-autosuggestions/zsh-autosuggestions.zsh
ZSH_AUTOSUGGEST_STRATEGY=(history)


# History options should be set in .zshrc and after oh-my-zsh sourcing.
# See https://github.com/nix-community/home-manager/issues/177.
HISTSIZE="10000"
SAVEHIST="10000"

HISTFILE="/home/ekishoutv/.zsh_history"
[[ -d ${HISTFILE:h} ]] || mkdir -p "${HISTFILE:h}"

# Set shell options
set_opts=(
  HIST_FCNTL_LOCK HIST_IGNORE_DUPS HIST_IGNORE_SPACE SHARE_HISTORY
  NO_APPEND_HISTORY NO_EXTENDED_HISTORY NO_HIST_EXPIRE_DUPS_FIRST
  NO_HIST_FIND_NO_DUPS NO_HIST_IGNORE_ALL_DUPS NO_HIST_SAVE_NO_DUPS
)
for opt in "${set_opts[@]}"; do
  setopt "$opt"
done
unset opt set_opts

stty -ixon
if [[ $TERM != "dumb" ]]; then
  eval "$(/nix/store/s2q4la6pr2pwiykysnqy58q4nwdd2pjj-starship-1.27.0/bin/starship init zsh)"
fi

eval "$(/nix/store/gxrd0qbzc852ymd551kd893yxs9ja9i9-mise-2026.10.17/bin/mise activate zsh)"

if [[ -r "$GHOSTTY_RESOURCES_DIR"/shell-integration/zsh/ghostty-integration ]]; then
  source "$GHOSTTY_RESOURCES_DIR"/shell-integration/zsh/ghostty-integration
fi

source /nix/store/hriiz3qrlwlqpg6px2h28bmkm85dz45c-zsh-syntax-highlighting-0.8.0/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
ZSH_HIGHLIGHT_HIGHLIGHTERS=(main)


```

[programs.zsh.initContent](https://search.nixos.org/options?channel=unstable&query=initcontent&source=home_manager&type=options#show=home-manager-option%253Aprograms.zsh.initContent)を使用すると、設定項目として存在しない任意の処理を追加することができます。  
`~/.zshrc`のように、非構造化設定ファイルを構造化ファイルで管理できることが嬉しいです。

### Rollbackができる

Nixには世代という概念が存在し、`(nixos-rebuild|home-manager) switch`を実行すると世代が作成されます。  
この世代を行き来することができます

```zsh
◄ 23s ⋈┈◎ nixos-rebuild list-generations                                                       □ dotfiles △⎪●◦◌◦◃◈⎥ 52% ↑ 12:08
Generation  Build-date           NixOS version           Kernel   Configuration Revision  Specialisation  Current
46          2026-11-21 10:46:16  26.11.20261114.6f173c3  6.18.63  Unknown                 []              True
45          2026-11-14 12:25:18  26.11.20261107.fe7b11d  6.18.60  Unknown                 []              False
44          2026-11-07 12:13:58  26.11.20261031.6f763a8  6.18.59  Unknown                 []              False
43          2026-10-31 16:43:32  26.11.20261026.02a188d  6.18.58  Unknown                 []              False
42          2026-10-24 19:05:12  26.11.20261020.02c087f  6.18.57  Unknown                 []              False
41          2026-10-24 16:09:46  26.11.20261010.27104fb  6.18.55  Unknown                 []              False
40          2026-10-17 13:21:37  26.11.20261010.27104fb  6.18.55  Unknown                 []              False
```

上記の状態で`sudo nixos-rebuild switch --flake .#thinkpad-e14-gen-6 --rollback`を実行すると、46から45に切り替わります。  
`--rollback`を外して実行すると46に戻ります。意図しない挙動が発生した際の切り分けなどに便利です。

Home Managerも同様（`home-manager switch --flake .#thinkpad-e14-gen-6 --rollback`）にRollbackできます

```zsh
⋈┈◎ home-manager generations                                                                   □ dotfiles △⎪●◦◌◦◃◈⎥ 53% ↑ 12:09
2026-11-09 17:23 : id 48 -> /nix/store/1hnk4jbr1jqddiaqz1hh4jp83dzz15kq-home-manager-generation (current)
2026-11-07 13:38 : id 47 -> /nix/store/y8lwh78m9h7kjgllikn4fg5i267y1521-home-manager-generation
2026-10-31 17:30 : id 46 -> /nix/store/h3hv62q6ca8xhl75gciq2iq7zqc412jq-home-manager-generation
2026-10-24 19:12 : id 45 -> /nix/store/62rzvcbyr96a40i3ff70f0qdmziyhswh-home-manager-generation
2026-10-17 14:17 : id 44 -> /nix/store/2qpl63lqhv0d83k5dlryz1nfwxny6w4v-home-manager-generation
```

## トレードオフ

異口同音。上述した再現性やRollbackが可能な仕組み上、`/nix/`のストレージ使用量が多いところかと思います。  
私の構成だと、NixOSだと50 ~ 60GiBぐらい、Non-NixOSだと15 ~ 20GiBぐらいです。  
30日間世代を残している場合でこれです

それでも、再現性と完全なRollbackができるという魅力が勝っています。

## 運用

以下のように[mise task](https://github.com/ekishouTV/dotfiles/blob/24680fa140cfd0219851afc5b0324434d08a67e8/mise.toml)でinputを更新します

```zsh
◎ mise run update-nixpkgs                                                                      □ dotfiles △⎪●◦◌◦◃◈⎥ 26% ↓ 10:33
[update-nixpkgs] $ minimum_release_age=$(date -u -d "${usage_minimum_release_age?} days ago" +%Y-%m-%dT%H:%M:%SZ)
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
warning: updating lock file "/home/ekishoutv/dotfiles/flake.lock":
• Updated input 'nixpkgs':
    'github:NixOS/nixpkgs/fe7b11d08e21618be34f23776fa173af6eb8d2f1?narHash=sha256-3u1%2B7Bg4sFVFqRuixpQex%2BD/IVbFa1QbfxvCHW%2B3Wgo%3D' (2026-11-07)
  → 'github:NixOS/nixpkgs/6f173c330b0fe1a22fd15cf5528538103f0b0a08?narHash=sha256-WVPEUiLTynpn2quV5A9tM/PNRpJzcxWY0nyOTjkb8zM%3D' (2026-11-14)

                                                                                                                        ▴334▿258
◄ 41s ◎ mise run update-home-manager                                                           □ dotfiles △⎪●◦◌◦◃◈⎥ 26% ↓ 10:34
[update-home-manager] $ minimum_release_age=$(date -u -d "${usage_minimum_release_age?} days ago" +%Y-%m-%dT%H:%M:%SZ)
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
warning: updating lock file "/home/ekishoutv/dotfiles/flake.lock":
• Updated input 'home-manager':
    'github:nix-community/home-manager/e6614833934232af01c851cae56d34d091b28b36?narHash=sha256-ONwX3HxEviX9E/AX1fjsFQzCtevsiFuKEVS/eD5aSZo%3D' (2026-11-06)
  → 'github:nix-community/home-manager/a9752a621164e9f84eb2a15858f1d54fd3cedab8?narHash=sha256-jmaqtyhtPFNgK52WZo33PRvNPPs8AjOWBeCc07nTAM8%3D' (2026-11-09)

                                                                                                                        ▴334▿258
◄ 8s ◎ mise run update-hazkey                                                                  □ dotfiles △⎪●◦◌◦◃◈⎥ 25% ↓ 10:35
[update-hazkey] $ minimum_release_age=$(date -u -d "${usage_minimum_release_age?} days ago" +%Y-%m-%dT%H:%M:%SZ)
warning: Git tree '/home/ekishoutv/dotfiles' is dirty

                                                                                                                        ▴334▿258
◄ 2s ◎ nix flake metadata                                                                      □ dotfiles △⎪●◦◌◦◃◈⎥ 25% ↓ 10:35
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
Resolved URL:  git+file:///home/ekishoutv/dotfiles
Path:          /nix/store/k60ypwxlbz712wnimycbdgyaaf1x5f8v-source
Revision:      fbfe6b55895833d688ea583c7dcc2320922fee6a-dirty
Last modified: 2026-11-14 17:51:09
Fingerprint:   694f769aeeed5ded424cca99913713b9dd27c076f9b749bc528ec9f151cb96fa
Inputs:
├───home-manager: github:nix-community/home-manager/a9752a621164e9f84eb2a15858f1d54fd3cedab8?narHash=sha256-jmaqtyhtPFNgK52WZo33PRvNPPs8AjOWBeCc07nTAM8%3D (2026-11-09 21:36:34)
│   └───nixpkgs follows input 'nixpkgs'
├───nix-hazkey: github:aster-void/nix-hazkey/e710ae52fed20d038bc2814abc5e5c5442fa9007?narHash=sha256-3Seikk2e7WoFCt0YLtFtVI7jXy32sH6pKsuQ34n72dU%3D (2026-09-25 04:58:33)
│   ├───home-manager follows input 'home-manager'
│   └───nixpkgs follows input 'nixpkgs'
└───nixpkgs: github:NixOS/nixpkgs/6f173c330b0fe1a22fd15cf5528538103f0b0a08?narHash=sha256-WVPEUiLTynpn2quV5A9tM/PNRpJzcxWY0nyOTjkb8zM%3D (2026-11-14 01:22:24)
```

### NixOS

Buildし、更新されたPackageを確認します。

```zsh
⋈┈◎ sudo nixos-rebuild build --flake .#thinkpad-e14-gen-6                                      □ dotfiles △⎪●◦◌◦◃◈⎥ 25% ↓ 10:36
building the system configuration...
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
Done. The new configuration is /nix/store/kczr2wzl4jag313g59vzrxakwf73x9jg-nixos-system-thinkpad-e14-gen-6-26.11.20261114.6f173c3

◎ nix store diff-closures /run/current-system/ result/                                         □ dotfiles △⎪●◦◌◦◃◈⎥ 24% ↑ 11:46
abseil-cpp: -692.3 KiB
adwaita-icon-theme: 50.0 → 51.0, -278.6 KiB
at-spi2-core: 2.60.6 → 2.62.0
attica: 6.31.0 → 6.32.0
aurorae: 6.8.2 → 6.8.3
baloo: 6.31.0 → 6.32.0, 227.9 KiB
bcachefs-tools: -13.3 KiB
bluedevil: 6.8.2 → 6.8.3
bluez-qt: 6.31.0 → 6.32.0
breeze: 6.8.2, 6.8.2-qt5 → 6.8.3, 6.8.3-qt5
breeze-gtk: 6.8.2 → 6.8.3
breeze-icons: 6.31.0 → 6.32.0, 58.0 KiB
brltty: 536.7 KiB
brotli: 1.2.0 → 1.2.1
btrfs-progs: 7.1 → 7.3, -155.2 KiB
bubblewrap: 0.12.0 → 0.13.1
cairo: 1.18.4 → 1.18.6, -247.5 KiB
curl: 8.22.0 → 8.23.0, -207.8 KiB
dconf: 0.49.0 → 51.0, 19.1 KiB
ddcutil: 2.2.7 → 3.0.2, 182.7 KiB
discover: 6.8.2 → 6.8.3
drkonqi: 6.8.2 → 6.8.3
ethtool: 7.1 → 7.2
ffmpeg: -549.0 KiB
ffmpeg-headless: -508.0 KiB
firefox: 159.0.1 → 160.0
firefox-unwrapped: 159.0.1 → 160.0, 6.0 MiB
frameworkintegration: 6.31.0 → 6.32.0
freerdp: 3.32.2 → 3.33.0, 283.7 KiB
freetype: -87.8 KiB
fribidi: 1.0.17 → 1.0.18
gd: -87.9 KiB
gdb-host-cpu-only: 211.9 KiB
glib: 2.88.3 → 2.90.0, 15.6 KiB
glib-networking: 2.80.1 → 2.90.0, 58.5 KiB
gnome-desktop: 44.5 → 51.0, -226.5 KiB
gnome-settings-daemon: 50.1-gsettings → 51.0-gsettings
gnutls: -163.4 KiB
gsettings-desktop-schemas: 50.1 → 51.0, 584.3 KiB
gst-plugins-bad: 1.28.7 → 1.28.8, 8.6 KiB
gst-plugins-base: 1.28.7 → 1.28.8, -75.5 KiB
gst-plugins-good: 1.28.7 → 1.28.8
gstreamer: 1.28.7 → 1.28.8, -11.7 KiB
gtk4: 4.22.4 → 4.24.0, 1.2 MiB
hazkey-server: -25.6 KiB
hunspell: 1.7.3 → 1.7.5, -298.8 KiB
initrd-linux: 6.18.60 → 6.18.63, -193.6 KiB
jansson: 2.15.0 → 2.15.1
json-c: 0.18 → 0.19, 15.6 KiB
kactivitymanagerd: 6.8.2 → 6.8.3
karchive: 6.31.0 → 6.32.0, 38.7 KiB
kauth: 6.31.0 → 6.32.0
kbd: 90.7 KiB
kbookmarks: 6.31.0 → 6.32.0
kcalendarcore: 6.31.0 → 6.32.0, 38.5 KiB
kcmutils: 6.31.0 → 6.32.0, -72.3 KiB
kcodecs: 6.31.0 → 6.32.0
kcolorscheme: 6.31.0 → 6.32.0
kcompletion: 6.31.0 → 6.32.0
kconfig: 6.31.0 → 6.32.0
kconfigwidgets: 6.31.0 → 6.32.0, 16.2 KiB
kcontacts: 6.31.0 → 6.32.0, -43.0 KiB
kcoreaddons: 6.31.0 → 6.32.0, 63.0 KiB
kcrash: 6.31.0 → 6.32.0
kdav: 6.31.0 → 6.32.0, 11.1 KiB
kdbusaddons: 6.31.0 → 6.32.0
kde-cli-tools: 6.8.2 → 6.8.3
kde-gtk-config: 6.8.2 → 6.8.3, -88.0 KiB
kdeclarative: 6.31.0 → 6.32.0
kdecoration: 6.8.2 → 6.8.3
kded: 6.31.0 → 6.32.0
kdeplasma-addons: 6.8.2 → 6.8.3, -30.9 KiB
kdesu: 6.31.0 → 6.32.0
kdnssd: 6.31.0 → 6.32.0
kdoctools: 6.31.0 → 6.32.0
kfilemetadata: 6.31.0 → 6.32.0, 32.4 KiB
kglobalaccel: 6.31.0 → 6.32.0
kglobalacceld: 6.8.2 → 6.8.3
kguiaddons: 6.31.0 → 6.32.0
kholidays: 6.31.0 → 6.32.0, 9.8 KiB
ki18n: 6.31.0 → 6.32.0
kiconthemes: 6.31.0 → 6.32.0
kidletime: 6.31.0 → 6.32.0
kimageformats: 6.31.0 → 6.32.0, 58.5 KiB
kinfocenter: 6.8.2 → 6.8.3
kio: 6.31.0 → 6.32.0, 391.8 KiB
kirigami: 6.31.0 → 6.32.0, 118.2 KiB
kirigami-addons: 1.16.0 → 1.16.1, 67.1 KiB
kitemmodels: 6.31.0 → 6.32.0
kitemviews: 6.31.0 → 6.32.0
kjobwidgets: 6.31.0 → 6.32.0
kmenuedit: 6.8.2 → 6.8.3
kmime: 6.31.0 → 6.32.0
knewstuff: 6.31.0 → 6.32.0, 76.6 KiB
knighttime: 6.8.2 → 6.8.3
knotifications: 6.31.0 → 6.32.0
knotifyconfig: 6.31.0 → 6.32.0
kpackage: 6.31.0 → 6.32.0
kparts: 6.31.0 → 6.32.0
kpipewire: 6.8.2 → 6.8.3
kpty: 6.31.0 → 6.32.0
kquickcharts: 6.31.0 → 6.32.0
krdp: 6.8.2 → 6.8.3
krunner: 6.31.0 → 6.32.0
kscreen: 6.8.2 → 6.8.3
kscreenlocker: 6.8.2 → 6.8.3
kservice: 6.31.0 → 6.32.0
ksshaskpass: 6.8.2 → 6.8.3
kstatusnotifieritem: 6.31.0 → 6.32.0
ksvg: 6.31.0 → 6.32.0
ksystemstats: 6.8.2 → 6.8.3
ktexteditor: 6.31.0 → 6.32.0, 207.4 KiB
ktexttemplate: 6.31.0 → 6.32.0
ktextwidgets: 6.31.0 → 6.32.0
kunitconversion: 6.31.0 → 6.32.0, -29.5 KiB
kuserfeedback: 6.31.0 → 6.32.0
kwallet: 6.31.0 → 6.32.0, -342.6 KiB
kwallet-pam: 6.8.2 → 6.8.3
kwayland: 6.8.2 → 6.8.3
kwayland-integration: 6.8.2 → 6.8.3
kwidgetsaddons: 6.31.0 → 6.32.0, 40.2 KiB
kwin: 6.8.2 → 6.8.3, 53.1 KiB
kwindowsystem: 6.31.0 → 6.32.0
kwrited: 6.8.2 → 6.8.3
kxmlgui: 6.31.0 → 6.32.0, 23.5 KiB
layer-shell-qt: 6.8.2 → 6.8.3
leptonica: -83.5 KiB
level-zero: ∅ → 1.34.0, 7.8 MiB
libadwaita: 1.9.3 → 1.10.0, 84.5 KiB
libajantv2: 17.5.0 → 18.0.0, 402.6 KiB
libaom: 3.15.1 → 3.15.2
libappimage: -34.2 KiB
libarchive: 3.8.9 → 3.8.10, -46.9 KiB
libass: 0.17.4 → 0.17.5, 8.7 KiB
libbpf: -97.1 KiB
libcap: -84.9 KiB
libde265: 1.1.2 → 1.1.3, 22.7 KiB
libdovi: 494.0 KiB
libdvdcss: 150.9 KiB
libdvdnav: 196.6 KiB
libdvdread: 510.4 KiB
libfido2: -125.4 KiB
libfontenc: -105.6 KiB
libheif: 1.23.6 → 1.23.7, 49.2 KiB
libkscreen: 6.8.2 → 6.8.3
libksysguard: 6.8.2 → 6.8.3
libmad: 0.15.1b → 0.16.5, 285.4 KiB
libnotify: 0.8.8 → 0.8.9
libopenmpt: -87.6 KiB
libpciaccess: -198.3 KiB
libplasma: 6.8.2 → 6.8.3, 24.2 KiB
libpsl: 0.21.5 → 0.23.3
librsvg: 2.62.3 → 2.63.0, 58.0 KiB
libsecret: 0.21.7 → 0.21.8.2
libsodium: 1.0.22-unstable-2026-09-28 → 1.0.22-unstable-2026-10-15
libxtst: 1.2.5 → 1.2.6
linux: 6.18.60 → 6.18.63, 67.8 KiB
linux-headers: 7.2 → 7.3, 70.4 KiB
linux-headers-static: 7.2 → 7.3, 70.4 KiB
mesa: 26.2.6 → 26.3.0, -2.5 MiB
milou: 6.8.2 → 6.8.3
mimalloc: ∅ → 3.5.3, 1.0 MiB
ministream: ∅ → 0.99.1, 68.0 KiB
modemmanager-qt: 6.31.0 → 6.32.0
mtools: 4.0.49 → 4.0.50
mupdf: -76.0 KiB
networkmanager-qt: 6.31.0 → 6.32.0
nix: 2.34.9 → 2.35.6, 759.8 KiB
nix-cmd: 2.34.9 → 2.35.6, 11.1 KiB
nix-expr: 2.34.9 → 2.35.6, 33.4 KiB
nix-fetchers: 2.34.9 → 2.35.6, 50.9 KiB
nix-flake: 2.34.9 → 2.35.6
nix-main: 2.34.9 → 2.35.6
nix-manual: 2.34.9 → 2.35.6, 1.4 MiB
nix-nswrapper: 2.34.9 → 2.35.6, -8.7 KiB
nix-store: 2.34.9 → 2.35.6, 915.3 KiB
nix-util: 2.34.9 → 2.35.6, 201.3 KiB
nixos-init: 12.0 KiB
nixos-manual: 83.4 KiB
nixos-system-thinkpad-e14-gen: 6-26.11.20261107.fe7b11d → 6-26.11.20261114.6f173c3
noto-fonts: 2026.10.01 → 2026.11.01
nsncd: -18.2 KiB
nss: 3.112.5, 3.132 → 3.125, 3.133, 134.6 KiB
ocean-sound-theme: 6.8.2 → 6.8.3
openconnect: -79.4 KiB
openexr: 3.5.1 → 3.5.2
openjdk-minimal-jre: 21.0.12.1+1 → 21.0.13.0.2+1, 287.2 KiB
openssl: -56.9 KiB
openvino: 1.5 MiB
orca: 50.2 → 51.0, 10.6 MiB
ostree: -20.5 KiB
oxygen-icons: 6.31.0 → 6.32.0, 5.5 MiB
pango: 1.57.1 → 1.58.2, 25.9 KiB
patch: 2.8 → 2.8.1
pcsclite: 2.4.1 → 2.5.2
pipewire: 1.6.9 → 1.6.11, 37.8 KiB
plasma-activities: 6.8.2 → 6.8.3
plasma-activities-stats: 6.8.2 → 6.8.3
plasma-browser-integration: 6.8.2 → 6.8.3
plasma-desktop: 6.8.2 → 6.8.3, 55.1 KiB
plasma-integration: 6.8.2, 6.8.2-qt5 → 6.8.3, 6.8.3-qt5
plasma-keyboard: 6.8.2 → 6.8.3
plasma-nano: 6.8.2 → 6.8.3
plasma-nm: 6.8.2 → 6.8.3
plasma-pa: 6.8.2 → 6.8.3, -67.1 KiB
plasma-sdk: 6.8.2 → 6.8.3
plasma-systemmonitor: 6.8.2 → 6.8.3
plasma-workspace: 6.8.2 → 6.8.3, 69.9 KiB
plasma-workspace-wallpapers: 6.8.2 → 6.8.3
plasma5support: 6.8.2 → 6.8.3
polkit-kde-agent: 1-6.8.2 → 1-6.8.3
poppler-glib: 26.10.0 → 26.11.0
poppler-qt6: 26.10.0 → 26.11.0
poppler-utils: 26.10.0 → 26.11.0, 31.3 KiB
powerdevil: 6.8.2 → 6.8.3
print-manager: 6.8.2 → 6.8.3, 32.8 KiB
prison: 6.31.0 → 6.32.0
purpose: 6.31.0 → 6.32.0, 74.6 KiB
python3: 3.14.8 → 3.14.10, 794.9 KiB
python3.14-certifi: 2026.07.22 → 2026.10.23
python3.14-dnspython: 2.8.0 → 2.9.0, 319.9 KiB
python3.14-markdown: 3.10.3 → 3.11.0
python3.14-pygobject: 3.56.3 → 3.58.0
python3.14-setproctitle: 1.3.7 → 1.3.8
qqc2-breeze-style: 6.8.2 → 6.8.3
qqc2-desktop-style: 6.31.0 → 6.32.0
qtwebengine: 1.4 MiB
s2n-tls: 1.7.9 → 1.7.12, 38.6 KiB
samba: -628.5 KiB
solid: 6.31.0 → 6.32.0
sonnet: 6.31.0 → 6.32.0, 8.9 KiB
source: 1.5 MiB
spectacle: 6.8.2 → 6.8.3
sqlite: 3.53.3 → 3.54.0, 167.7 KiB
squashfuse: -183.7 KiB
switch-to-configuration: -24.6 KiB
syndication: 6.31.0 → 6.32.0
syntax-highlighting: 6.31.0 → 6.32.0, -28.9 KiB
system: 29.0 KiB
systemd: -147.9 KiB
systemd-minimal: -233.9 KiB
systemsettings: 6.8.2 → 6.8.3
tesseract: 5.5.3 → 5.5.4, 43.9 KiB
thin-provisioning-tools: -8.2 KiB
threadweaver: 6.31.0 → 6.32.0
tinysparql: 3.11.1 → 3.12.0, 16.9 KiB
tpm2-tss: 4.2.0 → 4.2.1, 12.2 KiB
tzdata: 2026e → 2026f
unbound: 1.26.1 → 1.26.2
union: 6.8.2 → 6.8.3, -38.4 KiB
unit-systemd-pcrextend.socket: ∅ → ε
uriparser: 1.0.2 → 1.0.3
xdg-desktop-portal-kde: 6.8.2 → 6.8.3, 18.9 KiB
xkeyboard-config: 2.48 → 2.49, 132.9 KiB
xorg-server: 21.1.24 → 21.1.25, 12.2 KiB
xterm: 411 → 412
xwayland: 24.1.14 → 24.1.15
zlib: -135.0 KiB
zvbi: 0.2.45 → 0.2.46
```

適用します  
`boot`を使用すると次回起動時に、`switch`を使用すると即時に適用されます。  
`build`を実行していない状態で`switch`を実行するとBuildも合わせて行われます  
私は適用前に更新内容を確認したいため、明示的に`build`を実行しています。

!!! info  
	`nix store diff-closures {Previous generation path} /run/current-system/`のようにすれば、適用後にも確認できます。

```zsh
◎ sudo nixos-rebuild boot --flake .#thinkpad-e14-gen-6                                         □ dotfiles △⎪●◦◌◦◃◈⎥ 24% ↑ 11:46
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
指紋の検証に失敗しました
[sudo] ekishoutv のパスワード:
残念、また試してください。
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
指紋の検証に失敗しました
[sudo] ekishoutv のパスワード:
残念、また試してください。
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
building the system configuration...
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
Starting [systemd-run] /nix/store/kczr2wzl4jag313g59vzrxakwf73x9jg-nixos-system-thinkpad-e14-gen-6-26.11.20261114.6f173c3/bin/switch-to-configuration boot...
Started [systemd-run] /nix/store/kczr2wzl4jag313g59vzrxakwf73x9jg-nixos-system-thinkpad-e14-gen-6-26.11.20261114.6f173c3/bin/switch-to-configuration boot.
Not checking switch inhibitors (action = boot)
Skipping "/boot/EFI/systemd/systemd-bootx64.efi", same boot loader version in place already.
Skipping "/boot/EFI/BOOT/BOOTX64.EFI", same boot loader version in place already.
nixos-rebuild-switch-to-configuration.service: Deactivated successfully.
nixos-rebuild-switch-to-configuration.service: Consumed 214ms CPU time over 260ms wall clock time, 77.5M memory peak, 4.8M read from disk, 47.2M written to disk.
Done. The new configuration is /nix/store/kczr2wzl4jag313g59vzrxakwf73x9jg-nixos-system-thinkpad-e14-gen-6-26.11.20261114.6f173c3
```

ThinkPad E14 Gen 6の指紋認証と私の相性が悪くて悪くて。こんなに失敗するのは珍しいですが……

問題なければ、Nix storeのGC（`nix-collect-garbage`）を実行します。

!!! warning  
	Rollbackの仕組み上、Nixはこれまでの世代が使用するPackageをすべて保持しています。  
	不要な世代を削除しないとディスクフルになります

**更新前**

```zsh
◎ sudo dua /nix                                                                                □ dotfiles △⎪●◦◌◦◃◈⎥ 25% ↓ 10:35
指紋読取装置に指を置いてください
 143.18 MiB var
  57.10 GiB store
  57.24 GiB total
```

**更新後**

```zsh
◄ 34s ⋈┈◎ sudo dua /nix                                                                        □ dotfiles △⎪●◦◌◦◃◈⎥ 28% ↑ 11:49
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
 147.51 MiB var
  68.20 GiB store
  68.34 GiB total
```

**GC実行（30日以上前の世代を削除）**

```zsh
⋈┈◎ sudo nix-collect-garbage --delete-older-than 30d                                           □ dotfiles △⎪●◦◌◦◃◈⎥ 43% ↑ 12:01
removing old generations of profile /nix/var/nix/profiles/per-user/root/channels
removing old generations of profile /nix/var/nix/profiles/system
removing profile version 39
removing old generations of profile /nix/var/nix/profiles/per-user/root/channels
finding garbage collector roots...
removing stale link from "/nix/var/nix/gcroots/auto/7pivaxa4f9rrv4xdf23w4ijhjv4bl13d" to "/nix/var/nix/profiles/system-39-link"
deleting garbage...
deleting '/nix/store/qfqylsysrkx5vn5jyarz1pwsxl9lr6a7-nixos-system-thinkpad-e14-gen-6-26.11.20260926.88f4da1'
deleting '/nix/store/xmalzi2jvpxv36x19fzwbw0vz5lrww49-etc'
deleting '/nix/store/baip31qxprsjb2m585jccc7ahc9ss5z0-nixos-system-thinkpad-e14-gen-6-26.11.20260926.88f4da1.drv'
deleting '/nix/store/n3d0p3phvfam8b16wvs6qfb3i3wv6m51-activate.drv'
deleting '/nix/store/q14iqwcl111df232lz78bkp991r8kfwf-etc.drv'
deleting '/nix/store/21iay7vkadqc1ibxybvyl16mz53n38a7-etc-alsa-conf.d-49-pipewire-modules.conf.drv'
deleting '/nix/store/aafjfxp8w81ddy75319373kl0d2x6wga-pipewire-1.6.8.drv'
deleting '/nix/store/vhy9hrswh3vzh1axw5d2q2wzci80xhl5-modemmanager-1.24.2.drv'
deleting '/nix/store/nf1bpdsnvamp9js8s9r4ia2r7lzpm4d7-ppp-2.5.2.drv'
deleting '/nix/store/6gms2d4zzzfpp3a011v99pv40w22m5ig-libqmi-1.38.0.drv'
deleting '/nix/store/apixa9f4b0x2dxqass19l938abra10gy-libgudev-238.drv'
deleting '/nix/store/b7b7sr8g79zf8s2zx3pd80figjiap1pz-umockdev-0.19.3.drv'
deleting '/nix/store/rpbc2rq0wkaia6q1bgwfpdnqn2v1l799-spandsp-0.0.6.drv'
deleting '/nix/store/dqndz26nw1m3cifqn5lb2irpqkq84lwi-libpcap-1.10.6.drv'
deleting '/nix/store/wykmh4hlw3dxrvbhl7b9hzcxnkdxp8fb-rdma-core-64.0.drv'
deleting '/nix/store/r7i977f385x3zj2pwkhma317yi8rmrhn-pandoc-cli-3.7.0.2.drv'
deleting '/nix/store/yisnzigwjnf0jvn5calp96qz951f8hyy-pandoc-server-0.1.0.11.drv'
deleting '/nix/store/y011lhdwjvcysn7bnkc74lpsz9f9w517-servant-server-0.20.3.0.drv'
deleting '/nix/store/vhgbicq7kfgs4r01zja4kqm6737n3g23-wai-app-static-3.1.9.1.drv'
deleting '/nix/store/zppk41slzyn4qmc6mds0i83hf21zpypx-cryptohash-md5-0.11.101.0.drv'
deleting '/nix/store/is4b0rzbvg72yrds4i33zz84p992xyj3-pureMD5-2.1.4.drv'
deleting '/nix/store/pf0jki0gyid6h0xcwdrvpg49z1cjmizh-crypto-api-tests-0.3.drv'
deleting '/nix/store/yzc4xv7iwk5xpg2w9xmhmlgp58mfbs24-crypto-api-0.13.3.drv'
deleting '/nix/store/q278kvqrcaa2asywn6an3pmacg4flykj-entropy-0.4.1.11.drv'
deleting '/nix/store/mqrxfc7dhha6if6c8y3glj98wwkwnf2y-pretty-hex-1.1.drv'
deleting '/nix/store/m3sgz321fgzpkp0lsasilc4mjnwyqj11-servant-0.20.3.0.drv'
deleting '/nix/store/a8v6jh41q2g4y4sgkb6mzh6iknj9ahjq-singleton-bool-0.1.8.drv'
deleting '/nix/store/irlmd9iglc98pvyrvlgrsk37a5bbjib1-some-1.0.6.drv'
deleting '/nix/store/4nx2fh85kgkd32780059c1c4vlhlbaql-dec-0.0.6.drv'
deleting '/nix/store/ip56wd9j4ifzhrr0h1b9937iydgjj98y-hspec-wai-0.11.1.drv'
deleting '/nix/store/fw3vvapxq81g3jvxlp67p43kjrzr0vhn-should-not-typecheck-2.1.0.drv'
deleting '/nix/store/wiw2wavbj32pz2xcbssirm05h48g3yfz-wai-cors-0.2.7.drv'
deleting '/nix/store/v3fbx5w8q312kz444qhj5li1adpzzzkd-base-unicode-symbols-0.2.4.2.drv'
deleting '/nix/store/nvrrc1dqhzp8fwh2345hs6dbvdbb90hg-wai-extra-3.1.18.drv'
deleting '/nix/store/yqpi2za24pq9r9lajjdavm2d1mrcrdgg-wai-logger-2.5.0.drv'
deleting '/nix/store/w2h61h99ixcnpr8lh5p0l0ch9lgpz2k5-fast-logger-3.2.6.drv'
deleting '/nix/store/fsvb0v3ps06gzq1fadi1dk9a19lyn8rq-unix-compat-0.7.4.1.drv'
deleting '/nix/store/aikqzjmd4nr5dmya688c4r8rnvdmyfny-monad-parallel-0.8.0.1.drv'
deleting '/nix/store/df3y95fp2dxwfmshqnwvywcd4rrc6l6f-pandoc-lua-engine-0.4.3.drv'
deleting '/nix/store/y7k8xngycg1s74y0ma2a429yn4szvn8n-hslua-module-version-1.1.1.drv'
deleting '/nix/store/vqzzrbb612khmimgqian3d0vcc7rzf01-lpeg-1.1.0.1.drv'
deleting '/nix/store/kzd9f39l8lji543amaizmfqnpvfm7l7d-hslua-module-doclayout-1.2.0.1.drv'
... 大量の出力
deleting unused links...
note: hard linking is currently saving -4.0 KiB
12128 store paths deleted, 8.2 GiB freed
```

**GC後**

```zsh
◄ 18s ⋈┈◎ sudo dua /nix                                                                        □ dotfiles △⎪●◦◌◦◃◈⎥ 44% ↑ 12:02
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
指紋の検証に失敗しました
[sudo] ekishoutv のパスワード:
残念、また試してください。
指紋読取装置に指を置いてください
指紋の検証に失敗しました
指紋読取装置に指を置いてください
 137.01 MiB var
  58.92 GiB store
  59.05 GiB total
```

### Home Manager

NixOSと同様です

Buildし、更新されたPackageを確認します。

```zsh
◎ home-manager build --flake .#thinkpad-e14-gen-6                                              □ dotfiles △⎪●◦◌◦◃◈⎥ 63% ↑ 12:17
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
```

```zsh
◄ 2m56s ◎ nix store diff-closures ~/.nix-profile/ result/                                      □ dotfiles △⎪●◦◌◦◃◈⎥ 67% ↑ 12:20
abseil-cpp: -233.4 KiB
adwaita-icon-theme: 50.0 → 51.0, -278.6 KiB
appstream: 1.1.3 → ∅, -6.7 MiB
at-spi2-core: 2.60.6 → 2.62.0
aws-lc: ∅ → 5.12.0, 5.1 MiB
bitwarden-desktop: 2026.10.0 → 2026.10.4, 243.7 MiB
breeze-icons: 6.31.0 → 6.32.0, 58.0 KiB
brotli: 1.2.0 → 1.2.1
bubblewrap: 0.12.0 → 0.13.1
c-ares: 1.34.8 → 1.34.9, 8.8 KiB
cairo: 1.18.4 → 1.18.6, -126.1 KiB
check-link-targets.sh: ∅ → ε
cleanup: ∅ → ε
curl: 8.22.0 → 8.23.0, -146.0 KiB
dconf: 0.49.0 → 51.0, 9.7 KiB
diffutils: ∅ → 3.12, 1.6 MiB
direnv: 633.8 KiB
electron: 43.8.3 → 43.8.7, 45.2.3
electron-unwrapped: 43.8.3 → 43.8.7, 45.2.3, 313.1 MiB
empty: ∅ → ε
env-manifest.nix: ε → ∅
extra-cmake-modules: 6.31.0 → 6.32.0
ffmpeg: -276.5 KiB
ffmpeg-headless: -272.5 KiB
freetype: -45.9 KiB
fribidi: 1.0.17 → 1.0.18
glib: 2.88.3 → 2.90.0, 32.9 KiB
gnutls: -83.9 KiB
gsettings-desktop-schemas: 50.1 → 51.0, 584.3 KiB
gst-plugins-bad: 1.28.7 → 1.28.8, 8.6 KiB
gst-plugins-base: 1.28.7 → 1.28.8, -41.6 KiB
gst-plugins-good: 1.28.7 → 1.28.8
gstreamer: 1.28.7 → 1.28.8
gtk4: 4.22.4 → 4.24.0, 1.2 MiB
hm-modules: ∅ → ε, 103.8 KiB
hm-putter.json: ∅ → ε
hm_..zprofile: ∅ → ε
hm_..zshenv: ∅ → ε
hm_..zshrc: ∅ → ε
hm_.gitattributes: ∅ → ε
hm_.gitconfig: ∅ → ε
hm_environment.d10homemanager.conf: ∅ → ε
hm_ghostty: ∅ → ε
hm_homeekishoutv.cache.keep: ∅ → ε
hm_homeekishoutv.localstate.keep: ∅ → ε
hm_lazygit: ∅ → ε
hm_mise: ∅ → ε
hm_starship.toml: ∅ → ε
hm_systemduserappcom.mitchellh.ghostty.service.doverrides.conf: ∅ → ε
hm_zed: ∅ → ε
home-manager: 31.3 KiB
jaq: ∅ → 3.1.2, 6.0 MiB
json-c: 0.18 → 0.19
kbd: 90.7 KiB
libadwaita: 1.9.3 → 1.10.0, 84.5 KiB
libajantv2: 17.5.0 → 18.0.0, 402.6 KiB
libaom: 3.15.1 → 3.15.2
libarchive: 3.8.9 → 3.8.10, -46.9 KiB
libass: 0.17.4 → 0.17.5
libbpf: -97.1 KiB
libcap: -84.9 KiB
libde265: 1.1.2 → 1.1.3, 22.7 KiB
libfido2: -125.4 KiB
libfyaml: 0.9.6 → ∅, -983.7 KiB
libmad: 0.15.1b → 0.16.5, 167.8 KiB
libnotify: 0.8.8 → 0.8.9
libopenmpt: -49.7 KiB
libpciaccess: -101.3 KiB
libpsl: 0.21.5 → 0.23.3
librsvg: 2.62.3 → 2.63.0, 58.0 KiB
libsecret: 0.21.7 → 0.21.8.2
libsodium: 1.0.22-unstable-2026-09-28 → 1.0.22-unstable-2026-10-15
libuv: -110.6 KiB
libxmlb: 0.3.27 → ∅, -239.9 KiB
libxtst: 1.2.5 → 1.2.6
link: ∅ → ε
linux-headers: 7.2 → 7.3, 70.4 KiB
microsoft-edge: 156.0.4314.42 → 157.0.4341.46, 6.3 MiB
mimalloc: ∅ → 3.5.3, 1.0 MiB
ministream: ∅ → 0.99.1, 68.0 KiB
mise: -4.3 MiB
nix: 2.34.9 → 2.35.6, 759.8 KiB
nix-cmd: 2.34.9 → 2.35.6, 11.1 KiB
nix-expr: 2.34.9 → 2.35.6, 33.4 KiB
nix-fetchers: 2.34.9 → 2.35.6, 50.9 KiB
nix-flake: 2.34.9 → 2.35.6
nix-main: 2.34.9 → 2.35.6
nix-nswrapper: 2.34.9 → 2.35.6, -8.7 KiB
nix-store: 2.34.9 → 2.35.6, 915.3 KiB
nix-util: 2.34.9 → 2.35.6, 201.3 KiB
nodejs: 24.21.0 → 24.22.2, 40.5 KiB
nodejs-slim: 24.21.0 → 24.22.2, 272.7 KiB
nss: 3.112.5 → 3.125, 134.2 KiB
obsidian: 1.14.5 → 1.15.1, -3.3 MiB
obsidian.json: ∅ → ε
openexr: 3.5.1 → 3.5.2
openssl: -27.1 KiB
pango: 1.57.1 → 1.58.2, 32.6 KiB
pcsclite: 2.4.1 → 2.5.2
pipewire: 1.6.9 → 1.6.11, 21.5 KiB
psqlodbc: 18.00.0004 → 18.00.0005
python3: 3.14.8 → 3.14.10, 465.7 KiB
python3.14-json5: ∅ → 0.15.0, 417.5 KiB
s2n-tls: 1.7.9 → 1.7.12, 38.6 KiB
sd-switch: ∅ → 0.6.4, 2.3 MiB
simdjson: 4.6.11 → 5.0.5, 208.6 KiB
simdutf: 9.2.1 → 9.3.3, 52.6 KiB
source: 25.6 KiB
sqlite: 3.53.3 → 3.54.0, 146.8 KiB
starship: -75.5 KiB
systemd: -70.1 KiB
systemd-minimal: -144.3 KiB
tinysparql: 3.11.1 → 3.12.0, 16.9 KiB
tpm2-tss: 4.2.0 → 4.2.1, 12.2 KiB
tray.target: ∅ → ε
tzdata: 2026e → 2026f
unbound: 1.26.1 → 1.26.2
usage: 7.0.1 → 7.3.0, 366.7 KiB
user: ε → ∅
wayland-protocols: 1.49 → 1.50
wget: -101.0 KiB
xkeyboard-config: 2.48 → 2.49, 132.9 KiB
zed-editor: 1.25.3 → 1.28.1, 2.7 MiB
zed-user: ∅ → ε
zsh-autosuggestions: ∅ → 0.7.1, 27.9 KiB
zsh-syntax-highlighting: ∅ → 0.8.0, 177.3 KiB
zvbi: 0.2.45 → 0.2.46
```

Home Managerには`boot`が存在しないため、`switch`で適用します。

```zsh
◎ home-manager switch --flake .#thinkpad-e14-gen-6                                             □ dotfiles △⎪●◦◌◦◃◈⎥ 70% ↑ 12:23
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
Home Managerの有効化を開始しました
checkFilesChanged を有効化しています
checkLinkTargets を有効化しています
writeBoundary を有効化しています
installPackages を有効化しています
replacing old 'home-manager-path'
installing 'home-manager-path'
building '/nix/store/ik1q3zbh7gvpxk9izlv9xf4icgvnh076-user-environment.drv'...
linkGeneration を有効化しています
/home/ekishoutv から無効なリンクを消去しています
ホームファイルのリンクを /home/ekishoutv に作っています
obsidian を有効化しています
onFilesChange を有効化しています
reloadSystemd を有効化しています
Keeping old units: app-com.mitchellh.ghostty.service
zedSettingsActivation を有効化しています
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
```

**更新前**

```zsh
◎ sudo dua /nix                                                                                □ dotfiles △⎪●◦◌◦◃◈⎥ 25% ↓ 10:35
指紋読取装置に指を置いてください
 143.18 MiB var
  57.10 GiB store
  57.24 GiB total
```

**更新後**

```zsh
◎ sudo dua /nix                                                                                  □ dotfiles △⎪▴│1│●◦◌◦◃◈⎥ 13:44
指紋読取装置に指を置いてください
 144.90 MiB var
  63.01 GiB store
  63.15 GiB total
```

**GC実行（30日以上前の世代を削除）**

```zsh
◄ 13s ⋈┈◎ home-manager expire-generations '-30 days'
世代 44 を削除中です

⋈┈◎ nix-collect-garbage --delete-older-than 30d                                                  □ dotfiles △⎪▴│1│●◦◌◦◃◈⎥ 14:03
removing old generations of profile /home/ekishoutv/.local/state/nix/profiles/home-manager
removing old generations of profile /home/ekishoutv/.local/state/nix/profiles/profile
removing profile version 52
removing profile version 51
removing profile version 50
removing profile version 49
removing profile version 48
finding garbage collector roots...
removing stale link from "/nix/var/nix/gcroots/auto/ilfk4h2ccy4rn7qqbf5cby9hm8m83pyl" to "/home/ekishoutv/.local/state/nix/profiles/profile-51-link"
removing stale link from "/nix/var/nix/gcroots/auto/ipds0c1k391gdlxwqfddddarlxd5na9y" to "/home/ekishoutv/.local/state/nix/profiles/profile-50-link"
removing stale link from "/nix/var/nix/gcroots/auto/r2pssrphwwf8szbpv0zm1yxyhmyv3l26" to "/tmp/home-manager-build.B9t1Etumyv/news.json"
removing stale link from "/nix/var/nix/gcroots/auto/vz1khl2551acrlp2szwb4h3lmw4znkr2" to "/home/ekishoutv/.local/state/nix/profiles/profile-49-link"
removing stale link from "/nix/var/nix/gcroots/auto/4haw92zz808krcc1bvr241vrga8idsv6" to "/home/ekishoutv/.local/state/nix/profiles/profile-52-link"
removing stale link from "/nix/var/nix/gcroots/auto/lqsf19gpyhvjjr73948qm2hcbbhghagk" to "/tmp/home-manager-build.uRDBG4kJdf/news.json"
removing stale link from "/nix/var/nix/gcroots/auto/jyi5b8kpqpvwzlc5aczrhp5idns6fisl" to "/tmp/home-manager-build.uRDBG4kJdf/generation"
removing stale link from "/nix/var/nix/gcroots/auto/hyxv9kjahj7bkpkwxbnaiyvlh3rwjbdh" to "/home/ekishoutv/.local/state/nix/profiles/profile-48-link"
removing stale link from "/nix/var/nix/gcroots/auto/gbqd6wvlbrq5nvg8bb5h14kjkbj30nv2" to "/home/ekishoutv/.local/state/home-manager/gcroots/new-home"
removing stale link from "/nix/var/nix/gcroots/auto/pqzngrd2mmzbga302mg79dk00962pi8i" to "/home/ekishoutv/.local/state/nix/profiles/home-manager-44-link"
deleting garbage...
deleting '/nix/store/sh5hvq8dlkswz1z6i4f5kglyzfq9vcpb-home-manager-path.drv'
deleting '/nix/store/a7jkqaiwjs6rjls5l53msd10ip8id0cz-user-environment.drv'
deleting '/nix/store/5v1xhh84kpca0vzv5a2yd3vzz49q5if2-user-environment'
deleting '/nix/store/lam18vr6ds5hsfyz48321dvw25j2sxvz-env-manifest.nix'
deleting '/nix/store/lr35bz4ajp3j75j9dn3gfwihz4kfms3k-home-manager-path'
deleting '/nix/store/6nrk81jhajhfr8afk0rd9v3rs0qjypd4-microsoft-edge-153.0.4234.48'
deleting '/nix/store/0w6chhmksppb2rwbrm4dfdnadxq0qlsm-wl-clipboard-2.3.0.drv'
deleting '/nix/store/007faivl5p7l6xsfwibjrbf87brgjr4l-microsoft-edge-153.0.4234.48.drv'
deleting '/nix/store/mcnqn0pxcwk2b8ifgh1kr1dbaa7fa9x0-xdg-utils-1.2.1.drv'
deleting '/nix/store/x4y07065frqjbijnl5rqvrs961ybjsxf-more-binlore.drv'
deleting '/nix/store/bnpb4gss5j28jwmkxadsgpwn0xd5h7sv-file-5.48-binlore.drv'
deleting '/nix/store/k35pd3qr742xwk5vabrd7nsj552ai5yz-more-binlore.drv'
deleting '/nix/store/xlsw28kga38m730rjjxvy76hz6wbg7dw-xdg-user-dirs-0.20-binlore.drv'
deleting '/nix/store/hr1lswxpr4ni4fkdav1bnhkicydmp5sz-more-binlore.drv'
deleting '/nix/store/67s9hhc18yby877ci7a5iiyriqyvl379-procps-4.0.7-binlore.drv'
deleting '/nix/store/1f66qssqmpvpj5rymm5f9cg8aphpzbn4-perl-5.42.3-binlore.drv'
deleting '/nix/store/fwbnczndx6wnzggjk0gm9jpmn6hiig2s-more-binlore.drv'
deleting '/nix/store/f2likgyj9pnn8bwd91rqd70isnb7xcdz-more-binlore.drv'
deleting '/nix/store/9iq9957gbb6wk0isd7vwblhh5c7p1q7i-which-2.25-binlore.drv'
deleting '/nix/store/41r2b8nds4xs3labjnx9p2li3b16kkm8-bash-interactive-5.3p15-binlore.drv'
deleting '/nix/store/c2ldv9xsqiy99b7x67fq039fpgjmfdad-more-binlore.drv'
deleting '/nix/store/bcl8v8vmnm670lwhihdsqnr9zm8w6bli-jq-1.8.2-binlore.drv'
deleting '/nix/store/bj849wq28dbwsivrascff79jicy8gaj5-more-binlore.drv'
deleting '/nix/store/dj4f3cw1smjkk7p44xvapxi97aw0b9dk-hostname-hostname-debian-3.25-binlore.drv'
deleting '/nix/store/afj70a0q0iy789lspj9apszjjdy9il2q-more-binlore.drv'
deleting '/nix/store/038fgxbjbznnpjmwi17zbgix0cnp4594-more-binlore.drv'
deleting '/nix/store/ychy8xrf9ncbs45zj2hnazw9hg101h7s-gnugrep-3.12-binlore.drv'
deleting '/nix/store/vgh9ysk62k0si354q1v1zalqznbl4vxy-glib-2.88.3-binlore.drv'
deleting '/nix/store/qhzfmf4f0vkb381bh0w4yrvf6v4bk5ms-coreutils-9.11-binlore.drv'
deleting '/nix/store/m18zy91pcw4swdsb2fkrh8javpnfyz66-gawk-5.4.1-binlore.drv'
... 大量の出力
deleting unused links...
note: hard linking is currently saving -4.0 KiB
9742 store paths deleted, 5.0 GiB freed
```

**GC後**

```zsh
◄ 14s ⋈┈◎ sudo dua /nix                                                                          □ dotfiles △⎪▴│1│●◦◌◦◃◈⎥ 14:04
 137.18 MiB var
  57.63 GiB store
  57.76 GiB total
```

## 歩み

NixOSを使うと決めてから、この記事を書くまでに実施した又は起きたことを時系列で記載します

### 3月

ThinkPadを買いました。新生活応援的なセールで36%オフで買いました。

### 5月

ThinkPadが届きました

Force Push祭りが8月まで続きます

![Force push祭り](../../assets/images/i-use-nixos-and-nix-btw/force-push.webp)

<blockquote class="mastodon-embed" data-embed-url="https://mstdn.maud.io/@ekishouTV/116611738805265208/embed" style="background: #FCF8FF; border-radius: 8px; border: 1px solid #C9C4DA; margin: 0; max-width: 540px; min-width: 270px; overflow: hidden; padding: 0;"> <a href="https://mstdn.maud.io/@ekishouTV/116611738805265208" target="_blank" style="align-items: center; color: #1C1A25; display: flex; flex-direction: column; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', Roboto, sans-serif; font-size: 14px; justify-content: center; letter-spacing: 0.25px; line-height: 20px; padding: 24px; text-decoration: none;"> <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32" viewBox="0 0 79 75"><path d="M63 45.3v-20c0-4.1-1-7.3-3.2-9.7-2.1-2.4-5-3.7-8.5-3.7-4.1 0-7.2 1.6-9.3 4.7l-2 3.3-2-3.3c-2-3.1-5.1-4.7-9.2-4.7-3.5 0-6.4 1.3-8.6 3.7-2.1 2.4-3.1 5.6-3.1 9.7v20h8V25.9c0-4.1 1.7-6.2 5.2-6.2 3.8 0 5.8 2.5 5.8 7.4V37.7H44V27.1c0-4.9 1.9-7.4 5.8-7.4 3.5 0 5.2 2.1 5.2 6.2V45.3h8ZM74.7 16.6c.6 6 .1 15.7.1 17.3 0 .5-.1 4.8-.1 5.3-.7 11.5-8 16-15.6 17.5-.1 0-.2 0-.3 0-4.9 1-10 1.2-14.9 1.4-1.2 0-2.4 0-3.6 0-4.8 0-9.7-.6-14.4-1.7-.1 0-.1 0-.1 0s-.1 0-.1 0 0 .1 0 .1 0 0 0 0c.1 1.6.4 3.1 1 4.5.6 1.7 2.9 5.7 11.4 5.7 5 0 9.9-.6 14.8-1.7 0 0 0 0 0 0 .1 0 .1 0 .1 0 0 .1 0 .1 0 .1.1 0 .1 0 .1.1v5.6s0 .1-.1.1c0 0 0 0 0 .1-1.6 1.1-3.7 1.7-5.6 2.3-.8.3-1.6.5-2.4.7-7.5 1.7-15.4 1.3-22.7-1.2-6.8-2.4-13.8-8.2-15.5-15.2-.9-3.8-1.6-7.6-1.9-11.5-.6-5.8-.6-11.7-.8-17.5C3.9 24.5 4 20 4.9 16 6.7 7.9 14.1 2.2 22.3 1c1.4-.2 4.1-1 16.5-1h.1C51.4 0 56.7.8 58.1 1c8.4 1.2 15.5 7.5 16.6 15.6Z" fill="currentColor"/></svg> <div style="color: #787588; margin-top: 16px;">Post by @ekishouTV@mstdn.maud.io</div> <div style="font-weight: bold;">View on Mastodon</div> </a> </blockquote> <script data-allowed-prefixes="https://mstdn.maud.io/" async src="https://mstdn.maud.io/embed.js"></script>
</br>
<blockquote class="mastodon-embed" data-embed-url="https://mstdn.maud.io/@ekishouTV/116629600368698929/embed" style="background: #FCF8FF; border-radius: 8px; border: 1px solid #C9C4DA; margin: 0; max-width: 540px; min-width: 270px; overflow: hidden; padding: 0;"> <a href="https://mstdn.maud.io/@ekishouTV/116629600368698929" target="_blank" style="align-items: center; color: #1C1A25; display: flex; flex-direction: column; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', Roboto, sans-serif; font-size: 14px; justify-content: center; letter-spacing: 0.25px; line-height: 20px; padding: 24px; text-decoration: none;"> <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32" viewBox="0 0 79 75"><path d="M63 45.3v-20c0-4.1-1-7.3-3.2-9.7-2.1-2.4-5-3.7-8.5-3.7-4.1 0-7.2 1.6-9.3 4.7l-2 3.3-2-3.3c-2-3.1-5.1-4.7-9.2-4.7-3.5 0-6.4 1.3-8.6 3.7-2.1 2.4-3.1 5.6-3.1 9.7v20h8V25.9c0-4.1 1.7-6.2 5.2-6.2 3.8 0 5.8 2.5 5.8 7.4V37.7H44V27.1c0-4.9 1.9-7.4 5.8-7.4 3.5 0 5.2 2.1 5.2 6.2V45.3h8ZM74.7 16.6c.6 6 .1 15.7.1 17.3 0 .5-.1 4.8-.1 5.3-.7 11.5-8 16-15.6 17.5-.1 0-.2 0-.3 0-4.9 1-10 1.2-14.9 1.4-1.2 0-2.4 0-3.6 0-4.8 0-9.7-.6-14.4-1.7-.1 0-.1 0-.1 0s-.1 0-.1 0 0 .1 0 .1 0 0 0 0c.1 1.6.4 3.1 1 4.5.6 1.7 2.9 5.7 11.4 5.7 5 0 9.9-.6 14.8-1.7 0 0 0 0 0 0 .1 0 .1 0 .1 0 0 .1 0 .1 0 .1.1 0 .1 0 .1.1v5.6s0 .1-.1.1c0 0 0 0 0 .1-1.6 1.1-3.7 1.7-5.6 2.3-.8.3-1.6.5-2.4.7-7.5 1.7-15.4 1.3-22.7-1.2-6.8-2.4-13.8-8.2-15.5-15.2-.9-3.8-1.6-7.6-1.9-11.5-.6-5.8-.6-11.7-.8-17.5C3.9 24.5 4 20 4.9 16 6.7 7.9 14.1 2.2 22.3 1c1.4-.2 4.1-1 16.5-1h.1C51.4 0 56.7.8 58.1 1c8.4 1.2 15.5 7.5 16.6 15.6Z" fill="currentColor"/></svg> <div style="color: #787588; margin-top: 16px;">Post by @ekishouTV@mstdn.maud.io</div> <div style="font-weight: bold;">View on Mastodon</div> </a> </blockquote> <script data-allowed-prefixes="https://mstdn.maud.io/" async src="https://mstdn.maud.io/embed.js"></script>

### 6月

UbuntuでGPUを使用するアプリを動かすために[NixGL](https://github.com/nix-community/nixGL)を導入しました

<blockquote class="mastodon-embed" data-embed-url="https://mstdn.maud.io/@ekishouTV/116821902048151716/embed" style="background: #FCF8FF; border-radius: 8px; border: 1px solid #C9C4DA; margin: 0; max-width: 540px; min-width: 270px; overflow: hidden; padding: 0;"> <a href="https://mstdn.maud.io/@ekishouTV/116821902048151716" target="_blank" style="align-items: center; color: #1C1A25; display: flex; flex-direction: column; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', Roboto, sans-serif; font-size: 14px; justify-content: center; letter-spacing: 0.25px; line-height: 20px; padding: 24px; text-decoration: none;"> <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32" viewBox="0 0 79 75"><path d="M63 45.3v-20c0-4.1-1-7.3-3.2-9.7-2.1-2.4-5-3.7-8.5-3.7-4.1 0-7.2 1.6-9.3 4.7l-2 3.3-2-3.3c-2-3.1-5.1-4.7-9.2-4.7-3.5 0-6.4 1.3-8.6 3.7-2.1 2.4-3.1 5.6-3.1 9.7v20h8V25.9c0-4.1 1.7-6.2 5.2-6.2 3.8 0 5.8 2.5 5.8 7.4V37.7H44V27.1c0-4.9 1.9-7.4 5.8-7.4 3.5 0 5.2 2.1 5.2 6.2V45.3h8ZM74.7 16.6c.6 6 .1 15.7.1 17.3 0 .5-.1 4.8-.1 5.3-.7 11.5-8 16-15.6 17.5-.1 0-.2 0-.3 0-4.9 1-10 1.2-14.9 1.4-1.2 0-2.4 0-3.6 0-4.8 0-9.7-.6-14.4-1.7-.1 0-.1 0-.1 0s-.1 0-.1 0 0 .1 0 .1 0 0 0 0c.1 1.6.4 3.1 1 4.5.6 1.7 2.9 5.7 11.4 5.7 5 0 9.9-.6 14.8-1.7 0 0 0 0 0 0 .1 0 .1 0 .1 0 0 .1 0 .1 0 .1.1 0 .1 0 .1.1v5.6s0 .1-.1.1c0 0 0 0 0 .1-1.6 1.1-3.7 1.7-5.6 2.3-.8.3-1.6.5-2.4.7-7.5 1.7-15.4 1.3-22.7-1.2-6.8-2.4-13.8-8.2-15.5-15.2-.9-3.8-1.6-7.6-1.9-11.5-.6-5.8-.6-11.7-.8-17.5C3.9 24.5 4 20 4.9 16 6.7 7.9 14.1 2.2 22.3 1c1.4-.2 4.1-1 16.5-1h.1C51.4 0 56.7.8 58.1 1c8.4 1.2 15.5 7.5 16.6 15.6Z" fill="currentColor"/></svg> <div style="color: #787588; margin-top: 16px;">Post by @ekishouTV@mstdn.maud.io</div> <div style="font-weight: bold;">View on Mastodon</div> </a> </blockquote> <script data-allowed-prefixes="https://mstdn.maud.io/" async src="https://mstdn.maud.io/embed.js"></script>

#### Bitwardenを手元でBuildすることになる

<div class="grid cards" markdown>
- [bitwarden-desktop depends on EOL electron · Issue #526914 · NixOS/nixpkgs](https://github.com/NixOS/nixpkgs/issues/526914)

    ---

    ![](https://opengraph.githubassets.com/edbffff149eb7fddca438144409e4ec19c3eda9ff21568f1cbe4f21b3aca82e4/NixOS/nixpkgs/issues/526914){: style="height:350px; width: 700px"}

    Nixpkgs version Version: 2026.3.1 Steps to reproduce Electron 39 is EOL and NixOS refuses to build the bitwarden-desktop package that depends on it. Can Hydra reproduce this build failure? The last...

    ![](https://github.githubassets.com/favicons/favicon.svg){: style="height:30px; width:30px"}
</div>

`home-manager build`が成功するように[permittedInsecurePackages](https://nixos.org/manual/nixpkgs/stable/#sec-allow-insecure) を設定したため、ElectronとBitwardenのBuildが手元で実行されるようになり、8月頭まで`home-manager build`に40分ぐらい掛かっていました。

### 7月

#### Touchpad: kernel bug: Touch jump detected and discarded.

```log
 7月 09 20:54:26 nixos kwin_wayland[1289]: Libinput: event10 - SYNA8020:00 06CB:CE5C Touchpad: kernel bug: Touch jump detected and discarded.
                                            See https://wayland.freedesktop.org/libinput/doc/1.31.3/touchpad-jumping-cursors.html for details
 7月 09 20:57:13 nixos kwin_wayland[1289]: Libinput: event10 - SYNA8020:00 06CB:CE5C Touchpad: kernel bug: Touch jump detected and discarded.
                                            See https://wayland.freedesktop.org/libinput/doc/1.31.3/touchpad-jumping-cursors.html for details
 7月 09 20:58:34 nixos kernel: amdgpu 0000:04:00.0: [drm] *ERROR* dc_dmub_srv_log_diagnostic_data: DMCUB error - collecting diagnostic data
 7月 09 20:58:34 nixos kernel: amdgpu 0000:04:00.0: [drm] *ERROR* dc_dmub_srv_log_diagnostic_data: DMCUB error - collecting diagnostic data
 7月 09 20:58:34 nixos kernel: amdgpu 0000:04:00.0: [drm] *ERROR* dc_dmub_srv_log_diagnostic_data: DMCUB error - collecting diagnostic data
 7月 09 20:58:45 nixos kernel: amdgpu 0000:04:00.0: amdgpu: [drm] *ERROR* [CRTC:80:crtc-0] hw_done or flip_done timed out
 7月 09 20:58:45 nixos kernel: amdgpu 0000:04:00.0: [drm] *ERROR* [CRTC:80:crtc-0] flip_done timed out
 7月 09 20:58:45 nixos kwin_wayland[1289]: Pageflip timed out! This is a bug in the amdgpu kernel driver
```

発生するとモニターには何も表示されないため、強制再起動になります。  
SSHで接続すれば通常再起動できるかもしれません

#### `services.xserver.xkb.options = "ctrl:nocaps"`が機能しなくなる

日記より：

> KDE Settingsから設定すると問題ないから、[Plasma-Manager](https://nixos.wiki/wiki/Plasma-Manager)をそろそろ試したい。

まだ試していません……

### 8月

7月は気力がなく、6月に開始したUbuntuでNixを使用するための作業が中断していました。  
8月に再開しました

日記より（6月）：

> [xdg.desktopEntries](https://search.nixos.org/options?channel=unstable&query=desktopentries&source=home_manager#show=home-manager-option%253Axdg.desktopEntries)で`--no-sandbox`指定した`.desktop`を作成することで解決した  
Edgeで試したけど何故か無効なオプションと言われる。でも指定しないと起動できない

結局は[AppArmorで除外しました](https://github.com/ekishouTV/dotfiles/blob/1847af699d8aaed87ba785bcc053c727956a7ebc/nix-apparmor)

これでNixOSとNon-NixOS間で共通の定義を使用できるようになりました。盆栽の始まりです。

### 9月

`input`を更新するとBuildが失敗したぐらいでした。`nixpkgs-unstable`を使用しているとたまに発生します。

### 10月

#### NixOSを更新したらGhosttyとZedが起動しなくなった

再度`switch`を実行すると解消しました。謎。

#### Hazkeyを使い始めた

<div class="grid cards" markdown>
- [aster-void/nix-hazkey](https://github.com/aster-void/nix-hazkey)

    ---

    ![](https://opengraph.githubassets.com/a3849945ab1dd30519c031078ed194f506b60434f112c6adff78c75f588a8d28/aster-void/nix-hazkey){: style="height:350px; width: 700px"}

    fcitx5-hazkey packaged for NixOS and Home Manager · Nix · ★ 31

    ![](https://github.com/favicon.ico){: style="height:30px; width:30px"}
</div>

まだNixOSでしか使用していません。Ubuntuでも使用したいため、年末年始の盆栽候補です。  
Mozcにある以下のような機能がないことが気になっています

- シークレットモード
- `Ctrl + Del`で変換候補から消去

### 11月

#### NixGLをやめた

<div class="grid cards" markdown>
- [when trying to install nixGL it returned \"error: 'pcre' has been removed because it is end of life and was not updated upstream since 2015\" · Issue #228 · nix-community/nixGL](https://github.com/nix-community/nixGL/issues/228)

    ---

    ![](https://opengraph.githubassets.com/4e0e100c65a2d435111c3af4be33b4845af2a7464a66b782e7410ad346ba285c/nix-community/nixGL/issues/228){: style="height:350px; width: 700px"}

    Essentially i am trying to install nixGL, for context i am on Chimera Linux and installed the Nix package manager using this wrapper https://github.com/elgreams/nix-installer-chimera/issues It retu...

    ![](https://github.githubassets.com/favicons/favicon.svg){: style="height:30px; width:30px"}
</div>

上記の通り、Buildが失敗するようになったためです。  
なるべく`sudo`を使わない方針のためにNixGLを使用していましたが、`sudo`が使用できるなら以下の方法が推奨ということを知り、従うことにしました。

<div class="grid cards" markdown>
- [GPU on non-NixOS systems - Home Manager Manual](https://home-manager.dev/manual/unstable/usage/gpu-non-nixos.html)

    ---

    ![](https://home-manager.dev/manual/unstable/usage/../favicon-de23e50b.svg){: style="height:30px; width:30px"}
</div>

#### Zedが自前ビルドになり失敗した

```zsh
◎ home-manager build --flake .#thinkpad-e14-gen-6                                                    □ dotfiles △⎪●◦◌◦◃◈⎥ 13:23
warning: Git tree '/home/ekishoutv/dotfiles' is dirty
[1/15/19 built, 70 copied (3.7 GiB), 765.8 MiB DL] building zed-editor-1.27.0 (buildPhase): warning: `workspace` (lib) generated[1/15/19 built, 70 copied (3.7 GiB), 765.8 MiB DL] buildin[1/15/19 built, 70 copied (3.7 GiB), 765.8 MiB DL] building zed-editorerror: Cannot build '/nix/store/d848gzh8gkir2r6pc6yf0qwad2vy18b6-zed-editor-1.27.0.drv'.
       Reason: builder failed with exit code 101.
       Output paths:
         /nix/store/60rln3bq7k847p1mqrp5dh0lwkc3aahb-zed-editor-1.27.0
         /nix/store/rx4c128010vw6h55491dk8ya7rrfcg94-zed-editor-1.27.0-remote_server
       Last 25 log lines:
       >    Compiling cached_proc_macro v0.25.0
       >    Compiling breadcrumbs v0.1.0 (/build/source/crates/breadcrumbs)
       >    Compiling editor v0.1.0 (/build/source/crates/editor)
       >    Compiling picker v0.1.0 (/build/source/crates/picker)
       > warning: use of deprecated module `std::usize`: all constants in this module replaced by associated constants on the type
       >   --> crates/editor/src/display_map/fold_map.rs:20:5
       >    |
       > 20 |     usize,
       >    |     ^^^^^
       >    |
       >    = note: `#[warn(deprecated)]` on by default
       >
       >    Compiling command_palette_hooks v0.1.0 (/build/source/crates/command_palette_hooks)
       >    Compiling notifications v0.1.0 (/build/source/crates/notifications)
       >
       > thread 'main' (16743) panicked at cargo-auditable/src/rustc_wrapper.rs:35:10:
       > rustc was terminated by a deadly signal
       > note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
       > error: could not compile `project` (lib)
```

以下により`remote_server`から`remote-server`に名前が変更されていることが原因でした

<div class="grid cards" markdown>
- [gpui: Add sendable foreground execution for web HTTP clients by Veykril · Pull Request #66165 · zed-industries/zed](https://github.com/zed-industries/zed/pull/66165/changes/3f834a7f82ad7cb0a467305994a158da8e790b20#diff-531855f35d30fa08dc5e873bd298b634dcf0a32d3ce97665486af0c960b29fcf)

    ---

    ![](https://avatars.githubusercontent.com/u/3757771?s=400&v=4){: style="height:350px; width: 700px"}

    Summary This cleans up the gpui_platform code a bit, and in combination the way we set up the http client for the web. This does introduce a ForegroundExecutor variant that it itself is Send-able, ...

    ![](https://github.githubassets.com/favicons/favicon.svg){: style="height:30px; width:30px"}
</div>

## これからやりたいこと

- GNOME Extensionsを設定込みでNix化
- [Plasma-Manager](https://nixos.wiki/wiki/Plasma-Manager)の導入

年末年始でやりたい

## 気になること

### Package更新後

- FirefoxのUIが英語になる。しばらく経つと日本語になる。  
- Bitwardenの自動起動の設定ファイルが実行ファイルをフルパスで参照するため、手動でパスを書き換えている。

## あとがき

大AI時代にNixという盆栽に手を動かせる、ある意味贅沢な1年でした。  
現実の私の観測範囲でも、速度と量というドーパミンに取り憑かれている人（LLMは悪くない）が増えています。  
そんな時代に味気なさを感じているため、時間を掛けて手を動かして身につけていく感覚をなくさないようにしています。  
「漢字読めるけど書けない」のソフトウェア版のようになりたくない感覚といいますか……
