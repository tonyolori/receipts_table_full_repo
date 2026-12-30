# receipts_table

A Flutter demo of a custom receipts table from an inventory management app I worked on. It is a paginated, editable table with columns for account code, account name, line note, debit, credit and year, and new rows can be added from the table.

Live demo: https://tonyolori.github.io/flutter-receipts-table/

## Run

```bash
flutter pub get
flutter run -d chrome
```

The paginated table itself is a modified copy of Flutter's `PaginatedDataTable`, in `lib/paginated/`.

## Related repos

- [receipts_table_dart](https://github.com/tonyolori/receipts_table_dart): the same Dart files on their own
- [flutter-receipts-table](https://github.com/tonyolori/flutter-receipts-table): the built web version behind the live demo
