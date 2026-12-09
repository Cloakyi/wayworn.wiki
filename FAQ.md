# <img src="https://cdn.modrinth.com/data/cached_images/53844cb821e41d11ea76599fe8387e815ba885ee.png" width="32" alt="Pixel book icon"> FAQ

Short answers to common questions.

<details>
<summary><b>Does it work on servers?</b></summary>
<br>
Yes. It runs only on your client, works on any server, and the server doesn't need it. Nothing is sent to the server.
</details>

<details>
<summary><b>Do other players see my marks?</b></summary>
<br>
No. The marks exist only in your game, and only your own steps are recorded.
</details>

<details>
<summary><b>Do the marks fade?</b></summary>
<br>
No. They stay until you use <b>Forget this place</b> or delete the files. Busy paths get stronger, up to 10 visits.
</details>

<details>
<summary><b>Where is my data?</b></summary>
<br>
In <code>&lt;gameDir&gt;/wayworn/</code>, one file per world or server and dimension. Settings are in <code>config/wayworn.properties</code>.
</details>

<details>
<summary><b>Can I move my marks to another computer?</b></summary>
<br>
Copy the <code>wayworn</code> folder. Marks are tied to the world folder name or the server address, so keep those the same.
</details>

<details>
<summary><b>Does it cost performance?</b></summary>
<br>
Only marks within the draw distance are drawn. The default is 64 blocks. If it costs frames in a large cave system, lower the distance in the settings.
</details>

<details>
<summary><b>Do I need shaders?</b></summary>
<br>
No. Marks also work without shaders. With shaders and Iris, glowing marks shine like a light source.
</details>

<details>
<summary><b>The marks are hard to see by day. What can I do?</b></summary>
<br>
Turn on glow mode and raise <b>Glow strength</b> in the settings above 100 %. The marks then add light to the ground and stand out in daylight too. 200 % is clearly bright, 300 % almost white. Since version 1.1.0.
</details>

<details>
<summary><b>Can I change the colours?</b></summary>
<br>
Yes. Edit the hex colours and names of the three profiles in <code>config/wayworn.properties</code>.
</details>

<details>
<summary><b>Why does it need Fabric API?</b></summary>
<br>
For the keys, the world rendering hook and the tick events.
</details>

<details>
<summary><b>Is there a Forge or NeoForge version?</b></summary>
<br>
Not at the moment.
</details>

<details>
<summary><b>Can I use it in my modpack?</b></summary>
<br>
Yes. Wayworn is released under the <a href="https://github.com/Cloakyi/wayworn/blob/main/LICENSE">Cloaki License</a>. A modpack that ships the unchanged mod file next to other mods is fine; keep the link to the <a href="https://github.com/Cloakyi/wayworn">repository</a>. Paid modpacks, and modpacks by someone with a donation link or creator rewards, count as commercial use and need an email to info@cloaki.de first. Details: <a href="https://github.com/Cloakyi/wayworn/blob/main/FORKING.md">Forks and reuse</a>.
</details>

<br>

| | |
|:---|---:|
| [‹ Troubleshooting](Troubleshooting) | [Building from source ›](Building-from-source) |
