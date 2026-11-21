# FinanFacil — Flatpak (Flathub)

Manifest para publicar o FinanFacil no **Flathub** (a loja oficial de
aplicativos Linux). App-id: `com.intervx.finanfacil`.

## O que tem nesta pasta

| Arquivo | Função |
|---|---|
| `com.intervx.finanfacil.yml` | Manifest de build (flatpak-builder) |
| `com.intervx.finanfacil.desktop` | Entrada de menu / lançador |
| `com.intervx.finanfacil.metainfo.xml` | Metadados AppStream (nome, descrição, licença, releases) |
| `finanfacil` | Wrapper que executa `finanfacil.py` com o Python do runtime |

O `LICENSE` na raiz do repo é GPL-3.0-only (obrigatório pelo Flathub).

## Por que não precisa de Nuitka aqui

O runtime `org.gnome.Platform//48` já traz Python 3 + PyGObject + GTK3 +
WebKitGTK 4.1. O app roda interpretado de `/app/share/finanfacil/` —
o pacote fica com ~15–25 MB em vez dos ~300 MB do AppImage.

## Antes de enviar (checklist)

1. **Push do código** para `github.com/inter-estudios-developers/FinanFacil`
   (público). Cuidado: `keys/` e `*.key` já estão no `.gitignore` —
   confirme que `license_private.key` **não** subiu.
2. **Criar uma tag de release**, ex.: `git tag v5.3.1 && git push --tags`.
3. **Gerar o sha256 do tarball** e colocar no manifest:

   ```bash
   curl -sL https://github.com/inter-estudios-developers/FinanFacil/archive/refs/tags/v5.3.1.tar.gz | sha256sum
   ```

   Troque a URL no manifest para `.../archive/refs/tags/v5.3.1.tar.gz`
   e cole o hash no lugar dos zeros.
4. **Testar o build localmente** (opcional, mas recomendado):

   ```bash
   sudo apt install flatpak-builder   # ou o pacote equivalente
   flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
   flatpak install flathub org.gnome.Platform//48 org.gnome.Sdk//48
   flatpak-builder --user --install --force-clean build-flatpak flatpak/com.intervx.finanfacil.yml
   flatpak run com.intervx.finanfacil
   ```

## Enviando ao Flathub

1. Entre em https://flathub.org e clique em **Publish** → **New app**.
2. O Flathub pede o link do manifest no seu repositório — cole:
   `https://github.com/inter-estudios-developers/FinanFacil/blob/main/flatpak/com.intervx.finanfacil.yml`
   (ou use a integração que lê o repo direto).
3. Eles abrem um Merge Request no repositório `flathub/flathub` com o
   manifest; a revisão automatizada (lint + build no CI) leva alguns
   minutos e um mantenedor revisa depois.
4. Aprovado → o app aparece em https://flathub.org/apps/details/com.intervx.finanfacil
   e o usuário instala com:

   ```bash
   flatpak install flathub com.intervx.finanfacil
   ```

## Atualizações futuras

A cada release: suba a tag, gere o novo tarball, atualize `url` +
`sha256` no manifest e adicione um `<release>` novo no metainfo.
O Flathub detecta a mudança e o app atualiza sozinho na máquina do
usuário (`flatpak update`).

## Notas / limitações conhecidas

- **Autostart** (`inicialization_app`): o app grava o `.desktop` em
  `~/.config/autostart`, que dentro do sandbox vai para
  `~/.var/app/com.intervx.finanfacil/` e **não** inicia no login do
  host. Se quiser suportar autostart no Flatpak, é preciso exportar o
  arquivo para o autostart real do usuário (mudança de código futura).
- **Protocolo `finanfacil://`**: o `.desktop` declara
  `MimeType=x-scheme-handler/finanfacil`. No Flatpak isso funciona via
  portal; se o retorno do site não abrir o app, revisar se o desktop
  file exportado está sendo associado ao esquema.
- O app continua funcionando 100% como cliente web — toda a lógica de
  licença/ativação é remota, então nada muda para o usuário final.
