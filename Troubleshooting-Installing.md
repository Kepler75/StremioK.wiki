[Home](Home) › [Troubleshooting](Home#troubleshooting)

# Installing

| What you see | Why, and what to do |
|--------------|---------------------|
| Tizen Studio: the install fails with a certificate error | A retail TV only takes apps signed with a *Samsung* certificate profile that includes its DUID. Create one in Certificate Manager (Samsung account, the TV's DUID added) and build again; a Tizen-only profile won't install. |
| An update won't install over StremioK (a certificate mismatch) | It's signed with another certificate than the installed one. Sign with the same profile, or uninstall StremioK first (its settings and progress go with it). |
| The TV isn't found (Tizen Studio, Apps2Samsung) | Developer Mode on, with *Host PC IP* set to that computer; restart the TV; both on one network. |
| *Hold BACK to close StremioK* after Exit | The TV didn't let StremioK close itself (it can happen under TizenBrew). Hold BACK for a second: the TV closes it. |
| TizenBrew: no downloads, drive index or home bar preview | Those need the sideloaded app (see the [installation guide](Installing#which-way-to-install)). For YouTube, update TizenBrew. |
