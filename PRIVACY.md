# Dablijha privacy policy

Last updated: 7 December 2026 (the game's own server keeps your progress; history of dubbed scenes on your computer)

Dablijha is a desktop game for dubbing film scenes with friends. From version 0.3.4 it has a small server of its own, so your progress follows you and is not lost with your computer.

## The game's server

The server runs on Cloudflare (Workers and a D1 database, stored in Western Europe). For each player it keeps:

- how you play: as a guest, or signed in with Discord or Google, and your account id there,
- your display name, colour and the address of your profile picture,
- your level and experience, and how many scenes, lines, votes and wins you have,
- your dB (the game's points), the decorations you own and the ones you wear,
- your friend ID with the key behind it, so the same ID follows you to another computer, and your friend list (your friends' IDs, names and pictures, and open requests),
- when the account was made and when it was last used.

To sign you in on the next start, your computer keeps a random session key; the server keeps only a scrambled copy of it (SHA-256), and an unused session ends after 180 days. To stop floods of new guest accounts, the server keeps a scrambled form of your internet address for the current day.

Your voice recordings, scenes, chat and videos are never sent to the server.

## Signing in with Discord or Google

Signing in is optional; you can also play as a guest with a name you type. When you sign in later, your guest progress moves to that account, so nothing is lost.

When you sign in, the sign-in page opens in your own web browser, so the game never sees your password. The game asks only for your basic public profile (Discord: `identify`; Google: `openid profile`). The access token is sent once to the game's server, which uses it to check the profile with Discord or Google and then drops it. The game does not ask for your email address, contacts, files or anything else, and does not post anything for you.

## What other players see

When you are in a room, the other players in that room see your display name, your picture, your level, your decorations, your friend ID, how many scenes, lines, votes and wins you have, and whether you signed in with Discord or Google. Your account id is not sent to them.

## Voice recordings and chat

The lines you record, the scenes and the room chat go only to the players in your room, encrypted. When it can, the game connects your computer straight to each player's computer (so scenes arrive at the speed of your internet); otherwise they go through public relay servers that cannot read them. A direct connection means the players in your room can see your computer's internet address, as in most online games. To find that address the game asks a public STUN server (Google or Cloudflare), which sees the address but nothing of the game.

Recordings are kept on the computers of the players in the room. Each scene your room reviews is also kept in the game's history on your own computer (the finished sound and the picture, the last 30 scenes), so you can save it as a video later; you can remove any of them from the history window. A video file is saved only when you choose to save it.

## Friends

While the game is open it stays connected to the same public relay servers, so friend requests and invites can reach you. A friend request carries your display name, colour and picture; only somebody who knows your ID can read it. Between friends, "I am online", "I am in a room" and invites (with the room code) are encrypted so that only the two of you can read them. Requests and invites only arrive while both games are open; your friend list itself is kept with your account on the game's server (see above).

## No tracking

The game has no ads, no analytics and no tracking. Nothing is sold or shared with anybody.

## Removing your data

Signing out removes the session key from your computer; uninstalling the game removes everything it kept on your computer, history included. To have your account removed from the game's server, open an issue (address below) with your friend ID, and it will be deleted. You can also remove the game's access in your Discord or Google account settings.

## Contact

Questions: open an issue at https://github.com/vnd8/dablijha/issues

---

<div dir="rtl">

# سياسة الخصوصية لدبلجها

دبلجها لعبة على الكمبيوتر لدبلجة مشاهد الأفلام مع أصحابك. من نسخة 0.3.4 صار لها سيرفر صغير خاص فيها، عشان تقدّمك يمشي معك وما يروح لو راح جهازك.

- **السيرفر** على كلاودفلير (مخزّن في غرب أوروبا)، ويحفظ لكل لاعب: طريقة دخوله (ضيف أو ديسكورد أو قوقل) ورقم حسابه هناك، اسمه ولونه ورابط صورته، مستواه وخبرته وعدد مشاهده وجمله وتصويتاته وفوزاته، الديسيبل والزينة اللي يملكها واللي لابسها، رقم الصديق مع المفتاح اللي وراه (عشان نفس الرقم يمشي معك لجهاز ثاني) وقائمة أصدقائه، ومتى انسوى الحساب وآخر مرة استُخدم.
- عشان تدخل تلقائي المرة الجاية، جهازك يحفظ مفتاح دخول عشوائي، والسيرفر يحفظ نسخة مشفّرة منه بس، وينتهي لو ما استخدمته ١٨٠ يوم. وعشان ما ينسوى ضيوف كثير بالغلط، السيرفر يحفظ شكل مشفّر من عنوان نتك لليوم نفسه بس.
- **تسجيلاتك والمشاهد والشات والفيديوهات ما تروح للسيرفر أبدًا.**
- **الدخول بديسكورد أو قوقل اختياري**، وتقدر تلعب كضيف. ولو دخلت بعدين بحساب، تقدّمك كضيف ينتقل له وما تخسر شي.
- صفحة الدخول تنفتح في متصفحك أنت، فاللعبة ما تشوف كلمة السر أبدًا. الرمز اللي يرجع من ديسكورد أو قوقل يروح لسيرفر اللعبة مرة وحدة عشان يتأكد من حسابك، وبعدها ينرمى.
- ما تاخذ إيميلك ولا أصحابك ولا ملفاتك، وما تنشر شي باسمك.
- اللاعبين اللي معك في الغرفة يشوفون اسمك وصورتك ومستواك وزينتك ورقم صديقك وعدد مشاهدك وجملك وتصويتاتك وفوزاتك ونوع الدخول. رقم حسابك ما يوصلهم.
- التسجيلات الصوتية والمشاهد والشات تروح بس للاعبين اللي في غرفتك، ومشفّرة بحيث ما أحد غيرهم يقدر يقراها.
- إذا أمكن، اللعبة توصل جهازك بأجهزة اللاعبين مباشرة عشان المشاهد توصل بسرعة نتك، وهذا يخلي اللي في غرفتك يشوفون عنوان نتك (مثل أغلب ألعاب الأونلاين). ولمعرفة هالعنوان تسأل سيرفر عام من قوقل أو كلاودفلير، وهو يشوف العنوان بس وما يشوف شي من اللعبة.
- **السجل:** كل مشهد تراجعونه في الغرفة ينحفظ في سجل اللعبة على جهازك أنت (الصوت النهائي والصورة، آخر ٣٠ مشهد) عشان تحفظه فيديو بعدين، وتقدر تحذف أي واحد منها من نافذة السجل.
- **الأصدقاء:** وهي مفتوحة تبقى اللعبة متصلة بالسيرفرات العامة عشان توصلك الطلبات والدعوات. طلب الصداقة فيه اسمك ولونك وصورتك، وما يقراه إلا اللي يعرف رقمك. وبين الأصدقاء، "متصل" و"داخل غرفة" والدعوات مشفّرة ما يقراها إلا أنتم الاثنين. قائمة أصدقائك تنحفظ مع حسابك في سيرفر اللعبة.
- ما فيه إعلانات ولا تتبّع، وما نبيع ولا نشارك أي شي.
- تسجيل الخروج يمسح مفتاح الدخول من جهازك، وحذف اللعبة يمسح كل اللي حفظته في جهازك. ولو تبي حسابك ينمسح من السيرفر، افتح طلب في صفحة اللعبة على قيت هب مع رقم صديقك وينحذف. وتقدر تشيل صلاحية اللعبة من إعدادات حسابك في ديسكورد أو قوقل.

</div>
