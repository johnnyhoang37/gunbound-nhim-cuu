# Gunbound Mini HD Online v1.3 - Mobile HUD & Avatar

Nang cap tu v1.2 Rules Fixed. Chi thay doi index.html va online.js. Firebase config, Rules va co che phong roomsV12 giu nguyen.

## Cap nhat GitHub Pages
1. Luu ban v1.2 de du phong.
2. Giai nen ZIP va upload **index.html** + **online.js** vao thu muc goc branch main cua repository `johnnyhoang37/gunbound-nhim-cuu`. Commit changes.
3. Khong can thay Firebase Rules neu ban da Publish ban v1.2-fixed; file JSON trong ZIP chi dung de sao luu. Khong sua firebase-config.js.
4. Kiem tra GitHub Actions va mo https://johnnyhoang37.github.io/gunbound-nhim-cuu/?v=1.3 sau khi Pages deploy xong. Ctrl+F5 tren may tinh; tren dien thoai tai lai trang/thu tab an danh neu con thay ban cu.
5. Moi nguoi phai dung v1.3 va tao phong moi. Khong dung lan lon client v1.2 va v1.3 trong cung phong.

## Tinh nang
- Tieu de ngan gon GUNBOUND MINI HD.
- Online: sau khi tao/vao phong, nhap ten (toi da 20 ky tu Unicode), chon avatar, nhan Luu ten & avatar. Avatar doc lap voi nhan vat va xe. Ten va avatar duoc truyen theo ID va chuoi ngan; khong truyen anh base64 qua Firebase.
- 19 avatar: 9 cu va 10 moi. Doraemon, Nobita, Shizuka, Son Goku, Vegeta, Krillin (SVG minh hoa don gian); Trang Ti, Suu, Dan, Meo (cat tu anh nguoi dung cung cap). Khong su dung CDN anh ben ngoai. Khong phai anh chinh thuc cua phim. Anh va nhan vat co the co quyen so huu tri tue cua ben thu ba; luu y khi cong khai.
- Nut An map / Mo map. Che do ngang ngan mac dinh an map; zoom +/- va reset van su dung duoc. Tuy chon rieng tren moi may.
- Doc: thanh luc rieng nguyen hang, chieu cao 30px, giu 4 nut vat pham va nut ban.
- Ngang ngan: thanh tren va duoi gon, nut ban/di chuyen van co; camera thay doi ty le de tranh cat qua nhieu theo chieu doc. Bo dem LIFE lon an tren mobile de tiet kiem cho; HP tren xe van hien thi.
- Offline, chat, mat khau, AI, lam muot, dau lai va chuyen host: giu co che v1.2, khong thay doi giao thuc co ban.

## Kiem thu
Da kiem tra cu phap Node.js cho script engine va online.js. Chromium chay bang HTML noi bo (CSS utility mo phong, Firebase mock), kiem tra avatar tai du 19 anh, Offline bat dau, HUD doc/ngang, an/mo minimap, gui payload ho so, pack/unpack ten va avatar, va hien thi ten co ky tu HTML an toan trong bang ket qua. Chua kiem thu SDK Firebase that, CSS Tailwind CDN that, host migration hay tran dau tren hai thiet bi that. Can kiem thu lai sau khi deploy.

1. Offline: vao tran, doi huong man hinh va giu/tha nut ban, kiem tra thanh luc, zoom, vat pham.
2. Online 1vs1: moi may chon ten/avt khac nhau, nhan Luu; kiem tra ca hai man hinh lobby, chat va tran dau hien dung.
3. Dau lai: ten/avatar va xe giu nguyen. Thu 2vs2, AI, mat khau va chuyen host.
4. Kiem tra ca man hinh doc va ngang tren dien thoai that. Neu loi, chup man hinh va bao kich thuoc/man hinh dang xoay.

## v1.4 - Fullscreen, HP and damage ranking
- Offline and Online host: request fullscreen on match entry; guests retry on first trusted interaction if browser blocks automatic entry.
- F11 button and desktop F11 shortcut (when browser delivers key event). ESC / return to lobby exits game-managed fullscreen. Native browser ESC may first exit fullscreen without leaving battle.
- Remaining HP shown numerically next to health bar. Ranking sorts damage descending, then kills, remaining HP and slot ID. No changes to winner calculation.
- Replace index.html and online.js together; Firebase configuration and rules unchanged. All clients should reload and create a new room.
- Browser fullscreen support varies; iPhone Safari may not support arbitrary-element fullscreen. No live Firebase or physical-device test performed for v1.4.
