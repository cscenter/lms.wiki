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




Как подключаться с помощью куска говна, под названием python-ldap (3.1.0). Надеюсь, что не придётся её использовать, но на всякий случай сохраню прогресс здесь.

```
# -*- coding: utf-8 -*-

import logging
import ldap
import ldif
import sys
import platform

logger = logging.getLogger(__name__)

ldapmodule_trace_level = 1
ldapmodule_trace_file = sys.stderr
# ldap.set_option(ldap.OPT_DEBUG_LEVEL, 255)

REQUIRED_SETTINGS = [
    "LDAP_CLIENT_URI",
    "LDAP_TLS_TRUSTED_CA_CERT_FILE"
]

# for attr in REQUIRED_SETTINGS:
#     if not hasattr(settings, attr):
#         raise ImproperlyConfigured(
#             "Please add {0!r} to your settings module".format(attr))
#
# if not ldap.TLS_AVAIL:
#     raise ImproperlyConfigured("python-ldap should be built with TLS support")

LDAP_CLIENT_URI = "ldap://review.compscicenter.ru:389"
LDAP_DB_SUFFIX = 'dc=review,dc=compscicenter,dc=ru'
LDAP_TLS_TRUSTED_CA_CERT_FILE = "/Users/jetbrains/Downloads/tmp/trustedCA.crt"


ldap.set_option(ldap.OPT_X_TLS_REQUIRE_CERT, ldap.OPT_X_TLS_DEMAND)
# XXX: On Mac OS add trusted CA to keychain.
if platform.system() != 'Darwin':
    ldap.set_option(ldap.OPT_X_TLS_CACERTFILE, LDAP_TLS_TRUSTED_CA_CERT_FILE)

# TODO: use as context manager?
def connect():
    """ LDAPv3 connection with StartTLS """
    # Always check server certificate
    ldap.set_option(ldap.OPT_X_TLS_REQUIRE_CERT, ldap.OPT_X_TLS_DEMAND)
    connection = ldap.initialize(LDAP_CLIENT_URI,
                                 # trace_level=ldapmodule_trace_level,
                                 trace_file=ldapmodule_trace_file)
    connection.network_timeout = 5  # seconds
    connection.protocol_version = ldap.VERSION3
    # Fail if TLS is not available.
    # FIXME: вроде можно заменить на connection.start_tls_s()  все строчки ниже
    # connection.set_option(ldap.OPT_X_TLS, ldap.OPT_X_TLS_DEMAND)
    # connection.set_option(ldap.OPT_X_TLS_DEMAND, True)
    # connection.set_option(ldap.OPT_X_TLS_NEWCTX, 0)
    connection.start_tls_s()  # <- open tcp connection here
    return connection

# https://hub.packtpub.com/python-ldap-applications-part-1-installing-and-configuring-python-ldap-library-and-bin/

# client = connect()
# client.simple_bind_s(f"cn=admin,{LDAP_DB_SUFFIX}", "superStrongPassword")
#
# res = client.search_s(f'ou=users,{LDAP_DB_SUFFIX}', ldap.SCOPE_SUBTREE)
# print(res)

"""
def _ldap_connection(self):
        if self.no_verify:
            ldap.set_option(ldap.OPT_X_TLS_REQUIRE_CERT,
                            ldap.OPT_X_TLS_NEVER)

        ldap_cxn = ldap.initialize('{0}'.format(self.uri))
        ldap_cxn.protocol_version = 3
        ldap_cxn.set_option(ldap.OPT_REFERRALS, 0)

        if self.tls and not self.uri.startswith('ldaps'):
            ldap_cxn.start_tls_s()

        yield ldap_cxn 
"""

dn = f"uid=gerrit_admin_user,ou=users,{LDAP_DB_SUFFIX}"
entry = {
    # 'objectClass': ['inetOrgPerson', 'simpleSecurityObject'],
    # 'uid': '<unique_id>',
    'sn': ['Фамилия'],
    # 'cn': ['full name'],
    # 'displayName': 'full name',
    # 'mail': 'student email',
    # 'userPassword': '{SSHA}x'
}

print(sys.getdefaultencoding())
print(sys.stdout.encoding)
sys.stdout.write('тест')
ldif_writer = ldif.LDIFWriter(sys.stdout)
# Не работает в python 3, печаль.
ldif_writer.unparse(dn, entry)


# https://helpful.knobs-dials.com/index.php/Python-ldap_notes
# https://www.openldap.org/doc/admin24/tls.html

```