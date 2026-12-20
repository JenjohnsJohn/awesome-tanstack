# awesome-tanstack

TanStack resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [tanstack.com/query](https://tanstack.com/query)
- [tanstack.com/table](https://tanstack.com/table)
- [tanstack.com/virtual](https://tanstack.com/virtual)
- [tanstack.com/router](https://tanstack.com/router)

## Practical comparison

Create a paginated table that stores the sort key in the URL. Edit a record and invalidate only affected pages.

Compare client and server sorting when only one page is loaded.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
