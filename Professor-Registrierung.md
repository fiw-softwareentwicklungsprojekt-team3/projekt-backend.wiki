<h1 dir="ltr">Einladungscodes anlegen</h1>

<p dir="ltr">Professor:innen registrieren sich mit einem Einladungscode über
<code dir="ltr">POST /api/auth/register/professor</code> (E2.5). Diese Seite beschreibt, wie das Team
neue Codes anlegt und weitergibt.</p>

<blockquote dir="ltr">
<p dir="ltr"><strong>Codes nie committen</strong> und nie in Issues, PRs oder dieses Wiki schreiben, denn das Repo ist öffentlich.</p>

</blockquote>

<h2 dir="ltr">Wer kann sich als Professor:in registrieren</h2>

<ul dir="ltr">
<li>Nur mit einer <strong><code dir="ltr">@htw-berlin.de</code>-Adresse</strong>. Andere Adressen (auch <code dir="ltr">@student.htw-berlin.de</code>) ergeben 400.
Grund: Der Login erlaubt nur <code dir="ltr">@student.htw-berlin.de</code> und <code dir="ltr">@htw-berlin.de</code>.</li>
<li>Nur mit einem gültigen, noch nicht eingelösten Code. Jeder Code geht <strong>genau einmal</strong>.</li>
<li>Studierende registrieren sich weiter ohne Code über <code dir="ltr">POST /api/auth/register</code> (nur <code dir="ltr">@student.htw-berlin.de</code>).</li>
</ul>

<h2 dir="ltr">So legt ihr Codes an</h2>

<ol dir="ltr">
<li>In der <code dir="ltr">.env</code> die Ziel-Datenbank eintragen (lokal oder HTW-Server, beim HTW-Server VPN an).</li>
<li>App mit dem Profil <code dir="ltr">einladungscode</code> starten:</li>
</ol>

<div role="group" aria-label="bash code" tabindex="0" dir="ltr"><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>   <span style="color: rgb(129, 136, 152);"># ein Code, 30 Tage gültig</span>
</span><span>   <span style="color: rgb(112, 184, 255);">./mvnw</span> <span style="color: rgb(155, 233, 99);">spring-boot:run</span> <span style="color: rgb(155, 233, 99);">-Dspring-boot.run.profiles=einladungscode</span>
</span><span>
</span><span>   <span style="color: rgb(129, 136, 152);"># mehrere Codes mit eigener Gültigkeit</span>
</span><span>   <span style="color: rgb(112, 184, 255);">./mvnw</span> <span style="color: rgb(155, 233, 99);">spring-boot:run</span> <span style="color: rgb(155, 233, 99);">-Dspring-boot.run.profiles=einladungscode</span> <span style="color: rgb(94, 237, 237);">\</span>
</span><span>     <span style="color: rgb(155, 233, 99);">-Dspring-boot.run.arguments="--einladungscode.anzahl=5 --einladungscode.gueltig-tage=180"</span></span></span></code></pre></div></div>

<ol dir="ltr" start="3" style="">
<li>Die Codes aus dem Log kopieren (zwischen <code dir="ltr">--- Neue Einladungscodes ---</code> und <code dir="ltr">--- Ende ---</code>).</li>
<li>App mit <code dir="ltr">Strg+C</code> beenden.</li>
</ol>

<div dir="ltr" style="">
Parameter | Standard | Bedeutung
-- | -- | --
einladungscode.anzahl | 1 | wie viele Codes
einladungscode.gueltig-tage | 30 | Gültigkeit ab jetzt in Tagen

</div>

<h2 dir="ltr" style="">Wie ein Code aussieht</h2>

<p dir="ltr" style="">12 Zeichen, zufällig (<code dir="ltr">SecureRandom</code>), nur Großbuchstaben und Ziffern ohne die
verwechselbaren Zeichen <code dir="ltr">0 O 1 I L</code>. Beispiel (kein echter Code): <code dir="ltr">K7MPX4QRT9WZ</code>.
Groß-/Kleinschreibung und Leerzeichen am Rand sind bei der Eingabe egal.</p>

<h2 dir="ltr" style="">Codes weitergeben</h2>

<p dir="ltr" style="">Die App verschickt keine E-Mails. Codes werden persönlich weitergegeben:</p>

<ul dir="ltr" style="">
<li>per E-Mail von der HTW-Adresse eines Teammitglieds an die Professor:in</li>
<li>persönlich im Review oder in der Zwischenprüfung</li>
<li>auf der Messe auf einer ausgedruckten Karte (ein Code pro Person)</li>
</ul>

<h2 dir="ltr" style="">Codes für Review, Zwischenprüfung und Messe</h2>

<p dir="ltr" style="">Die Person, der die HTW-Datenbank gehört, legt auf dem HTW-Server <strong>3 bis 5 Codes</strong> mit
langer Gültigkeit an (<code dir="ltr">--einladungscode.anzahl=5 --einladungscode.gueltig-tage=180</code>) und
legt sie im <strong>privaten Team-Kanal</strong> ab. Jede Live-Registrierung verbraucht einen Code.
Für die Vorführung wird eine <code dir="ltr">@htw-berlin.de</code>-Adresse gebraucht.</p>

<p dir="ltr" style="">Lokal (Docker) legt sich jede Person bei Bedarf selbst einen Code an, mit demselben Befehl.</p>

<h2 dir="ltr" style="">Codes ansehen und sperren (pgAdmin)</h2>

<div role="group" aria-label="sql code" tabindex="0" dir="ltr" style=""><div><div></div></div><div>sql</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-sql" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(129, 136, 152);">-- offene Codes</span>
</span><span><span style="color: rgb(204, 123, 244);">SELECT</span> code, gueltig_bis <span style="color: rgb(204, 123, 244);">FROM</span> einladungscode
</span><span> <span style="color: rgb(204, 123, 244);">WHERE</span> eingeloest_von <span style="color: rgb(204, 123, 244);">IS</span> <span style="color: rgb(204, 123, 244);">NULL</span> <span style="color: rgb(204, 123, 244);">AND</span> gueltig_bis &gt; <span style="color: rgb(204, 123, 244);">now</span><span style="color: rgb(211, 215, 222);">()</span>;
</span><span>
</span><span><span style="color: rgb(129, 136, 152);">-- eingelöste Codes mit E-Mail</span>
</span><span><span style="color: rgb(204, 123, 244);">SELECT</span> e.code, n.email, e.eingeloest_am
</span><span>  <span style="color: rgb(204, 123, 244);">FROM</span> einladungscode e <span style="color: rgb(204, 123, 244);">JOIN</span> nutzende n <span style="color: rgb(204, 123, 244);">ON</span> n.nutzende_id = e.eingeloest_von;
</span><span>
</span><span><span style="color: rgb(129, 136, 152);">-- Code sperren</span>
</span><span><span style="color: rgb(204, 123, 244);">UPDATE</span> einladungscode <span style="color: rgb(204, 123, 244);">SET</span> gueltig_bis = <span style="color: rgb(204, 123, 244);">now</span><span style="color: rgb(211, 215, 222);">()</span> <span style="color: rgb(204, 123, 244);">WHERE</span> code = <span style="color: rgb(155, 233, 99);">'...'</span>;</span></span></code></pre></div></div>

<p dir="ltr" style="">Mehr Details (auch eine Notlösung nur mit SQL): <code dir="ltr">docs/einladungscodes.md</code> im Backend-Repo.</p>