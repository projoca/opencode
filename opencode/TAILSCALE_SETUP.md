# Tailscale — setup de nomes e SSH

## Estado atual (antes da execução)
- Synology (este PC, self): `conect-1.tail8060c1.ts.net` → `100.71.215.88`
- Node antigo/inválido: `conect.tail8060c1.ts.net` → `100.100.129.6` (offline)
- Android: `joilton.tail8060c1.ts.net` → `100.125.198.73` (online)

## 1) Remover node antigo
Abra: https://login.tailscale.com/admin/machines
- Deletar a máquina antiga **`conect`** (`100.100.129.6`, ID `nSk6CuQPcs11CNTRL`)
- Isso libera o nome `conect` para o Synology.

## 2) Renomear Synology `conect-1` → `conect` e ativar Tailscale SSH
No terminal do Synology (com senha de admin):
```sh
sudo tailscale up --hostname=conect --ssh --reset
```
DNS final:
```text
conect.tail8060c1.ts.net
```
SSH de outro dispositivo:
```sh
ssh joilton@conect.tail8060c1.ts.net
```

## 3) Renomear Android (Moto G) e ativar SSH
No Termux do Android:
```sh
sudo tailscale up --hostname=moto-g --ssh --reset
```
DNS final:
```text
moto-g.tail8060c1.ts.net
```

## 4) Validar
```sh
tailscale status
```
Esperado:
- `conect.tail8060c1.ts.net` (Synology) online
- `moto-g.tail8060c1.ts.net` (Android) online
- Sem `conect-1` e sem o node antigo `100.100.129.6`
