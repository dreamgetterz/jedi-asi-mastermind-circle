# Push refresh concept

A repository push can trigger a webhook that tells the manager AI to refresh its view of the board and notes. A loop guard skips the manager’s own pushes so that saving an update does not keep triggering refreshes.

This starter has no listener or automation. Reopen the latest board and notes manually before each claim.
