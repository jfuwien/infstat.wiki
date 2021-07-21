Welcome to the infstat wiki!

# Wie bearbeiten und kompilieren?
Um die Mitschrift auf dem PC mit z.B. TexStudio oder im Internet-Browser mit z.B. Overleaf zu kompliieren, müssen alle Dateien aus dem repository sich in einem Ordner befinden. Die [Zip](https://github.com/jfuwien/infstat/archive/refs/heads/main.zip)-Datei mit allen Dateien kann direkt auf der Hauptseite des Repository heruntergeladen werden oder über den Link.

## .tex files
In der Mitschrift_InfStat.tex steht die Mitschrift, welche auf die class-Datei tstextbook.cls zurückgreift. In dieser kann der Text für die Mitschrift bearbeitet werden. 
### Kapitel
Kapitel werden mit \chapter{Kapitel} begonnen. 

Unterkapitel werden durch \section{Unterkapitel} gestartet.
## .cls files
Die class-Datei beinhaltet die packages, die verschiedenen Environments und weitere Einstellungen wie z.B. individulle short-cuts.
### environments
Es gibt mehrere environments welche mit \begin{environment} ... \end{environment} in der .tex-Datei benutzt werden können. 
Hier ein Überblick über die verschiedenen environments die benutzt wurden: 
* satz für Sätze
* theorem für Propositionen
* lemma für Lemmas
* corollary für Korollar 
* proof für Beweise
* example für Beispiele

### neue Math operatornames
* \DeclareMathOperator{\Cov}{Cov}
* \DeclareMathOperator{\Corr}{Corr}
* \DeclareMathOperator{\VC}{VC} % Varianz-Kovarianz
* \DeclareMathOperator{\Var}{Var}
* \DeclareMathOperator{\rang}{rang}
* \DeclareMathOperator{\F}{F} % Verteilung
* \DeclareMathOperator{\Bin}{Bin} % Binomial-Verteilung
* \DeclareMathOperator{\argmax}{argmax}

### Abkürzungen

* \newcommand{\E}{\mathbb E}
* \newcommand{\N}{\mathbb N}
* \newcommand{\R}{\mathbb R}
* \newcommand{\Prob}{\mathbb P}