# لازم أنيميتور — Lazem Animator

بعد ما تعمل الشخصية في لازم كريتور وتحفظها `.character`، ترميها في المكتبة، تختارها
بالاسم، تختار وضعية، وتشغّلها على المسرح.

**اللينك:** https://hazemyt55.github.io/Lazem-Animator/

## بتعمل إيه

- **مكتبة** فيها 140 شخصية بأسمائها العربية، وبحث بالاسم.
- **مسرح** بيرسم الشخصية واقفة في الوضعية اللي تختارها.
- **16 وضعية**: وقوف، سلام، بيسلّم بإيده، رقص، تفكير، خطأ، بيصفّق، ماشي، بيجري،
  بيشاور، قاعد، تليفون، بيستنى، بيضحك، بلاش، سؤال.
- **الوش بيتغير مع الوضعية**: بق مفتوح في الضحك، حواجب مايلة في السؤال، عين ضيقة في التفكير.
- **كل شخصية بنسبها**: الطول، العرض، حجم الراس، البطن، الحوض — الطفل بيبان طفل، والتقيل بيبان تقيل.
- **استيراد** `.character` أو `.lzc.json`، و**تصدير** «حفظ .character» بينزّل ملف نصّي.
- المكتبة بتتحفظ في المتصفح، بتفضل بعد ما تقفل.

## صيغة `.character`

نصّ عادي، سطر لكل حاجة، تعدّله في أي محرر. مثال:

```
format lazmi-character/1
id c004
name حسن
body shoulder=0.4278 waist=0.3674 hips=0.386 height_cm=106
look height=0.614 width=0.93 head=1.173 belly=0 hipw=0 hair=short garment=tee beard=0
face eye_w=0.0145 eye_h=0.0095 eye_gap=0.0391 lash=0.32 mouth_w=0.0209
colour skin=#6b4226 hair=#1a1520 shirt=#c9637a pants=#2a3346
pose stand
note طفل
```

مفيش تركيب، مفيش سيرفر. الملف `index.html` لوحده فيه كل حاجة ويشتغل من `file://` كمان.

---

# Lazem Animator (English)

Design a character in Lazem Creator, save it as a `.character` file, drop it in the library, pick it by name, pick a pose and play it on the stage.

**Live:** https://hazemyt55.github.io/Lazem-Animator/

- Library of 140 people by Arabic name, searchable.
- 16 poses: stand, salam, wave, dance, think, error, clap, walk, run, point, crouch, phone, wait, laugh, stop, question.
- Each pose also changes the face (laugh opens the mouth, question pulls the brows in, think narrows the eyes).
- Every character keeps its own proportions from its file (height, width, head size, belly, hips), so a child looks like a child.
- Import `.character` / `.lzc.json`, export the current character as a `.character` text file.

Plain HTML/CSS/JS in one file. No install, no network, no build step.
