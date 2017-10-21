# Versao 1.0 - Tabuada e Fatorial
# ## Versao 1.1 - Bascara
# Versao 1.2 - Pitagoras


# Log das comandos executados:
C:\temp\Git>git clone https://github.com/victormoretto/75gcf
Cloning into '75gcf'...
warning: You appear to have cloned an empty repository.

C:\temp\Git>git add C:\temp\Git\75gcf\git\src\git\Git.java
fatal: Not a git repository (or any of the parent directories): .git

C:\temp\Git>cd 75gcf

C:\temp\Git\75gcf>git add C:\Users\Victor\Documents\NetBeansProjects\git\src\git\Git.java
fatal: C:\Users\Victor\Documents\NetBeansProjects\git\src\git\Git.java: 'C:\Users\Victor\Documents\NetBeansProjects\git\src\git\Git.java' is outside repository

C:\temp\Git\75gcf>git add Git.java

C:\temp\Git\75gcf>git commit -m "Funcao tabuada"

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'Victor@DESKTOP-UBUAMMH.(none)')

C:\temp\Git\75gcf>git config --global user.email "victorwpnm@gmail.com"

C:\temp\Git\75gcf>git config --global user.name "victormoretto"

C:\temp\Git\75gcf>git commit -m "Funcao tabuada"
[master (root-commit) 9ea270a] Funcao tabuada
 1 file changed, 15 insertions(+)
 create mode 100644 Git.java

C:\temp\Git\75gcf>git push
Counting objects: 3, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 428 bytes | 428.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/victormoretto/75gcf
 * [new branch]      master -> master

C:\temp\Git\75gcf>git commit -m "Funcao fatorial"
On branch master
Your branch is up-to-date with 'origin/master'.

Changes not staged for commit:
        modified:   Git.java

no changes added to commit

C:\temp\Git\75gcf>git commit -m "Funcao fatorial"
On branch master
Your branch is up-to-date with 'origin/master'.

Changes not staged for commit:
        modified:   Git.java

no changes added to commit

C:\temp\Git\75gcf>git push
Everything up-to-date

C:\temp\Git\75gcf>git add Git.java

C:\temp\Git\75gcf>git commit -m "Funcao fatorial"
[master b3baaa7] Funcao fatorial
 1 file changed, 7 insertions(+)

C:\temp\Git\75gcf>git tag

C:\temp\Git\75gcf>git tag -a versao 1.0
fatal: Failed to resolve '1.0' as a valid ref.

C:\temp\Git\75gcf>git tag -a v1.0 -m 'Versao 1.0'
fatal: Failed to resolve '1.0'' as a valid ref.

C:\temp\Git\75gcf>git tag -a v1.0
fatal: no tag message?

C:\temp\Git\75gcf>git tag -a v1.0 -m 'Versao "1.0"'
fatal: Failed to resolve '1.0'' as a valid ref.

C:\temp\Git\75gcf>git tag -a v1.0 -m  Verap "1.0"
fatal: Failed to resolve '1.0' as a valid ref.

C:\temp\Git\75gcf>git tag -a v1.0 -m  "Versao 1.0"

C:\temp\Git\75gcf>git sow v1.0
git: 'sow' is not a git command. See 'git --help'.

The most similar command is
        show

C:\temp\Git\75gcf>git show v1.0
tag v1.0
Tagger: victormoretto <victorwpnm@gmail.com>
Date:   Sat Oct 21 00:30:35 2017 -0200

Versao 1.0

commit b3baaa7c5e94ad96184ce7c0b30f9e1d3a8ed64a (HEAD -> master, tag: v1.0)
Author: victormoretto <victorwpnm@gmail.com>
Date:   Sat Oct 21 00:26:16 2017 -0200

    Funcao fatorial

diff --git a/Git.java b/Git.java
index 3a7fb95..07740d1 100644
--- a/Git.java
+++ b/Git.java
@@ -11,5 +11,12 @@ public class Git {
             System.out.println(numero+" x "+i+" = "+numero*i);
         }
     }
+
+       numero = Integer.parseInt(JOptionPane.showInputDialog("Informe Numero"));
+        int resultadoFatorial=1;
+        for (int i = 1; i<=numero; i++){
+            resultadoFatorial*=i;
+        }
+        System.out.println("Resultado Fatorial: "+resultadoFatorial);

 }

C:\temp\Git\75gcf>git checkout -b bascara
Switched to a new branch 'bascara'

C:\temp\Git\75gcf>git add Git.java

C:\temp\Git\75gcf>git commtit Git.java -m "Funcao Bascara - Branch Bascara"
git: 'commtit' is not a git command. See 'git --help'.

The most similar command is
        commit

C:\temp\Git\75gcf>git commit Git.java -m "Funcao Bascara - Branch Bascara"
[bascara ffa5425] Funcao Bascara - Branch Bascara
 1 file changed, 9 insertions(+)

C:\temp\Git\75gcf>git checkout -b pitagoras
Switched to a new branch 'pitagoras'

C:\temp\Git\75gcf>git commit Git.java -m "Funcao Pitagoras - Branch Pitagoras"
On branch pitagoras
nothing to commit, working tree clean

C:\temp\Git\75gcf>git commit Git.java -m "Funcao Pitagoras - Branch Pitagoras"
On branch pitagoras
nothing to commit, working tree clean

C:\temp\Git\75gcf>git commit Git.java -m "Funcao Pitagoras - Branch Pitagoras"
[pitagoras f0803ac] Funcao Pitagoras - Branch Pitagoras
 1 file changed, 4 insertions(+)

C:\temp\Git\75gcf>git push
fatal: The current branch pitagoras has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin pitagoras


C:\temp\Git\75gcf>git checkout master
Switched to branch 'master'
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

C:\temp\Git\75gcf>git merge bascara
Updating b3baaa7..ffa5425
Fast-forward
 Git.java | 9 +++++++++
 1 file changed, 9 insertions(+)

C:\temp\Git\75gcf>git commit Git.java
On branch master
Your branch is ahead of 'origin/master' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

C:\temp\Git\75gcf>git checkout bascara
Switched to branch 'bascara'

C:\temp\Git\75gcf>git checkout master
Switched to branch 'master'
Your branch is ahead of 'origin/master' by 2 commits.
  (use "git push" to publish your local commits)

C:\temp\Git\75gcf>git checkout pitagoras
Switched to branch 'pitagoras'

C:\temp\Git\75gcf>git checkout master
Switched to branch 'master'
Your branch is ahead of 'origin/master' by 2 commits.
  (use "git push" to publish your local commits)

C:\temp\Git\75gcf>git tag -a v1.1 -m  "Versao 1.1"

C:\temp\Git\75gcf>git merge pitagoras
Updating ffa5425..f0803ac
Fast-forward
 Git.java | 4 ++++
 1 file changed, 4 insertions(+)

C:\temp\Git\75gcf>git commit Git.java
On branch master
Your branch is ahead of 'origin/master' by 3 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

C:\temp\Git\75gcf>git tag -a v1.2 -m  "Versao 1.2"

C:\temp\Git\75gcf>git push
Counting objects: 9, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (6/6), done.
Writing objects: 100% (9/9), 1.12 KiB | 1.12 MiB/s, done.
Total 9 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/victormoretto/75gcf
   9ea270a..f0803ac  master -> master

C:\temp\Git\75gcf>
