
# Developer Data

coin developer data

## Structure

`DeveloperData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Forks` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository forks |
| `Stars` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository stars |
| `Subscribers` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository subscribers |
| `TotalIssues` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository total issues |
| `ClosedIssues` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository closed issues |
| `PullRequestsMerged` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository pull requests merged |
| `PullRequestContributors` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository pull request contributors |
| `CodeAdditionsDeletions4Weeks` | [`CodeAdditionsDeletions4Weeks`](../../doc/models/code-additions-deletions-4-weeks.md) | Optional | coin code additions and deletions in 4 weeks |
| `CommitCount4Weeks` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin repository commit count in 4 weeks |
| `Last4WeeksCommitActivitySeries` | [`List<double>`](../../doc/models/precision-enum.md) | Optional | coin repository last 4 weeks commit activity series |

## Example (as JSON)

```json
{
  "forks": 255.02,
  "stars": 197.48,
  "subscribers": 238.54,
  "total_issues": 133.7,
  "closed_issues": 184.74
}
```

