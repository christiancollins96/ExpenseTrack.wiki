# SQLite Database Guide for ExpenseTrack

## Purpose

This guide shows how to save structured data in an Android app with SQLite. ExpenseTrack is the example because it must keep a list of expenses on the phone, even when it is offline. SQLite suits repeating, structured data like this (Android Developers, 2026). The code uses the raw SQLite classes so each step is visible. Android Developers (2026) recommends the Room library for larger projects.

## Step 1. Plan the schema from the wireframe

A wireframe is a simple black and white layout of each screen. It shows what data the app collects and where it appears, so it is the best starting point for a schema. Every field on the Add Expense wireframe becomes a column.

| Wireframe element | Database action | Column |
|---|---|---|
| Title, Amount, Category, Date fields | insert | title, amount, category, date |
| Save button | insert a row | all columns |
| History list | query | all columns |
| Edit button | update | changed columns |
| Delete button | delete | none |

SQLite has no date type, so the date is stored as text in the form yyyy-MM-dd. The monthly budget stays in SharedPreferences.

## Step 2. Write a contract class

A contract class keeps table and column names in one place, so a name change only happens once (Android Developers, 2026).

```java
public final class ExpenseContract {
    private ExpenseContract() {}

    public static class ExpenseEntry implements BaseColumns {
        public static final String TABLE_NAME = "expense";
        public static final String COLUMN_NAME_TITLE = "title";
        public static final String COLUMN_NAME_AMOUNT = "amount";
        public static final String COLUMN_NAME_CATEGORY = "category";
        public static final String COLUMN_NAME_DATE = "date";
    }
}
```

## Step 3. Create the database with SQLiteOpenHelper

Extend SQLiteOpenHelper and override onCreate and onUpgrade. The helper creates the database only when it is needed (Android Developers, 2026).

```java
public class ExpenseDbHelper extends SQLiteOpenHelper {
    public static final int DATABASE_VERSION = 1;
    public static final String DATABASE_NAME = "ExpenseTrack.db";

    private static final String SQL_CREATE_ENTRIES =
            "CREATE TABLE " + ExpenseContract.ExpenseEntry.TABLE_NAME + " (" +
            ExpenseContract.ExpenseEntry._ID + " INTEGER PRIMARY KEY," +
            ExpenseContract.ExpenseEntry.COLUMN_NAME_TITLE + " TEXT," +
            ExpenseContract.ExpenseEntry.COLUMN_NAME_AMOUNT + " REAL," +
            ExpenseContract.ExpenseEntry.COLUMN_NAME_CATEGORY + " TEXT," +
            ExpenseContract.ExpenseEntry.COLUMN_NAME_DATE + " TEXT)";

    private static final String SQL_DELETE_ENTRIES =
            "DROP TABLE IF EXISTS " + ExpenseContract.ExpenseEntry.TABLE_NAME;

    public ExpenseDbHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(SQL_CREATE_ENTRIES);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL(SQL_DELETE_ENTRIES);
        onCreate(db);
    }
}
```

If you change the schema, raise DATABASE_VERSION. The upgrade above deletes all data, which the Android example allows because its database is only a cache. Expenses are real user records, so a released app should use ALTER TABLE instead.

Create the helper in your activity.

```java
ExpenseDbHelper dbHelper = new ExpenseDbHelper(getApplicationContext());
```

Call getWritableDatabase() and getReadableDatabase() on a background thread, because they can take time (Android Developers, 2026).

## Step 4. Insert an expense (Add Expense screen)

The insert method returns the new row ID, or -1 if there was an error.

```java
SQLiteDatabase db = dbHelper.getWritableDatabase();

ContentValues values = new ContentValues();
values.put(ExpenseContract.ExpenseEntry.COLUMN_NAME_TITLE, "Coffee");
values.put(ExpenseContract.ExpenseEntry.COLUMN_NAME_AMOUNT, 4.50);
values.put(ExpenseContract.ExpenseEntry.COLUMN_NAME_CATEGORY, "Food");
values.put(ExpenseContract.ExpenseEntry.COLUMN_NAME_DATE, "2026-11-19");

long newRowId = db.insert(ExpenseContract.ExpenseEntry.TABLE_NAME, null, values);
```

