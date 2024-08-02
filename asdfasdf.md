```
    "github": "esno ./src/github-stat.ts",
    "octokit": "^4.0.2"
```

```
import { Octokit } from 'octokit'

const octokit = new Octokit({
  auth: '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'
})

octokit
  .request('GET /repos/{owner}/{repo}/issues', {
    owner: 'opentiny',
    repo: 'tiny-vue'
  })
  .then((res) => {
    fs.writeFileSync('./github-stat.json', JSON.stringify(res, null, 2) + '\n')
  })
```