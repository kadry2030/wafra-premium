# Photo credits

The offer cards use photographs instead of the original flat icons. Every file below is
freely licensed for commercial use. Pexels images are used under the
[Pexels licence](https://www.pexels.com/license/) (free to use, no attribution required);
the one Wikimedia Commons image is CC BY-SA 3.0 and credited as that licence requires.

All files are cropped to 16:10 at 720×450, stripped of metadata, and re-encoded as WebP
(quality 72) so each card image is roughly 20–65 KB.

| File | Used for | Subject | Source | Photographer | Licence |
|---|---|---|---|---|---|
| `food-koshary.webp` | كشري التحرير (meal) | Close-up of koshary on a plate | [Pexels 10445962](https://www.pexels.com/photo/close-up-shot-of-koshary-on-a-plate-10445962/) | MADEINEGYPT.CA | Pexels licence |
| `food-feteer.webp` | فطاطري سموحة (bakery) | Stack of freshly cooked layered flatbread | [Pexels 39833402](https://www.pexels.com/photo/stack-of-freshly-cooked-indian-parathas-39833402/) | Jahra Tasfia Reza | Pexels licence |
| `food-maamoul.webp` | حلويات النخبة (dessert) | Maamoul cut open, date filling, icing sugar | [Wikimedia Commons: MaamoulCutInHalf.jpg](https://commons.wikimedia.org/wiki/File:MaamoulCutInHalf.jpg) | Cactus26 | CC BY-SA 3.0 |
| `food-kebab.webp` | مشويات الشام (grill) | Grilled kofta kebabs on skewers | [Pexels 6419732](https://www.pexels.com/photo/grilled-beef-kebab-on-skewers-6419732/) | Polina Tankilevitch | Pexels licence |
| `food-caesar.webp` | كافيه لافندر (healthy) | Caesar salad with grilled chicken and croutons | [Pexels 20321601](https://www.pexels.com/photo/delicious-caesar-salad-with-chicken-and-croutons-20321601/) | Sylwester Ficek | Pexels licence |
| `food-veg.webp` | بقالة الحاج سيد (grocery) | Fresh vegetables in a woven basket | [Pexels 5425894](https://www.pexels.com/photo/fresh-vegetables-on-a-woven-basket-5425894/) | Nataliya Vaitkevich | Pexels licence |
| `food-shawarma.webp` | default for new merchant listings (meal) | Shawarma wraps cut in half | [Pexels 28897047](https://www.pexels.com/photo/delicious-shawarma-wraps-with-fresh-ingredients-28897047/) | ahmed kh. jami | Pexels licence |

## How a listing picks its photo

The six seed listings each carry their own photo. A listing created on the merchant screen
has no photo of its own, so it takes the default for its category: meal → shawarma,
bakery → feteer, dessert → maamoul, grill → kebab, healthy → caesar, grocery → vegetables.
That mapping is in `CAT_PHOTO` in `src/core.js`.

Every `<img>` carries alt text in both languages (`altAr` / `altEn`), and the six seed
photos also carry their own alt text describing what is in the frame.
