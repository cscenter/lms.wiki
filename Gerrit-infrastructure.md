https://github.com/ssssam/ansible-gerrit

Compare and Choose:

* https://github.com/mrlesmithjr/ansible-gerrit
* https://github.com/jtyr/ansible-gerrit
* https://github.com/jpnewman/ansible-role-gerrit

Manual setup:
https://github.com/debops/ansible-slapd
* http://www.it-recipes.com/articles/blog/207

TODO:

* install JRE
* install JCE (cryptocurrency extension)
* create system user account
* install bazel
* install `gerrit-oauth-provider` before init gerrit
* app for github oauth
* ssl? для этого нужно настроить nginx видимо
* (тестировать) `gerrit gsql` - Administrative interface to active database 
* multi-master setup что такое?
Q:

* ssh daemon? Зачем он нужен?
* `fix-legacy-user-id = false` в gerrit-oauth-provider-github-oauth
* `gitBasicAuthPolicy = OAUTH` ? https://github.com/davido/gerrit-oauth-provider/issues/84 Не понимаю, что написано. Надо попробовать оставить OAUTH, после того, как прочитать, нафига вообще gitBasic.. нужен


Чтиво:
http://alblue.bandlem.com/2011/11/git-tip-of-week-git-notes.html

Inspiration:

https://github.com/kbrebanov/ansible-gerrit
https://github.com/bennojoy/openldap_server
https://pro-ldap.ru/tr/zytrax/ape/
https://www.digitalocean.com/community/tutorials/how-to-manage-and-use-ldap-servers-with-openldap-utilities


Вопросы:
https://gerrit-review.googlesource.com/Documentation/config-mail.html
Как можно поменять `{$email.settingsUrl}` при использовании прокси-сервера?
Отправка почты async?

polygerrit можно кастомизировать https://gerrit-review.googlesource.com/Documentation/pg-plugin-dev.html

