

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nova AI Chatbot</title>

<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}
body{background:#f3f1ff;height:100vh;display:flex;justify-content:center;align-items:center;padding:15px}
.chat-container{width:100%;max-width:850px;height:90vh;background:white;border-radius:20px;box-shadow:0 10px 40px #0002;display:flex;flex-direction:column;overflow:hidden}
.header{background:linear-gradient(120deg,#6845dc,#a16be8);color:white;padding:22px;display:flex;align-items:center;gap:14px}
.logo{font-size:35px}
.header h2{font-size:23px}
.header p{font-size:13px;margin-top:5px;color:#eee}
.status{margin-left:auto;font-size:12px}
.status span{color:#7dffb0}
.settings{padding:12px 18px;background:#faf9ff;border-bottom:1px solid #eee}
.settings input{width:100%;padding:11px;border:1px solid #ddd;border-radius:8px;outline:none}
.chat-area{flex:1;overflow-y:auto;padding:22px;background:#fcfbff}
.welcome{text-align:center;margin:60px auto 30px}
.welcome .robot{font-size:55px}
.welcome h1{color:#6845dc;margin:15px}
.welcome p{color:#777;line-height:1.6}
.message{display:flex;gap:10px;margin-bottom:20px;align-items:flex-start}
.avatar{width:36px;height:36px;border-radius:50%;background:#7655df;color:white;display:grid;place-items:center;flex-shrink:0}
.user{flex-direction:row-reverse}
.user .avatar{background:#333}
.bubble{padding:13px 16px;border-radius:13px;background:#eeeaff;max-width:80%;line-height:1.6;white-space:pre-wrap;overflow-wrap:anywhere}
.user .bubble{background:#7655df;color:white}
.typing{color:#7655df;margin:10px 45px}
.input-area{padding:17px;border-top:1px solid #eee;background:white}
.input-box{display:flex;gap:10px;align-items:center}
textarea{flex:1;resize:none;border:1px solid #ddd;border-radius:12px;padding:14px;font-size:15px;outline:none;min-height:48px;max-height:120px}
button{border:none;cursor:pointer;border-radius:10px}
.send{background:#7655df;color:white;padding:15px 20px;font-size:17px}
.send:disabled{opacity:.5;cursor:not-allowed}
.clear{background:#eeeaff;color:#6845dc;padding:11px 14px}
.note{text-align:center;color:#999;font-size:11px;margin-top:10px}
@media(max-width:600px){.chat-container{height:96vh}.header{padding:16px}.chat-area{padding:14px}.bubble{max-width:88%}.welcome{margin-top:40px}}
</style>
</head>

<body>

<div class="chat-container">

    <header class="header">
        <div class="logo">🤖</div>
        <div>
            <h2>Nova AI Assistant</h2>
            <p>Your smart AI chatbot powered by Gemini</p>
        </div>
        <div class="status">● <span>Online</span></div>
    </header>

    <div class="settings">
        <input type="password" id="apiKey" placeholder="Enter your Gemini API Key">
    </div>

    <main class="chat-area" id="chatArea">
        <div class="welcome" id="welcome">
            <div class="robot">✨</div>
            <h1>Hello! Welcome to Nova AI</h1>
            <p>Ask me anything. I can answer questions, explain topics,<br>help with coding and much more!</p>
        </div>
        <div id="messages"></div>
    </main>

    <footer class="input-area">
        <div class="input-box">
            <textarea id="question" placeholder="Ask your question here..." rows="1"></textarea>
            <button class="send" id="sendBtn" onclick="sendMessage()">➤</button>
            <button class="clear" onclick="clearChat()">Clear</button>
        </div>
        <p class="note">Nova AI can make mistakes. Verify important information.</p>
    </footer>

</div>

<script>
const API_URL =
"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent";

const messages = document.getElementById("messages");
const questionInput = document.getElementById("question");
const sendBtn = document.getElementById("sendBtn");

let conversation = [];

function addMessage(text, sender) {
    document.getElementById("welcome").style.display = "none";

    const row = document.createElement("div");
    row.className = "message " + (sender === "user" ? "user" : "");

    const avatar = document.createElement("div");
    avatar.className = "avatar";
    avatar.textContent = sender === "user" ? "👤" : "🤖";

    const bubble = document.createElement("div");
    bubble.className = "bubble";
    bubble.textContent = text;

    row.appendChild(avatar);
    row.appendChild(bubble);
    messages.appendChild(row);

    document.getElementById("chatArea").scrollTop =
        document.getElementById("chatArea").scrollHeight;
}

function showTyping() {
    const typing = document.createElement("div");
    typing.id = "typing";
    typing.className = "typing";
    typing.textContent = "🤖 Nova AI is thinking...";
    messages.appendChild(typing);
}

function removeTyping() {
    const typing = document.getElementById("typing");
    if (typing) typing.remove();
}

async function sendMessage() {
    const question = questionInput.value.trim();
    const apiKey = document.getElementById("apiKey").value.trim();

    if (!question) return;

    if (!apiKey) {
        alert("Please enter your Gemini API Key.");
        return;
    }

    addMessage(question, "user");
    questionInput.value = "";
    sendBtn.disabled = true;

    conversation.push({
        role: "user",
        parts: [{text: question}]
    });

    showTyping();

    try {
        const response = await fetch(API_URL + "?key=" + encodeURIComponent(apiKey), {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                contents: conversation,
                generationConfig: {
                    temperature: 0.7,
                    maxOutputTokens: 2048
                }
            })
        });

        const data = await response.json();

        if (!response.ok) {
            throw new Error(data.error?.message || "API request failed.");
        }

        const answer =
            data.candidates?.[0]?.content?.parts
                ?.map(part => part.text || "")
                .join("")
                .trim();

        if (!answer) {
            throw new Error("No answer received. Please try again.");
        }

        conversation.push({
            role: "model",
            parts: [{text: answer}]
        });

        removeTyping();
        addMessage(answer, "bot");

    } catch (error) {
        removeTyping();

        conversation.pop();

        addMessage("Error: " + error.message, "bot");

    } finally {
        sendBtn.disabled = false;
        questionInput.focus();
    }
}

function clearChat() {
    messages.innerHTML = "";
    conversation = [];
    document.getElementById("welcome").style.display = "block";
}

questionInput.addEventListener("keydown", function(event) {
    if (event.key === "Enter" && !event.shiftKey) {
        event.preventDefault();
        sendMessage();
    }
});
</script>

</body>
</html>
