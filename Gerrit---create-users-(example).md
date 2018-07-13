
```
import json
from urllib.parse import urljoin

import requests

USER = "s.lebedev"
PASSWORD = ""
PROJECT = "python-q2-2018"


class Gerrit:
    def __init__(self, api_url, auth):
        self.api_url = api_url
        self.auth = auth

    def _request(self, method, uri, **kwargs):
        url = urljoin(self.api_url, uri)
        return requests.request(method, url, auth=self.auth, **kwargs)

    def create_group(self, user):
        group_uri = f"groups/{user}"
        if not self._request("GET", group_uri).ok:
            self._request("PUT", group_uri, json={
                "name": user,
                "description": f"Python training solutions by {user}",
                "members": [user]
            }).raise_for_status()

    def include_group(self, user, group):
        self._request("POST", f"groups/{user}/groups",
                      json={"groups": [group]}).raise_for_status()

    def create_branch(self, project, user):
        branch_uri = f"projects/{project}/branches/{user}"
        if not self._request("GET", branch_uri).ok:
            self._request("PUT", branch_uri, json={
                "revision": "master"
            }).raise_for_status()

    def create_permissions(self, project, user):
        xallow = {"exclusive": True, "rules": {user: {
            "action": "ALLOW", "force": False
        }}}
        permissions = {
            "read": xallow,
            "push": xallow,
            "addPatchSet": xallow,
            "create": xallow
        }
        self._request("POST", f"projects/{project}/access", json={
            "add": {
                f"refs/heads/{user}": {"permissions": permissions}
            }
        }).raise_for_status()


if name == "__main__":
    students = [
        "a.ivanov",

        "s.lebedev"  # For testing.
    ]

    gerrit = Gerrit("http://review.criteois.lan/a/",
                    auth=(USER, PASSWORD))

    for idx, student in enumerate(students, 1):
      print(f"{idx:02d}/{len(students)}: {student}")
      gerrit.create_group(student)
      gerrit.include_group(student, "python-training-staff")
      gerrit.create_branch(PROJECT, student)
      gerrit.create_permissions(PROJECT, student)
```