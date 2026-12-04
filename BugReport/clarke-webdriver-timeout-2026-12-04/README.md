# Clarke WebDriver stops rendering while the node remains synced

On December 4, 2026, WebDriver 0.0.12 repeatedly logged
`Target.createBrowserContext timed out` on our Clarke deployment.
GenLayer Node v0.6.1 remained synced (`blocksBehind: 0`).

Restarting only the WebDriver container restored rendering.
No deterministic reproduction has been established.

![WebDriver log before and after the restart](Screenshot_1.png)