## Step 5. Read expenses (History screen)

The projection lists the columns you want, the selection is the WHERE part, and the results come back in a Cursor. Selection arguments are kept separate, which protects against SQL injection (Android Developers, 2026).

```java
SQLiteDatabase db = dbHelper.getReadableDatabase();

String[] projection = {
        BaseColumns._ID,
        ExpenseContract.ExpenseEntry.COLUMN_NAME_TITLE,
        ExpenseContract.ExpenseEntry.COLUMN_NAME_AMOUNT
};
String selection = ExpenseContract.ExpenseEntry.COLUMN_NAME_CATEGORY + " = ?";
String[] selectionArgs = { "Food" };
String sortOrder = ExpenseContract.ExpenseEntry.COLUMN_NAME_DATE + " DESC";

Cursor cursor = db.query(
        ExpenseContract.ExpenseEntry.TABLE_NAME,
        projection, selection, selectionArgs, null, null, sortOrder);

List<Long> itemIds = new ArrayList<>();
while (cursor.moveToNext()) {
    itemIds.add(cursor.getLong(
            cursor.getColumnIndexOrThrow(ExpenseContract.ExpenseEntry._ID)));
}
cursor.close();
```

## Step 6. Update and delete (Edit and Delete buttons)

Both methods return the number of rows affected.

```java
// Update
ContentValues values = new ContentValues();
values.put(ExpenseContract.ExpenseEntry.COLUMN_NAME_AMOUNT, 5.00);
String selection = ExpenseContract.ExpenseEntry.COLUMN_NAME_TITLE + " LIKE ?";
String[] selectionArgs = { "Coffee" };
int count = db.update(
        ExpenseContract.ExpenseEntry.TABLE_NAME, values, selection, selectionArgs);

// Delete
int deletedRows = db.delete(
        ExpenseContract.ExpenseEntry.TABLE_NAME, selection, selectionArgs);
```

## Step 7. Close the database

Keep the connection open while the activity needs it, then close it in onDestroy (Android Developers, 2026).

```java
@Override
protected void onDestroy() {
    dbHelper.close();
    super.onDestroy();
}
```

To check your data, use the sqlite3 shell tool in the Android SDK (Android Developers, 2026) or the Database Inspector in Android Studio.

## Using GCP credits

SQLite keeps the data on the phone, so the app works offline. Google Cloud credits can add an optional backup, which is already on the improvement list. Three ideas follow.

1. Upload a backup copy or a CSV export to a Cloud Storage bucket.
2. Keep a synced copy of expenses in Cloud SQL or Firestore.
3. Set a budget alert in Cloud Billing so credits are not used up by accident.

Dhaduk (2022) says data sent to a server should travel over a secure channel such as TLS. Expense records are personal, so any backup should use HTTPS and user sign in.

## Why security matters

Grover (2013) shows that app data can be stored in a local SQLite database and sent to a server over HTTPS. Daraghmi et al. (2023) explain that call logs, messages, and app data sit in SQLite files that investigators examine. Keep the database private and store only what the app needs.

## References

Android Developers. (2026). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite

Daraghmi, E., Qaroush, Z., Hamdi, M., & Cheikhrouhou, O. (2023). Forensic operations for recognizing SQLite content (FORC): An automated forensic tool for efficient SQLite evidence extraction on Android devices. *Applied Sciences, 13*(19), Article 10736. https://doi.org/10.3390/app131910736

Dhaduk, H. (2022, May 19). *How to choose the right mobile app database for your application*. Simform. https://www.simform.com/mobile-app-developers-database-selection/

Grover, J. (2013). Android forensics: Automated data collection and reporting from a mobile device. *Digital Investigation*. https://doi.org/10.1016/j.diin.2013.06.002