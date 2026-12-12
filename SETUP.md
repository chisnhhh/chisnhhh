# CÃ i Ä‘áº·t profile GitHub

## 1. Táº¡o repo Ä‘áº·c biá»‡t

Repo **pháº£i trÃ¹ng tÃªn vá»›i username** thÃ¬ GitHub má»›i render nÃ³ thÃ nh profile.

```
github.com/chisnhhh/chisnhhh   â† public, tick "Add a README file"
```

## 2. Copy file

```
chisnhhh/
â”œâ”€â”€ README.md
â”œâ”€â”€ assets/
â”‚   â”œâ”€â”€ banner.svg
â”‚   â”œâ”€â”€ divider.svg
â”‚   â””â”€â”€ footer.svg
â””â”€â”€ .github/
    â””â”€â”€ workflows/
        â””â”€â”€ snake.yml
```

## 3. Thay placeholder

TÃ¬m & thay toÃ n repo (`Ctrl+Shift+H` trÃªn VS Code):

| Placeholder | Thay báº±ng |
|---|---|
| `chisnhhh` | username GitHub (chá»¯ thÆ°á»ng) |
| `chisnhhh` | tÃªn hiá»ƒn thá»‹ |
| `chisnhhh@users.noreply.github.com` | email |
| `YOUR_HANDLE` | handle LinkedIn / X |
| `YOUR_ID` | Discord user ID |

Trong `assets/banner.svg` sá»­a 2 chá»—:

```xml
<text ... >chisnhhh</text>                      <!-- tÃªn lá»›n -->
<text ... >Backend Â· Systems Â· Automation</text> <!-- phá»¥ Ä‘á» -->
```

CÃ³ thá»ƒ Ä‘á»•i `width="248"` cá»§a pill "open to collab" náº¿u chá»¯ dÃ i hÆ¡n.

## 4. Báº­t Actions

- Tab **Actions** â†’ *I understand my workflows, go ahead and enable them*
- Cháº¡y `Generate Snake` má»™t láº§n báº±ng **Run workflow**
- Sau ~1 phÃºt cÃ³ branch `output` â†’ áº£nh snake trong README sáº½ sá»‘ng

ChÆ°a báº­t Actions thÃ¬ block snake sáº½ hiá»‡n áº£nh vá»¡ â€” báº­t xong lÃ  háº¿t.

## 5. Cache áº£nh (tuá»³ chá»n)

GitHub cache áº£nh ngoÃ i khÃ¡ lÃ¢u. Muá»‘n stats cáº­p nháº­t ngay, thÃªm `&cache_seconds=1800` vÃ o URL `github-readme-stats`.

## Äá»•i theme

ToÃ n bá»™ báº£ng mÃ u náº±m á»Ÿ 3 chá»—:

- `assets/*.svg` â€” `#22D3EE` (cyan), `#A78BFA` (violet), `#F472B6` (pink), `#0D1117` (ná»n)
- README â€” tham sá»‘ `bg_color`, `title_color`, `icon_color`
- Badge â€” `color=` vÃ  `labelColor=`

Äá»•i 3 mÃ£ mÃ u Ä‘áº§u lÃ  ra báº£ng mÃ u hoÃ n toÃ n khÃ¡c, má»i thá»© váº«n khá»›p.

VÃ­ dá»¥ bá»™ khÃ¡c:

| Bá»™ | Accent 1 | Accent 2 | Accent 3 |
|---|---|---|---|
| Neon (máº·c Ä‘á»‹nh) | `22D3EE` | `A78BFA` | `F472B6` |
| Matrix | `22C55E` | `4ADE80` | `86EFAC` |
| Sunset | `FB923C` | `F43F5E` | `FACC15` |
| Mono | `E5E7EB` | `9CA3AF` | `6B7280` |

## Máº¹o giá»¯ README gá»n

- Stats card nÃ o load cháº­m/xoay mÃ£i â†’ dÃ¹ng `github-readme-stats.vercel.app` báº£n `api` khÃ¡c hoáº·c bá» Ä‘i
- áº¢nh ngoÃ i cháº¿t thÃ¬ xoÃ¡ cáº£ dÃ²ng, Ä‘á»«ng Ä‘á»ƒ icon vá»¡
- Äá»«ng nhÃ©t quÃ¡ 6 áº£nh stats â€” trang náº·ng, GitHub render cháº­m
