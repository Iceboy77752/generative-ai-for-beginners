GTA BIGFOOT — SHORT, SCRIPT v5

Status: DRAFT — NOT APPROVED
Written: 20 December 2026
Supersedes: SCRIPT-v4.md on orthography only. Not one word of content, no
claim, no joke, no beat and no line count is changed.

THE OWNER'S INSTRUCTION: "وقتی اعداد و حرف‌های لاتین تو متن قاطی میشه،
جاهای کلمات قاطی میشه و خوندن جمله خیلی سخت میشه. این رو درست کن."

================================================================================
WHAT THE PROBLEM ACTUALLY IS
================================================================================

This is bidirectional text reordering, and it is not a typo the owner is seeing
— it is correct Unicode behaviour producing an unreadable line.

A Persian paragraph runs right to left. A run of Latin letters or ASCII digits
inside it runs left to right, so the renderer opens an embedded LTR island.
Characters that have no direction of their own — the comma, the full stop, the
em dash, the ellipsis, the quotation marks, the colon — take their direction
from whatever is beside them. Next to an LTR island they are pulled INTO the
island and are drawn on its far side. So a line written

    ۲۰۱۳، تو GTA V، یه مأموریت مخفی گذاشتن —

can be drawn with both commas and the dash sitting in places the writer never
put them, and the reader has to reconstruct the sentence. Phones are worse than
desktops because the rendering engine differs between apps, so the same line
copied from here into Telegram, into a notes app and into a caption editor can
reorder three different ways.

WHY NOT FIX IT WITH DIRECTION MARKS. The usual repair is to wrap each Latin run
in invisible characters — U+200F RIGHT-TO-LEFT MARK, or U+2068/U+2069 isolates.
It works, but it is the wrong fix here for two reasons. They are invisible, so
neither the owner nor anyone else can see whether they survived; and they are
routinely stripped when text is copied between applications, which is exactly
what the owner does with every script, from a phone. A fix that silently
disappears is worse than no fix, because the line looks correct here and breaks
later.

THE FIX USED INSTEAD. Remove the cause. This is a script to be SPOKEN. A
narrator reading "CJ" says "سی‌جی"; a narrator reading "۲۰۰۴" says "دوهزار و
چهار". Writing what is actually said leaves no Latin letter and no digit in the
body, so there is no LTR island, no neutral character to be captured, and the
line renders identically in every application on every device.

A SECOND BENEFIT, FOR THE VOICE. Text-to-speech switches pronunciation model
when it meets Latin script inside Persian. A Persian voice given "GTA V" will
read it with a Persian letter-by-letter reading, or in English, or skip it — the
behaviour is not predictable and differs by model and version. Spelling it in
Persian letters removes that variable before we spend a single character of
generation on it. This matters more here than usual, because §11.1 category 2
makes every generated take a recorded item; a take ruined by mispronunciation is
a take that still has to be recorded and still costs.

================================================================================
WHAT CHANGED, WORD BY WORD
================================================================================

    CJ            ->  سی‌جی
    GTA V         ->  جی‌تی‌ای فایو
    GTA 6         ->  جی‌تی‌ای سیکس
    سال ۲۰۰۴      ->  سالِ دوهزار و چهار
    ۲۰۱۳          ->  دوهزار و سیزده

"فایو" and "سیکس" are how the Iranian gaming audience says these titles aloud.
"جی‌تی‌ای پنج" and "جی‌تی‌ای شش" are also current and are a direct swap if the
owner prefers them; nothing else in the line needs touching.

Already Persian and therefore untouched: راکستار, سن‌اندریس, صددرصد.

================================================================================
SCRIPT
================================================================================

--- BEGIN ---

ریکی:  پشمام! مطمئنم روحتم خبر نداشته که
       راکستار تو سن‌اندریس هیچ‌وقت پاگنده نساخته بود —                   [C2]

رمز:   خب پس تمومه. خدافظ.

ریکی:  کجا؟! نذاشتی حرفم تموم شه!
       نساخته بود — ولی گیمرا مجبورش کردن که بسازه!                      [C3]

رمز:   مجبورش کردن؟ چیکار کردن، نامه نوشتن؟

