# Role-check
Just your username you will see your role and rank

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GENLAYER ROLE CHECKER</title>
    <style>
        :root { --discord: #5865F2; --bg: #0d1117; --card: #161b22; --accent: #238636; --gold: #f1c40f; }
        body { font-family: -apple-system, system-ui, sans-serif; background: var(--bg); color: white; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        
        .legend { background: var(--card); border: 1px solid #30363d; padding: 15px; border-radius: 10px; width: 100%; max-width: 450px; margin-bottom: 20px; font-size: 0.85rem; }
        .legend-title { font-weight: bold; color: var(--gold); margin-bottom: 8px; text-transform: uppercase; text-align: center; }
        .legend-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 5px; }

        .search-container { position: relative; width: 100%; max-width: 450px; }
        .search-box { background: var(--card); padding: 25px; border-radius: 12px; border: 1px solid #30363d; text-align: center; z-index: 10; }
        h1 { color: var(--discord); font-size: 1.6rem; margin: 0 0 15px 0; }
        
        input { width: 90%; padding: 12px; border-radius: 8px; border: 1px solid #30363d; background: #010409; color: white; font-size: 1rem; outline: none; }
        
        /* Autocomplete List */
        #autocomplete-list { position: absolute; background: #1c2128; border: 1px solid #30363d; border-radius: 8px; width: 100%; max-height: 200px; overflow-y: auto; z-index: 100; display: none; margin-top: 5px; text-align: left; }
        .suggestion { padding: 10px; cursor: pointer; border-bottom: 1px solid #30363d; display: flex; align-items: center; gap: 10px; }
        .suggestion:hover { background: #30363d; }
        .s-img { width: 24px; height: 24px; border-radius: 50%; }

        .result { margin-top: 20px; display: none; text-align: center; background: #0d1117; padding: 20px; border-radius: 8px; border: 1px solid var(--discord); }
        .avatar-lg { width: 80px; height: 80px; border-radius: 50%; border: 3px solid var(--discord); margin-bottom: 15px; }
        .role-name { color: var(--gold); font-weight: bold; font-size: 1.4rem; display: block; margin-top: 5px; }
        .btn-copy { background: var(--accent); color: white; border: none; padding: 10px; width: 100%; border-radius: 6px; font-weight: bold; cursor: pointer; margin-top: 15px; }

        table { width: 100%; max-width: 500px; margin: 30px 0; border-collapse: collapse; background: var(--card); border-radius: 8px; overflow: hidden; font-size: 0.9rem; }
        th, td { padding: 12px; text-align: left; border-bottom: 1px solid #30363d; }
        th { background: #21262d; color: #8b949e; }
    </style>
</head>
<body>

    <div class="legend">
        <div class="legend-title">🧬 Evolutionary Ranks</div>
        <div class="legend-grid">
            <span>1-6: Molecule</span>
            <span>7-17: Neuron</span>
            <span>18-35: Synapse</span>
            <span>36-53: Brain</span>
            <span>54+: Singularity</span>
        </div>
    </div>

    <div class="search-container">
        <div class="search-box">
            <h1>GENLAYER ROLE CHECKER</h1>
            <input type="text" id="userInput" placeholder="Start typing Discord name..." oninput="handleInput()">
            <div id="autocomplete-list"></div>
            
            <div id="resultBox" class="result">
                <img id="resAvatar" class="avatar-lg" src="">
                <div style="font-size: 1.1rem;"><span id="resName" style="font-weight:bold">--</span></div>
                <div style="color:#8b949e">Rank <span id="resRnk">--</span> | Level <span id="resLvl">--</span></div>
                <span id="resRole" class="role-name">--</span>
                <button class="btn-copy" onclick="copyStats()">📋 Copy & Go Viral</button>
            </div>
        </div>
    </div>

    <table>
        <thead><tr><th>Rank</th><th>Username</th><th>Level</th></tr></thead>
        <tbody id="topList"></tbody>
    </table>

    <script>
        const SID = "1237055789441487021";
        let players = [];

        function getRole(lvl) {
            if (lvl >= 54) return "Singularity";
            if (lvl >= 36) return "Brain";
            if (lvl >= 18) return "Synapse";
            if (lvl >= 7) return "Neuron";
            return "Molecule";
        }

        async function init() {
            try {
                const res = await fetch(`https://api.allorigins.win/get?url=${encodeURIComponent('https://mee6.xyz/api/plugins/levels/leaderboard/' + SID)}`);
                const json = await res.json();
                players = JSON.parse(json.contents).players;
                
                document.getElementById('topList').innerHTML = players.slice(0, 10).map((p, i) => `
                    <tr><td>#${i+1}</td><td>${p.username}</td><td>Lvl ${p.level}</td></tr>
                `).join('');
            } catch (e) { console.error("API error"); }
        }

        function handleInput() {
            const val = document.getElementById('userInput').value.toLowerCase();
            const list = document.getElementById('autocomplete-list');
            list.innerHTML = "";
            if (!val) { list.style.display = "none"; return; }

            const matches = players.filter(p => p.username.toLowerCase().includes(val)).slice(0, 5);
            
            if (matches.length > 0) {
                list.style.display = "block";
                matches.forEach(p => {
                    const div = document.createElement("div");
                    div.className = "suggestion";
                    const avatar = p.avatar ? `https://cdn.discordapp.com/avatars/${p.id}/${p.avatar}.png` : `https://cdn.discordapp.com/embed/avatars/0.png`;
                    div.innerHTML = `<img class="s-img" src="${avatar}"> ${p.username}`;
                    div.onclick = () => selectUser(p);
                    list.appendChild(div);
                });
            } else { list.style.display = "none"; }
        }

        function selectUser(p) {
            document.getElementById('userInput').value = p.username;
            document.getElementById('autocomplete-list').style.display = "none";
            
            document.getElementById('resName').innerText = p.username;
            document.getElementById('resLvl').innerText = p.level;
            document.getElementById('resRnk').innerText = "#" + (players.indexOf(p) + 1);
            document.getElementById('resRole').innerText = getRole(p.level);
            document.getElementById('resAvatar').src = p.avatar ? `https://cdn.discordapp.com/avatars/${p.id}/${p.avatar}.png` : `https://cdn.discordapp.com/embed/avatars/0.png`;
            document.getElementById('resultBox').style.display = "block";
        }

        function copyStats() {
            const name = document.getElementById('resName').innerText;
            const rnk = document.getElementById('resRnk').innerText;
            const lvl = document.getElementById('resLvl').innerText;
            const rol = document.getElementById('resRole').innerText;
            const text = `🧬 **GENLAYER ROLE CHECKER**\n👤 User: ${name}\n🏆 Rank: ${rnk} | 🎖️ Level: ${lvl}\n✨ Current Form: **${rol}**\n\nCheck yours: ${window.location.href}`;
            navigator.clipboard.writeText(text);
            alert("Copied! Now go viral in Discord! 🚀");
        }

        init();
    </script>
</body>
</html>
