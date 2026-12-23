

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For Ahmed ❤️</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  background:
    radial-gradient(ellipse at top, #641a2c, transparent 55%),
    linear-gradient(160deg,#160309,#3b0918,#100207);
  color: #ffe5dc;
  font-family: Tahoma, sans-serif;
  text-align: center;
  overflow-x: hidden;
}

#sky {
  position: fixed;
  inset: 0;
  pointer-events: none;
  background-image:
    radial-gradient(2px 2px at 10% 20%,white 50%,transparent),
    radial-gradient(2px 2px at 80% 15%,#ffb5a5 50%,transparent),
    radial-gradient(2px 2px at 30% 70%,white 50%,transparent);
  background-size: 160px 160px;
  animation: sparkle 3s infinite alternate;
}

@keyframes sparkle {
  from {opacity:.4}
  to {opacity:1}
}

.container {
  position: relative;
  z-index: 2;
  max-width: 600px;
  margin: auto;
  padding: 25px 15px;
}

.moon {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: #ffdfc0;
  margin: 25px auto;
  box-shadow: 0 0 35px #ff947c, 0 0 90px #a52a43;
}

h1 {
  color: #ffb9a8;
  font-family: Georgia,serif;
  font-size: 38px;
  direction: ltr;
  text-shadow: 0 0 15px #e64c5e;
}

p { line-height: 2; }

input {
  padding: 15px;
  width: 90%;
  max-width: 350px;
  border-radius: 30px;
  border: 1px solid #df8b82;
  background: #290912;
  color: white;
  text-align: center;
  font-size: 17px;
}

button {
  padding: 13px 30px;
  margin: 15px;
  border-radius: 30px;
  border: 1px solid #ff9b8c;
  background: #78132c;
  color: white;
  font-size: 17px;
  cursor: pointer;
}

#starsArea {
  display: none;
  min-height: 380px;
  margin-top: 25px;
}

.star {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 65px;
  height: 75px;
  margin: 8px;
  color: #ffb69e;
  font-size: 36px;
  background: transparent;
  border: none;
  padding: 0;
  cursor: pointer;
  text-shadow: 0 0 12px #ff554f;
  animation: glow 2s infinite alternate;
}

.star.opened {
  color: #d9a36e;
  text-shadow: 0 0 15px #ffcc8c;
}

@keyframes glow {
  from {opacity:.55; transform:scale(.9)}
  to {opacity:1; transform:scale(1.12)}
}

#modal {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 5;
  background: #100309e8;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.messageBox {
  width: 100%;
  max-width: 420px;
  padding: 30px 20px;
  border: 1px solid #b64a5c;
  border-radius: 25px;
  background: linear-gradient(145deg,#511323,#210711);
  box-shadow: 0 0 35px #9e2a43;
}

#messageText {
  font-size: 20px;
  line-height: 2.1;
  color: #ffe4d9;
}

#ending {
  display: none;
  padding: 30px 10px;
}

.heart {
  font-size: 100px;
  color: #ff344e;
  text-shadow: 0 0 30px red;
  animation: beat 1s infinite;
}

@keyframes beat {
  50% { transform:scale(1.2); }
}

.roses {
  font-size: 30px;
  margin-top: 30px;
}
</style>
</head>

<body>

<div id="sky"></div>

<div class="container">

  <div class="moon"></div>

  <div id="login">
    <h1>For Ahmed ♡</h1>
    <p>هناك أشياء جميلة تنتظرك ..</p>

    <input id="password" type="password"
    placeholder="أدخل كلمة السر ...">

    <br>
    <button onclick="login()">♥ دخول</button>
    <p id="error"></p>
  </div>

  <div id="starsArea">
    <h1>For My Favorite Person</h1>
    <p>كل نجمة وراها رسالة ليك.. اختار نجمة ❤️</p>

    <div id="stars"></div>

    <p id="counter">فتحت 0 من 11 نجمة</p>
  </div>

  <div id="ending">
    <div class="heart">♥</div>
    <h2>أنا وأنت.. لسه لينا حكايات كتير مستنيانا</h2>
    <p>بحبك يا أحمد ❤️</p>
  </div>

  <div class="roses">🌹 ✨ 🌹</div>