ریکی:  بدتر! سالِ دوهزار و چهار، چندتا عکسِ تار از جنگل پخش شد.
       ملت شبا می‌رفتن تو کوه دنبالش.                                    [C1]

رمز:   تو مه؟ دنبالِ چیزی که هیچ‌کس ندیده بودش؟

ریکی:  ندیده بودن! شنیده بودن.                                           [C4]

ریکی:  و بعد فایلای بازی رو شخم زدن.
       هیچی. نه مدلی، نه کدی، هیچی.                                      [C2]

رمز:   دیدی گفتم تمومه! حالا بگو اون صدا چی بود.

ریکی:  وایسا، بذار اول پرونده رو…

رمز:   ریکی!

ریکی:  باشه بابا! یکی از برنامه‌نویسای خودِ بازی تعریف کرده:
       صدای قاروقورِ شکمِ خودِ سی‌جی بود.                                [C5]

رمز:   …

رمز:   یعنی ملت شبا تو کوه، دنبالِ گشنگیِ یه نفر می‌گشتن؟

ریکی:  دقیقاً! و اینجاست که راکستار تلافی کرد.
       دوهزار و سیزده، تو جی‌تی‌ای فایو، یه مأموریت مخفی گذاشتن —
       پشتِ قفلِ صددرصدِ بازی. اسمش: «آخرین نفر».                        [C6]

رمز:   بالاخره گرفتیمش؟

ریکی:  می‌گیریمش. ماسکشو که می‌کشی پایین…
       یه مردکِ خل‌وچل تو لباسِ پشمالو.                                  [C7]

رمز:   نَـههه! …پشمام.

ریکی:  پرونده بسته‌ست — مگر اینکه تو جی‌تی‌ای سیکس یه عکسِ تار دیده باشی.
       که اون‌وقت دوباره رو جلدِ این پرونده می‌نویسم:

--- END ---

================================================================================
ON-SCREEN TEXT IS A SEPARATE DECISION, AND IT SHOULD GO THE OTHER WAY
================================================================================

The rule above governs the SPOKEN text only. It should not be carried into the
captions and on-screen titles, and the reason comes from this channel's own
data.

CHANNEL-READ-2026-12-20.md established that reach on this channel is decided by
recognition: all three videos that broke out open on a subject the viewer
recognises instantly, and all nine that did not must first introduce theirs. A
Latin "GTA" is recognised in a thumbnail or a caption by an audience that has
seen that logo for twenty years. "جی‌تی‌ای" is not — it has to be read before it
is recognised, and in the first second of a Short there is no time to read.

So the recommendation is a split, and it costs nothing because the two are
produced separately anyway:

  SPOKEN   — Persian letters only, as in the script above. No bidi problem, no
             mispronunciation risk, and nobody hears spelling.
  ON SCREEN — Latin where the Latin form is the recognisable one: GTA, GTA V,
             GTA 6, CJ, Rockstar. These sit in short caption lines or titles
             that are usually all-Latin or stand alone, where there is no long
             Persian sentence around them for the reordering to damage. Where a
             Latin word must sit inside a Persian caption line, the safe layout
             is to put it at the START or the END of the line, never between two
             Persian words with punctuation on both sides.

This belongs in the visual production sheet, which does not exist yet.

================================================================================
UNCHANGED FROM v4
================================================================================

Claim ledger C1 to C7: identical. No claim added, removed, strengthened or
weakened. رمز's line count: unchanged at 8 spoken plus one silent. The opening
formula, the interruption gag, the running gag, the silent beat, the two
payoffs, the loop ending: all unchanged. The three interchangeable openings
listed in SCRIPT-v4.md still apply, with the same recommendation, and the
no-gameplay-footage recommendation and the two YouTube policy findings recorded
in SCRIPT-v3.md stand.

================================================================================
STILL OPEN
================================================================================
 - Unanswered since v2: this is a rebuild of a video lost in the computer fire.
   Reproduce it as the owner remembers it, or differ deliberately?
 - C5, the midpoint payoff, still rests on a search summary rather than direct
   retrieval of a named article.
 - Owner approval of the script and of CHARACTERS.md.
 - Two voices, each its own entry under SYSTEM SPECIFICATION v1.12 §11.1
   category 2.
 - No visual production sheet yet. It must carry the no-gameplay-footage item
   and the on-screen Latin rule above.
