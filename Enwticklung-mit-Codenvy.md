Für die Entwicklung in der Cloud Umgebung von https://codenvy.io empfiehlt sich folgende Workspace Konfiguration:
```
{
  "environments": {
    "default": {
      "machines": {
        "dev-machine": {
          "attributes": {
            "memoryLimitBytes": "2147483648"
          },
          "servers": {},
          "agents": [
            "org.eclipse.che.terminal",
            "org.eclipse.che.ws-agent",
            "org.eclipse.che.ssh"
          ]
        }
      },
      "recipe": {
        "location": "codenvy/ubuntu_jdk8",
        "type": "dockerimage"
      }
    }
  },
  "defaultEnv": "default",
  "projects": [
    {
      "links": [],
      "name": "MediathekViewDE",
      "attributes": {
        "contribute_to_branch": [
          "master"
        ]
      },
      "type": "blank",
      "source": {
        "location": "https://github.com/mediathekview/MediathekViewDE.git",
        "type": "git",
        "parameters": {}
      },
      "path": "/MediathekViewDE",
      "description": "Webauftritt von MediathekView",
      "problems": [],
      "mixins": [
        "pullrequest"
      ]
    }
  ],
  "name": "MediathekViewWeb",
  "commands": [
    {
      "commandLine": "cd ${current.project.path} && hugo server --port=8080 --bind=0.0.0.0 --appendPort=false --baseURL=http://${server.port.8080}",
      "name": "Hugo Server",
      "attributes": {
        "previewUrl": "http://${server.port.8080}"
      },
      "type": "custom"
    }
  ],
  "links": []
}
```