</div>

<div id="modal">
  <div class="messageBox">
    <div style="font-size:35px;color:#ff9b8c">✦ ♥ ✦</div>
    <p id="messageText"></p>
    <button onclick="closeMessage()">رجوع للنجوم ♥</button>
  </div>
</div>

<script>

const secretPassword = "2027";

const loveMessages = [
"عارفة إني مش بقولك كده على طول، ويمكن باجي عليك كتير، بس أنا شايفة قد إيه بتتعب وبتحاول رغم كل الضغوطات، وفخورة بيك جدًا ♥️",

"عايزاك تبقى عارف إنك مش مضطر تشيل كل حاجة لوحدك، أنا معاك وجنبك عشان تسند عليا وأتسند عليك، وأنا معاك في الحلوة والمرة ♥️",

"واثقة فيك أوي وعارفة إنك قدها وقدود يا روح قلبي، ولسه شايفة فيك المعافرة اللي بتعافرها عشاني من أول يوم عرفتني فيه، وعمري ما هنسى أبدًا كل حاجة بتعملها عشاني ♥️",

"نفسي ترتاح وتاخد نفسك، مش كل حاجة لازم النهارده، واحدة واحدة، وصدقني ربنا مفيش أكرم منه، وبكرة هتقول روضة كانت بتقولي ♥️",

"نفسي أقدر أخفف عنك وأشيل لو جزء صغير من كل اللي شايله جواك ♥️",

"مهما الدنيا ضغطت عليك، افتكر إني بدعيلك في كل لحظة وكل ثانية ♥️",

"أنا فخورة بيك أوي، مش عشان اللي بتعمله، فخورة إن معايا شخص صبور وبيعافر ويحاول كل يوم عشانا ♥️",

"نفسي ييجي اليوم اللي نبص فيه ورا ونفتكر كل التعب ده ونقول الحمد لله إننا عديناه ووصلنا سوا ♥️",

"مستنية اليوم اللي ترجع فيه من يوم طويل وأكون أنا بيتك وراحتك، ونفضل الأمان والسند لبعض ♥️",

"أنا مش مستنية منك تبقى مثالي، أنا بحبك زي ما أنت، في قوتك وتعبك وأيامك الحلوة والصعبة. بتمنى من كل قلبي ربنا يقويك، وما يغيرش قلبك ولا جدعنتك، ويحبب فيك خلقه، ونفضل دايمًا مع بعض ♥️",

"لما تتعب من الدنيا افتكر إن فيه حد نفسه يكون سبب في راحتك وابتسامتك، مش سبب في تعبك. بحبك ♥️"
];

let opened = new Set();

function login() {
  if (document.getElementById("password").value === secretPassword) {
    document.getElementById("login").style.display = "none";
    document.getElementById("starsArea").style.display = "block";
    createStars();
  } else {
    document.getElementById("error").innerText =
      "كلمة السر مش صح، حاول تاني ❤️";
  }
}

function createStars() {
  const area = document.getElementById("stars");

  loveMessages.forEach((message,index) => {
    const star = document.createElement("button");
    star.className = "star";
    star.innerHTML = "✦";
    star.setAttribute("aria-label","الرسالة " + (index + 1));

    star.onclick = () => {
      document.getElementById("messageText").innerText = message;
      document.getElementById("modal").style.display = "flex";

      opened.add(index);
      star.classList.add("opened");

      document.getElementById("counter").innerText =
        "فتحت " + opened.size + " من 11 نجمة";
    };

    area.appendChild(star);
  });
}

function closeMessage() {
  document.getElementById("modal").style.display = "none";

  if (opened.size === loveMessages.length) {
    document.getElementById("starsArea").style.display = "none";
    document.getElementById("ending").style.display = "block";
  }
}

</script>
</body>
</html>
