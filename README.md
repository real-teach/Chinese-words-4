<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chinese Vocabulary Master</title>
<style>
:root{
 --bg:#f3f7f1;--card:#fff;--green:#63866a;--dark:#34563b;
 --light:#e4eee1;--border:#dce7d9;--text:#344437;
 --muted:#879486;--red:#c46e6e;--gold:#d5a84c;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,sans-serif}
header{background:linear-gradient(135deg,#dcebd8,#f5f8f1);text-align:center;padding:35px 15px}
header h1{color:var(--dark);font-size:clamp(27px,5vw,40px);margin:0}
header p{color:#718472;margin:10px 0 0}
nav{position:sticky;top:0;z-index:10;background:#f8faf6;display:flex;justify-content:center;flex-wrap:wrap;gap:7px;padding:12px;box-shadow:0 3px 12px #0000000b}
nav button,.btn{border:0;border-radius:20px;padding:10px 15px;background:var(--light);color:var(--dark);cursor:pointer;font-size:13px}
nav button.active,.btn.primary{background:var(--green);color:white}
button:hover{filter:brightness(.97)}
main{max-width:1100px;margin:auto;padding:25px 16px 55px}
.section{display:none}.section.active{display:block}
h2{color:var(--dark);margin-top:5px}
h3{color:var(--dark)}
.sub{color:var(--muted);font-size:14px;line-height:1.6}
.panel{background:white;border:1px solid var(--border);border-radius:18px;padding:20px;margin:17px 0;box-shadow:0 4px 15px #304d3510}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:20px 0}
.stat{background:white;border:1px solid var(--border);border-radius:14px;padding:14px;text-align:center}
.stat b{display:block;color:var(--green);font-size:24px;margin-bottom:5px}
.stat span{font-size:12px;color:var(--muted)}
.progress{height:9px;background:#e8eee5;border-radius:10px;overflow:hidden;margin-top:12px}
.progress div{height:100%;width:0;background:var(--green);transition:.3s}
.toolbar{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin:15px 0}
input,select{border:1px solid var(--border);border-radius:10px;padding:11px 13px;font-size:15px;background:#fff;color:var(--text)}
input:focus{outline:2px solid #c8ddc6}
.search{width:100%;max-width:400px}
.flashcard{background:white;border:1px solid var(--border);border-radius:22px;max-width:600px;min-height:290px;margin:25px auto;padding:30px;text-align:center;display:flex;flex-direction:column;justify-content:center;align-items:center;cursor:pointer;box-shadow:0 8px 25px #304d3510}
.flashcard .hanzi{font-size:clamp(35px,8vw,55px);font-weight:bold;color:var(--dark);line-height:1.5}
.flashcard .pinyin{font-size:20px;color:var(--green);margin:12px 0}
.flashcard .translation{font-size:17px;line-height:1.7}
.flashcard .tap{color:var(--muted);font-size:12px;margin-top:20px}
.card-controls{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
.counter{text-align:center;color:var(--muted);font-size:13px}
.list{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:10px}
.word-row{background:white;border:1px solid var(--border);border-radius:12px;padding:13px;display:grid;grid-template-columns:1fr auto;gap:8px;align-items:center}
.word-row .zh{font-size:20px;color:var(--dark);font-weight:bold}
.word-row .py{font-size:13px;color:var(--green);margin-top:4px}
.word-row .ru{font-size:13px;color:var(--muted);margin-top:4px}
.word-row button{border:0;border-radius:10px;padding:7px 10px;background:var(--light);color:var(--dark);cursor:pointer}
.exercise{background:white;border:1px solid var(--border);border-radius:18px;padding:22px;margin:18px 0}
.question{font-size:23px;font-weight:bold;color:var(--dark);margin:15px 0;line-height:1.6;overflow-wrap:anywhere}
.question.small{font-size:18px}
.options{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:15px 0}
.option{background:#f7faf5;border:1px solid var(--border);border-radius:12px;padding:13px;text-align:left;cursor:pointer;font-size:15px;color:var(--text)}
.option.correct{background:#e0f0df;border-color:#80ae7f}
.option.wrong{background:#f8e4e1;border-color:#d58b83}
.feedback{min-height:25px;margin-top:12px;font-weight:bold;font-size:14px}
.feedback.good{color:#54865a}.feedback.bad{color:var(--red)}
.answer-line{display:flex;gap:9px;flex-wrap:wrap}
.answer-line input{flex:1;min-width:180px}
.big-input{width:100%;font-size:18px}
.reveal{display:none;background:#f0f6ed;border-radius:12px;padding:13px;margin-top:12px;line-height:1.7}
.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:15px}
.tag{display:inline-block;background:var(--light);color:var(--dark);border-radius:12px;padding:5px 9px;font-size:12px}
footer{text-align:center;color:var(--muted);font-size:13px;padding:25px;line-height:1.8}
@media(max-width:550px){
 .options{grid-template-columns:1fr}
 .stats{gap:6px}
 .stat{padding:10px 5px}
 .stat b{font-size:20px}
 .exercise{padding:16px}
}
</style>
</head>
<body>

<header>
<h1>中文词汇记忆计划 🌿</h1>
<p>Chinese Vocabulary Master · Учим слова, выражения и целые предложения</p>
<p>229 пунктов · Карточки · Тесты · Письменная практика</p>
</header>

<nav>
<button class="active" onclick="showTab('home',this)">Главная</button>
<button onclick="showTab('cards',this)">Карточки</button>
<button onclick="showTab('list',this)">Весь список</button>
<button onclick="showTab('mc',this)">Выбери перевод</button>
<button onclick="showTab('ruzh',this)">Русский → китайский</button>
<button onclick="showTab('py',this)">Пиньинь</button>
<button onclick="showTab('mistakes',this)">Мои ошибки</button>
</nav>

<main>

<section id="home" class="section active">
<h2>Твоя система запоминания</h2>
<p class="sub">Все слова и выражения перемешиваются. Каждое упражнение берёт небольшую группу, чтобы можно было сосредоточиться на запоминании, а не на бесконечной прокрутке.</p>

<div class="stats">
<div class="stat"><b id="totalStat">229</b><span>Всего пунктов</span></div>
<div class="stat"><b id="knownStat">0</b><span>Отмечено «знаю»</span></div>
<div class="stat"><b id="mistakeStat">0</b><span>На повторение</span></div>
</div>
<div class="panel">
<b>Общий прогресс</b>
<div class="progress"><div id="progressBar"></div></div>
<p class="sub" id="progressText">Пока не отмечено ни одного слова.</p>
</div>

<div class="panel">
<h3>Как лучше учить</h3>
<ol class="sub">
<li>Сначала просмотри карточки: иероглифы → пиньинь → перевод.</li>
<li>Затем проверь себя в заданиях с выбором ответа.</li>
<li>После этого попробуй написать китайский самостоятельно.</li>
<li>Отдельно потренируй пиньинь.</li>
<li>Возвращайся к разделу «Мои ошибки» и повторяй сложные пункты.</li>
</ol>
</div>

<div class="panel">
<h3>Начать тренировку</h3>
<p class="sub">Каждый раунд содержит 15 случайных пунктов. Нажми на нужную кнопку, чтобы начать.</p>
<div class="actions">
<button class="btn primary" onclick="showTab('cards',document.querySelectorAll('nav button')[1])">Учить карточки</button>
<button class="btn" onclick="startMC()">Тест на перевод</button>
<button class="btn" onclick="startRU()">Писать иероглифы</button>
<button class="btn" onclick="startPY()">Вспомнить пиньинь</button>
</div>
</div>
</section>

<section id="cards" class="section">
<h2>Карточки для запоминания</h2>
<p class="sub">Сначала попробуй вспомнить значение самостоятельно. Нажми на карточку, чтобы увидеть ответ.</p>
<div class="toolbar">
<select id="cardMode" onchange="resetCards()">
<option value="all">Все пункты</option>
<option value="unknown">Только невыученные</option>
<option value="mistakes">Только ошибки</option>
</select>
<button class="btn" onclick="resetCards()">Перемешать</button>
</div>
<div class="counter" id="cardCounter"></div>
<div class="flashcard" id="flashcard" onclick="flipCard()">
<div class="hanzi" id="cardHanzi"></div>
<div class="tap">Нажми, чтобы увидеть ответ</div>
<div id="cardBack" style="display:none">
<div class="pinyin" id="cardPinyin"></div>
<div class="translation" id="cardTranslation"></div>
</div>
</div>
<div class="card-controls">
<button class="btn" onclick="prevCard()">← Назад</button>
<button class="btn primary" onclick="flipCard()">Показать ответ</button>
<button class="btn" onclick="nextCard()">Дальше →</button>
</div>
<div class="card-controls" style="margin-top:15px">
<button class="btn primary" onclick="markKnown(true)">✓ Знаю</button>
<button class="btn" onclick="markKnown(false)">↻ Нужно повторить</button>
</div>
</section>

<section id="list" class="section">
<h2>Полный словарь</h2>
<p class="sub">Все выражения, включая длинные предложения. Можно искать по иероглифам, пиньиню или русскому переводу.</p>
<div class="toolbar">
<input class="search" id="searchInput" placeholder="Поиск..." oninput="renderList()">
<select id="groupFilter" onchange="renderList()">
<option value="all">Все разделы</option>
<option value="1">Часть 1 — слова со скриншотов</option>
<option value="2">Часть 2 — бизнес-китайский</option>
</select>
</div>
<div id="wordList" class="list"></div>
</section>

<section id="mc" class="section">
<h2>Задание 1. Выбери правильный перевод</h2>
<p class="sub">Прочитай китайское слово или предложение и выбери правильный русский перевод. В каждом раунде — 15 случайных пунктов.</p>
<div class="toolbar">
<button class="btn primary" onclick="startMC()">Новый раунд</button>
<span class="tag" id="mcCounter"></span>
</div>
<div id="mcArea"></div>
</section>

<section id="ruzh" class="section">
<h2>Задание 2. Русский → китайский</h2>
<p class="sub">Напиши иероглифами слово или фразу целиком. Для длинных предложений старайся воспроизвести всю конструкцию, а не только ключевые слова.</p>
<div class="toolbar">
<button class="btn primary" onclick="startRU()">Новый раунд</button>
<span class="tag" id="ruCounter"></span>
</div>
<div id="ruArea"></div>
</section>

<section id="py" class="section">
<h2>Задание 3. Вспомни пиньинь</h2>
<p class="sub">Посмотри на иероглифы и напиши пиньинь с тонами. Пробелы и регистр не имеют значения.</p>
<div class="toolbar">
<button class="btn primary" onclick="startPY()">Новый раунд</button>
<span class="tag" id="pyCounter"></span>
</div>
<div id="pyArea"></div>
</section>

<section id="mistakes" class="section">
<h2>Мои ошибки и сложные слова</h2>
<p class="sub">Сюда попадают пункты, которые ты отметила как сложные или в которых ошиблась. Повторяй их отдельно.</p>
<div class="toolbar">
<button class="btn primary" onclick="startMistakes()">Тренировать ошибки</button>
<button class="btn" onclick="clearMistakes()">Очистить список ошибок</button>
</div>
<div id="mistakeList" class="list"></div>
</section>

</main>

<footer>
Created by @moonlyc ✦<br>
Instagram: @moonlyc<br>
Telegram: @moonlyc
</footer>

<script>
/*
Формат каждой строки:
китайский | пиньинь | русский перевод
*/
const raw = `
烦人|fán rén|надоедливый, раздражающий человек; зануда
钓系女生|diào xì nǚ shēng|девушка-«приманка» (сленг)
跟踪|gēn zōng|следить, преследовать, отслеживать
毁掉|huǐ diào|разрушить, уничтожить, испортить
粉丝|fěn sī|фанат, подписчик
凭借|píng jiè|опираться на; благодаря чему-то; используя
创作者|chuàng zuò zhě|создатель контента, автор, творец
成立|chéng lì|основать, учредить, создать
直播|zhí bō|прямой эфир, стрим; вести прямую трансляцию
迅速|xùn sù|быстро, стремительно
人气|rén qì|популярность, народная любовь
财富|cái fù|богатство, состояние
改变了这一切|gǎi biàn le zhè yī qiè|изменило всё это
宣传|xuān chuán|пропагандировать, рекламировать
高端|gāo duān|высококлассный, премиальный
声称|shēng chēng|заявлять, утверждать
产自|chǎn zì|произведено в; происходит из
虚假|xū jiǎ|фальшивый, ложный
误解|wù jiě|неправильно понимать; недоразумение
违法|wéi fǎ|незаконный; нарушать закон
没收违法所得|mòshōu wéifǎ suǒdé|конфискация незаконных доходов
处以罚款|chǔyǐ fákuǎn|наложить штраф
共计|gòngjì|всего, в сумме, составлять в общей сложности
赔偿|péicháng|компенсировать, возмещать ущерб
事件发生后|shìjiàn fāshēng hòu|после произошедшего инцидента
暂停经营|zàntíng jīngyíng|приостановить деятельность
恢复|huīfù|восстанавливать, возобновлять
注销|zhùxiāo|аннулировать, удалять, закрывать
旧账号|jiù zhànghào|старый аккаунт
注册|zhùcè|регистрировать
数千万|shù qiān wàn|десятки миллионов
起步|qǐ bù|начинать, стартовать, с нуля
损失|sǔn shī|потеря, убыток, ущерб
公众|gōng zhòng|публика, общественность
公众的信任|gōng zhòng de xìn rèn|доверие общественности
销售行为|xiāo shòu xíng wéi|торговая, сбытовая деятельность
原谅|yuán liàng|прощать, извинять
近年来|jìn nián lái|в последние годы
协议|xié yì|соглашение, договор
发生变化|fā shēng biàn huà|претерпевать изменения, меняться
伤害感情|shāng hài gǎn qíng|ранить чувства, причинять душевную боль
富裕|fù yù|богатый, состоятельный, зажиточный
如今|rú jīn|сегодня, в наши дни, теперь
视为|shì wéi|рассматривать как, считать чем-то
协议视为保护个人权益的一种方式|xié yì shì wéi bǎo hù gè rén quán yì de yī zhǒng fāng shì|соглашение рассматривается как способ защиты личных прав и интересов
权益|quán yì|права и интересы
房产|fáng chǎn|недвижимость, жильё
财产|cái chǎn|имущество, собственность, активы
分配|fēn pèi|распределять, распределение
具体|jù tǐ|конкретный, определённый
涉及|shè jí|затрагивать, касаться, включать
夫妻忠诚|fū qī zhōng chéng|супружеская верность
家务分工|jiā wù fēn gōng|распределение домашних обязанностей
保姆照顾|bǎo mǔ zhào gù|уход няни, присмотр няни
午夜|wǔ yè|полночь
并非所有条款|bìng fēi suǒ yǒu tiáo kuǎn|не все условия, пункты
法律效力|fǎ lǜ xiào lì|юридическая сила
约定|yuē dìng|договорённость, условие
违反|wéi fǎn|нарушать, противоречить
婚姻自由原则|hūn yīn zì yóu yuán zé|принцип свободы брака
私有企业|sīyǒu qǐyè|частное предприятие
客户|kèhù|клиент
回电话|huí diànhuà|перезвонить
发传真 / (电子)邮件 / 信息 (发去)|fā chuánzhēn / (diànzǐ) yóujiàn / xìnxī (fāqù)|отправить факс, электронное письмо или сообщение
收传真 / 邮件 / 信息|shōu chuánzhēn / yóujiàn / xìnxī|получить факс, письмо или сообщение
回传真 / 邮件 / 信息|huí chuánzhēn / yóujiàn / xìnxī|ответить на факс, письмо или сообщение
购买意向|gòumǎi yìxiàng|намерение купить
我们公司想买电脑 → 本公司有购买电脑的意向|wǒmen gōngsī xiǎng mǎi diànnǎo → běn gōngsī yǒu gòumǎi diànnǎo de yìxiàng|наша компания хочет купить компьютеры → у компании есть намерение купить компьютеры
分开|fēnkāi|отдельно, раздельно
请确定贵公司的购买意向|qǐng quèdìng guì gōngsī de gòumǎi yìxiàng|пожалуйста, определите намерение вашей компании о покупке
确定|quèdìng|определить, установить; определённый
出现|chūxiàn|появляться, возникать
我们需要调查客户的购买意向。|wǒmen xūyào diàochá kèhù de gòumǎi yìxiàng|нам нужно выяснить намерения клиента о покупке
调查|diàochá|расследовать, изучать
询问|xúnwèn|спрашивать, осведомляться
联系客户的方式有关的词语|liánxì kèhù de fāngshì yǒuguān de cíyǔ|слова, связанные со способами связи с клиентами
份工作|fèn gōngzuò|работа; счётное слово 份
传真|chuánzhēn|факс
礼物|lǐwù|подарок
合同|hétong|договор, контракт
谈判|tánpàn|вести переговоры
是这样的|shì zhèyàng de|дело вот в чём; так и есть
据说|jùshuō|говорят, якобы
畅销|chàngxiāo|хорошо продаваться
畅销商品|chàngxiāo shāngpǐn|ходовой товар
你有什么事吗？|nǐ yǒu shénme shì ma|у тебя что-то случилось?; что-то нужно?
怎么回事！|zěnme huí shì|что случилось?; в чём проблема?; да что такое?
很奇怪|hěn qíguài|очень странно
公司员工|gōngsī yuángōng|работник компании
这已经是你第三次迟到了|zhè yǐjīng shì nǐ dì sān cì chídào le|это уже твой третий раз, когда ты опоздал
发去了一份确定购买意向的传真，可一直没得到答复|fāqù le yí fèn quèdìng gòumǎi yìxiàng de chuánzhēn, kě yìzhí méi dédào dáfù|отправил факс с подтверждением намерения купить, но так и не получил ответа
答复|dáfù|ответ; отвечать
现在马上再发一次|xiànzài mǎshàng zài fā yí cì|сейчас же отправь ещё раз
正式|zhèngshì|официальный
怎么没来上班|zěnme méi lái shàngbān|почему не пришёл на работу?
根本不关心|gēnběn bù guānxīn|совсем не заботиться; совершенно равнодушен
主动|zhǔdòng|активный, инициативный
被动|bèidòng|пассивный
异样|yìyàng|разница, отличие; необычный
请假|qǐngjià|взять выходной, отпроситься
(向...) 请假|(xiàng...) qǐngjià|отпроситься у кого-то
批准|pīzhǔn|утвердить, одобрить
病假|bìngjià|больничный
事假|shìjià|отпуск по личным обстоятельствам, отгул
由于...的理由和体验都是不一样的|yóuyú... de lǐyóu hé tǐyàn dōu shì bù yíyàng de|поскольку причины и опыт у всех разные
并不是件容易的事情|bìng bú shì jiàn róngyì de shìqing|не такое уж простое дело
解释|jiěshì|объяснять
准确|zhǔnquè|точный
由于中国和我们国家在经济上有很多合作|yóuyú Zhōngguó hé wǒmen guójiā zài jīngjì shàng yǒu hěn duō hézuò|поскольку у Китая и нашей страны много сотрудничества в экономике
场合|chǎnghé|случай, обстановка
在正式的场合|zài zhèngshì de chǎnghé|на официальном мероприятии
采访|cǎifǎng|интервьюировать, брать интервью
邮箱|yóuxiāng|почтовый ящик, адрес электронной почты
原因就是|yuányīn jiù shì|причина в том, что...
功劳|gōngláo|заслуга, вклад
都不是我一个人的功劳|dōu bú shì wǒ yí ge rén de gōngláo|это не только моя заслуга
替换(掉)|tìhuàn (diào)|заменить
领域|lǐngyù|область, сфера
所以对我来说，学习中文不仅可以帮助我开阔眼界，而且...|suǒyǐ duì wǒ lái shuō, xuéxí Zhōngwén bùjǐn kěyǐ bāngzhù wǒ kāikuò yǎnjiè, érqiě...|поэтому для меня изучение китайского не только помогает расширить кругозор, но и...
开阔眼界|kāikuò yǎnjiè|расширить кругозор
开阔视野|kāikuò shìyě|расширить поле зрения
思维|sīwéi|мышление
陷入|xiànrù|погрузиться, попасть
陷入沉思|xiànrù chénsī|погрузиться в раздумья
陷入思维|xiànrù sīwéi|погрузиться в мысли
获取|huòqǔ|получать, приобретать
获取信息|huòqǔ xìnxī|получать информацию
获取知识|huòqǔ zhīshi|получать знания
获取经验|huòqǔ jīngyàn|получать опыт
获取机会|huòqǔ jīhuì|получать возможность
获取帮助|huòqǔ bāngzhù|получать помощь
获取利益|huòqǔ lìyì|получать выгоду
获取资源|huòqǔ zīyuán|получать ресурсы
获取 = 拿到|huòqǔ = nádào|получить = взять
传递信息|chuándì xìnxī|передавать информацию
传递温暖|chuándì wēnnuǎn|дарить тепло
志愿者向大家传递温暖/快乐/力量/文化|zhìyuànzhě xiàng dàjiā chuándì wēnnuǎn / kuàilè / lìliàng / wénhuà|волонтёры передают всем тепло, радость, силу или культуру
赞同|zàntóng|одобрять, соглашаться
而且我相信随着中国在全球经济中的地位越来越高，掌握中文将给我未来的职业发展带来新的机会|érqiě wǒ xiāngxìn suízhe Zhōngguó zài quánqiú jīngjì zhōng de dìwèi yuèláiyuè gāo, zhǎngwò Zhōngwén jiāng gěi wǒ wèilái de zhíyè fāzhǎn dàilái xīn de jīhuì|и я верю, что с ростом статуса Китая в мировой экономике владение китайским принесёт новые возможности для моего будущего карьерного развития
在世界范围内的重要性|zài shìjiè fànwéi nèi de zhòngyàoxìng|важность в мировом масштабе
在（职业）岗位上，做过……月|zài (zhíyè) gǎngwèi shàng, zuò guò... yuè|на должности..., проработал... месяцев
世界大战|shìjiè dàzhàn|мировая война
你的这段工作经历跟别人讲过吗？|nǐ de zhè duàn gōngzuò jīnglì gēn biérén jiǎng guò ma|ты рассказывал кому-нибудь об этом опыте работы?
只有两年的工作经验|zhǐyǒu liǎng nián de gōngzuò jīngyàn|всего два года опыта работы
服装行业|fúzhuāng hángyè|швейная отрасль
过往 = 以前|guòwǎng = yǐqián|прошлое, раньше
平面设计|píngmiàn shèjì|графический дизайн
跳槽|tiàocáo|менять работу
省略 = 去掉|shěnglüè = qùdiào|опустить = убрать
跨国公司|kuàguó gōngsī|транснациональная компания
大型跨国公司|dàxíng kuàguó gōngsī|крупная транснациональная компания
跨国公司的总部|kuàguó gōngsī de zǒngbù|штаб-квартира транснациональной компании
累积问题|lěijī wèntí|накопившиеся проблемы
签合同|qiān hétong|подписать контракт
有任何问题吗？|yǒu rènhé wèntí ma|есть ли какие-нибудь вопросы?
名片|míngpiàn|визитная карточка
提供样品|tígōng yàngpǐn|предоставить образцы
折扣|zhékòu|скидка
我们有折扣吗？|wǒmen yǒu zhékòu ma|у нас есть скидка?
确认收货|quèrèn shōuhuò|подтвердить получение товара
先验货再确认收货|xiān yànhuò zài quèrèn shōuhuò|сначала проверить товар, затем подтвердить получение
电商平台|diànshāng píngtái|платформа электронной коммерции, маркетплейс
发货|fāhuò|отправить товар
签收|qiānshōu|расписаться в получении
退款|tuìkuǎn|возврат денег
安排会议|ānpái huìyì|организовать встречу
进展是否顺利？|jìnzhǎn shìfǒu shùnlì|всё ли идёт хорошо?
这是最近的进展|zhè shì zuìjìn de jìnzhǎn|это последние новости, последние достижения
签字|qiānzì|подпись; подписать
请签字|qǐng qiānzì|пожалуйста, подпишите
供应商|gōngyìngshāng|поставщик
可靠的供应商|kěkào de gōngyìngshāng|надёжный поставщик
和供应商沟通|hé gōngyìngshāng gōutōng|общаться с поставщиком
供应商报价|gōngyìngshāng bàojià|цена от поставщика
卖家|màijiā|продавец, часто онлайн
订单|dìngdān|заказ
这个订单什么时候完成？|zhège dìngdān shénme shíhou wánchéng|когда будет выполнен этот заказ?
请给我报价|qǐng gěi wǒ bàojià|пришлите мне цену, предложение по цене
交货|jiāohuò|поставить товар
交货时间|jiāohuò shíjiān|срок поставки
预算|yùsuàn|бюджет
利润|lìrùn|прибыль
获得利润|huòdé lìrùn|получать прибыль
降低利润|jiàngdī lìrùn|снижать прибыль
净利润|jìnglìrùn|чистая прибыль
利润空间|lìrùn kōngjiān|маржа прибыли
提供发票|tígōng fāpiào|предоставить счёт-фактуру
我们需要...|wǒmen xūyào...|нам нужно...
合同需要修改|hétong xūyào xiūgǎi|договор нужно исправить, изменить
修改错误|xiūgǎi cuòwù|исправить ошибки
修改方案|xiūgǎi fāng'àn|изменить план
请修改这一句|qǐng xiūgǎi zhè yí jù|исправьте это предложение
请尽快回复|qǐng jǐnkuài huífù|пожалуйста, ответьте как можно скорее
这是紧急情况|zhè shì jǐnjí qíngkuàng|это срочная, чрезвычайная ситуация
我们需要更多时间|wǒmen xūyào gèng duō shíjiān|нам нужно больше времени
请安排付款|qǐng ānpái fùkuǎn|пожалуйста, организуйте оплату
我们可以加快吗？|wǒmen kěyǐ jiākuài ma|можем ли мы ускориться?
请提供技术支持|qǐng tígōng jìshù zhīchí|пожалуйста, предоставьте техническую поддержку
做生意|zuò shēngyi|делать бизнес
谈生意|tán shēngyi|вести деловые переговоры
管理|guǎnlǐ|управлять, управление
决策|juécè|принятие решений
做出决策|zuòchū juécè|принимать решение
老板负责做出决策|lǎobǎn fùzé zuòchū juécè|босс отвечает за принятие решений
我们需要时间来决策|wǒmen xūyào shíjiān lái juécè|нам нужно время для принятия решения
协调|xiétiáo|согласовывать, координировать
协调时间|xiétiáo shíjiān|согласовать время
协调开会的时间|xiétiáo kāihuì de shíjiān|согласовать время собрания
协调矛盾|xiétiáo máodùn|урегулировать противоречия
协调工作|xiétiáo gōngzuò|координировать работу
协调 = 商量|xiétiáo = shāngliang|согласовывать = обсуждать, договариваться
允许|yǔnxǔ|разрешать, позволять
授权|shòuquán|делегировать, давать полномочия
他负责协调供应商和客户|tā fùzé xiétiáo gōngyìngshāng hé kèhù|он отвечает за координацию поставщиков и клиентов
老板授权他处理这件事|lǎobǎn shòuquán tā chǔlǐ zhè jiàn shì|босс уполномочил его заниматься этим делом
授权书|shòuquánshū|доверенность
官方授权|guānfāng shòuquán|лицензия, официальное разрешение
这个产品有品牌授权|zhège chǎnpǐn yǒu pǐnpái shòuquán|на этом товаре есть лицензия бренда
绩效|jìxiào|результативность, рабочие показатели, эффективность
提高绩效|tígāo jìxiào|повысить эффективность
绩效奖金|jìxiào jiǎngjīn|премия по результатам работы
绩效考核|jìxiào kǎohé|оценка эффективности работы
现在先我管|xiànzài xiān wǒ guǎn|пока я этим управляю; сейчас я разберусь
跟上|gēnshàng|идти в ногу с, поспевать
跟不上|gēnbushàng|не успевать, отставать
跟上进度|gēnshàng jìndù|поспевать по графику
跟上时代|gēnshàng shídài|идти в ногу со временем
跟上变化|gēnshàng biànhuà|успевать за изменениями
跟上节奏|gēnshàng jiézòu|держать темп
`.trim();

const words=raw.split("\n").map((line,i)=>{
 const parts=line.split("|");
 return {id:i,zh:parts[0],py:parts[1],ru:parts[2],group:i<60?1:2};
});

let known=new Set();
let mistakes=new Set();
let cardDeck=[],cardIndex=0,cardFlipped=false;
let mcDeck=[],mcIndex=0,ruDeck=[],ruIndex=0,pyDeck=[],pyIndex=0;
let mcScore=0,ruScore=0,pyScore=0;
let currentMC=null;

function shuffle(a){
 let b=[...a];
 for(let i=b.length-1;i>0;i--){
  let j=Math.floor(Math.random()*(i+1));
  [b[i],b[j]]=[b[j],b[i]];
 }
 return b;
}
function sample(a,n=15){return shuffle(a).slice(0,Math.min(n,a.length))}
function norm(s){
 return String(s).toLowerCase().replace(/\s+/g,"").replace(/[，。！？、,.!?;；:：'"]/g,"").trim();
}
function showTab(id,btn){
 document.querySelectorAll(".section").forEach(x=>x.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));
 if(btn)btn.classList.add("active");
 if(id==="list")renderList();
 if(id==="mistakes")renderMistakes();
 updateStats();
}
function updateStats(){
 document.getElementById("totalStat").textContent=words.length;
 document.getElementById("knownStat").textContent=known.size;
 document.getElementById("mistakeStat").textContent=mistakes.size;
 let pct=Math.round(known.size/words.length*100);
 document.getElementById("progressBar").style.width=pct+"%";
 document.getElementById("progressText").textContent=`Выучено и отмечено: ${known.size} из ${words.length} (${pct}%).`;
}
function resetCards(){
 let mode=document.getElementById("cardMode").value;
 let arr=words;
 if(mode==="unknown")arr=words.filter(w=>!known.has(w.id));
 if(mode==="mistakes")arr=words.filter(w=>mistakes.has(w.id));
 cardDeck=shuffle(arr);
 cardIndex=0;cardFlipped=false;renderCard();
}
function renderCard(){
 let w=cardDeck[cardIndex];
 if(!w){
  document.getElementById("cardHanzi").textContent="Нет карточек";
  document.getElementById("cardPinyin").textContent="";
  document.getElementById("cardTranslation").textContent="";
  document.getElementById("cardBack").style.display="none";
  document.getElementById("cardCounter").textContent="В этом режиме пока нет пунктов.";
  return;
 }
 document.getElementById("cardHanzi").textContent=w.zh;
 document.getElementById("cardPinyin").textContent=w.py;
 document.getElementById("cardTranslation").textContent=w.ru;
 document.getElementById("cardBack").style.display=cardFlipped?"block":"none";
 document.querySelector("#flashcard .tap").style.display=cardFlipped?"none":"block";
 document.getElementById("cardCounter").textContent=`Карточка ${cardIndex+1} из ${cardDeck.length}`;
}
function flipCard(){if(!cardDeck.length)return;cardFlipped=!cardFlipped;renderCard()}
function nextCard(){if(cardIndex<cardDeck.length-1)cardIndex++;else cardIndex=0;cardFlipped=false;renderCard()}
function prevCard(){if(cardIndex>0)cardIndex--;cardFlipped=false;renderCard()}
function markKnown(isKnown){
 let w=cardDeck[cardIndex];if(!w)return;
 if(isKnown){known.add(w.id);mistakes.delete(w.id)}
 else{mistakes.add(w.id);known.delete(w.id)}
 updateStats();nextCard();
}

function renderList(){
 let q=norm(document.getElementById("searchInput").value);
 let g=document.getElementById("groupFilter").value;
 let arr=words.filter(w=>(g==="all"||String(w.group)===g)&&(!q||norm(w.zh+w.py+w.ru).includes(q)));
 document.getElementById("wordList").innerHTML=arr.map(w=>`
 <div class="word-row">
  <div><div class="zh">${esc(w.zh)}</div><div class="py">${esc(w.py)}</div><div class="ru">${esc(w.ru)}</div></div>
  <button onclick="toggleKnown(${w.id})">${known.has(w.id)?"✓ Выучено":"Отметить"}</button>
 </div>`).join("")||"<p>Ничего не найдено.</p>";
}
function toggleKnown(id){
 if(known.has(id)){known.delete(id);mistakes.add(id)}
 else{known.add(id);mistakes.delete(id)}
 renderList();updateStats();
}
function esc(s){
 return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

function startMC(){
 mcDeck=sample(words,15);mcIndex=0;mcScore=0;renderMC();
 showTab("mc",document.querySelectorAll("nav button")[3]);
}
function renderMC(){
 let area=document.getElementById("mcArea");
 if(mcIndex>=mcDeck.length){
  area.innerHTML=`<div class="panel"><h3>Раунд завершён!</h3><div class="question">${mcScore} / ${mcDeck.length}</div><p>Правильных ответов.</p><button class="btn primary" onclick="startMC()">Ещё один раунд</button></div>`;
  document.getElementById("mcCounter").textContent="Готово";
  return;
 }
 let w=mcDeck[mcIndex];
 let distractors=sample(words.filter(x=>x.id!==w.id),3);
 let options=shuffle([w,...distractors]);
 area.innerHTML=`
 <div class="exercise">
  <span class="tag">Вопрос ${mcIndex+1} / ${mcDeck.length}</span>
  <div class="question">${esc(w.zh)}</div>
  <p class="sub">Выбери правильный перевод:</p>
  <div class="options">${options.map(x=>`<button class="option" onclick="answerMC(${x.id},${w.id},this)">${esc(x.ru)}</button>`).join("")}</div>
  <div class="feedback" id="mcFeedback"></div>
  <div class="actions"><button class="btn" onclick="revealMC()">Показать ответ</button><button class="btn primary" onclick="nextMC()">Следующее →</button></div>
 </div>`;
 document.getElementById("mcCounter").textContent=`Правильно: ${mcScore}`;
 currentMC={w,answered:false};
}
function answerMC(chosen,correct,btn){
 if(currentMC.answered)return;
 currentMC.answered=true;
 if(chosen===correct){
  mcScore++;mistakes.delete(correct);known.add(correct);
  btn.classList.add("correct");
  document.getElementById("mcFeedback").textContent="Правильно! Отлично 🌿";
  document.getElementById("mcFeedback").className="feedback good";
 }else{
  mistakes.add(correct);known.delete(correct);
  btn.classList.add("wrong");
  document.getElementById("mcFeedback").textContent="Не совсем. Правильный ответ: "+words[correct].ru;
  document.getElementById("mcFeedback").className="feedback bad";
 }
 updateStats();
}
function revealMC(){
 if(!currentMC)return;
 document.getElementById("mcFeedback").textContent=currentMC.w.py+" — "+currentMC.w.ru;
 document.getElementById("mcFeedback").className="feedback";
}
function nextMC(){mcIndex++;renderMC()}

function startRU(){
 ruDeck=sample(words,15);ruIndex=0;ruScore=0;renderRU();
 showTab("ruzh",document.querySelectorAll("nav button")[4]);
}
function renderRU(){
 let area=document.getElementById("ruArea");
 if(ruIndex>=ruDeck.length){
  area.innerHTML=`<div class="panel"><h3>Раунд завершён!</h3><div class="question">${ruScore} / ${ruDeck.length}</div><p>Правильных ответов.</p><button class="btn primary" onclick="startRU()">Ещё один раунд</button></div>`;
  document.getElementById("ruCounter").textContent="Готово";return;
 }
 let w=ruDeck[ruIndex];
 area.innerHTML=`
 <div class="exercise">
 <span class="tag">Вопрос ${ruIndex+1} / ${ruDeck.length}</span>
 <div class="question small">${esc(w.ru)}</div>
 <p class="sub">Напиши китайский вариант целиком:</p>
 <input class="big-input" id="ruAnswer" placeholder="输入中文..." autocomplete="off">
 <div class="feedback" id="ruFeedback"></div>
 <div class="actions">
 <button class="btn primary" onclick="checkRU()">Проверить</button>
 <button class="btn" onclick="showRU()">Показать ответ</button>
 <button class="btn" onclick="nextRU()">Следующее →</button>
 </div></div>`;
 document.getElementById("ruCounter").textContent=`Правильно: ${ruScore}`;
}
function checkRU(){
 let w=ruDeck[ruIndex],val=document.getElementById("ruAnswer").value;
 let f=document.getElementById("ruFeedback");
 if(norm(val)===norm(w.zh)){
  f.textContent="Правильно! 🌿";f.className="feedback good";
  if(!f.dataset.done){ruScore++;f.dataset.done="1"}
  known.add(w.id);mistakes.delete(w.id);
 }else{
  f.textContent="Пока не совпадает. Попробуй ещё раз или открой ответ.";
  f.className="feedback bad";mistakes.add(w.id);known.delete(w.id);
 }
 updateStats();
}
function showRU(){
 let w=ruDeck[ruIndex];
 document.getElementById("ruFeedback").textContent="Ответ: "+w.zh+" · "+w.py;
 document.getElementById("ruFeedback").className="feedback";
}
function nextRU(){ruIndex++;renderRU()}

function startPY(){
 pyDeck=sample(words,15);pyIndex=0;pyScore=0;renderPY();
 showTab("py",document.querySelectorAll("nav button")[5]);
}
function renderPY(){
 let area=document.getElementById("pyArea");
 if(pyIndex>=pyDeck.length){
  area.innerHTML=`<div class="panel"><h3>Раунд завершён!</h3><div class="question">${pyScore} / ${pyDeck.length}</div><p>Правильных ответов.</p><button class="btn primary" onclick="startPY()">Ещё один раунд</button></div>`;
  document.getElementById("pyCounter").textContent="Готово";return;
 }
 let w=pyDeck[pyIndex];
 area.innerHTML=`
 <div class="exercise">
 <span class="tag">Вопрос ${pyIndex+1} / ${pyDeck.length}</span>
 <div class="question">${esc(w.zh)}</div>
 <p class="sub">Напиши пиньинь с тонами:</p>
 <input class="big-input" id="pyAnswer" placeholder="pinyin..." autocomplete="off">
 <div class="feedback" id="pyFeedback"></div>
 <div class="actions">
 <button class="btn primary" onclick="checkPY()">Проверить</button>
 <button class="btn" onclick="showPY()">Показать ответ</button>
 <button class="btn" onclick="nextPY()">Следующее →</button>
 </div></div>`;
 document.getElementById("pyCounter").textContent=`Правильно: ${pyScore}`;
}
function checkPY(){
 let w=pyDeck[pyIndex],val=document.getElementById("pyAnswer").value;
 let f=document.getElementById("pyFeedback");
 if(norm(val)===norm(w.py)){
  f.textContent="Правильно! 🌿";f.className="feedback good";
  if(!f.dataset.done){pyScore++;f.dataset.done="1"}
  known.add(w.id);mistakes.delete(w.id);
 }else{
  f.textContent="Не совпадает. Проверь тоны и слоги.";
  f.className="feedback bad";mistakes.add(w.id);known.delete(w.id);
 }
 updateStats();
}
function showPY(){
 let w=pyDeck[pyIndex];
 document.getElementById("pyFeedback").textContent="Пиньинь: "+w.py+" · "+w.ru;
 document.getElementById("pyFeedback").className="feedback";
}
function nextPY(){pyIndex++;renderPY()}

function renderMistakes(){
 let arr=words.filter(w=>mistakes.has(w.id));
 document.getElementById("mistakeList").innerHTML=arr.map(w=>`
 <div class="word-row"><div><div class="zh">${esc(w.zh)}</div><div class="py">${esc(w.py)}</div><div class="ru">${esc(w.ru)}</div></div><button onclick="removeMistake(${w.id})">Убрать</button></div>`).join("")||"<p class='sub'>Пока нет слов для повторения. Они появятся здесь после ошибок или если ты отметишь карточку как сложную.</p>";
}
function removeMistake(id){mistakes.delete(id);renderMistakes();updateStats()}
function clearMistakes(){mistakes.clear();renderMistakes();updateStats()}
function startMistakes(){
 let arr=words.filter(w=>mistakes.has(w.id));
 if(!arr.length){alert("Список ошибок пока пуст.");return}
 cardDeck=shuffle(arr);cardIndex=0;cardFlipped=false;
 document.getElementById("cardMode").value="mistakes";
 renderCard();showTab("cards",document.querySelectorAll("nav button")[1]);
}

document.getElementById("totalStat").textContent=words.length;
resetCards();
updateStats();
renderList();
</script>
</body>
</html>
