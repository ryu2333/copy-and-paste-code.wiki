Bulk insert records code in C# ado.net.
The targetTable (type of DataTable) should have the same columns as the designated sql table for the bulk insert to work.
Roll back occurs if any exception is thrown while inserting the records.
If the data gets inserted exceeds the column max length, the LogColumnLengthMismatch method will log the column name in trouble. This is really handy.
For instance, there is a Name column with varchar(100), insertion works find if the Name data length is under 100. But for corrupted data or valid (really long Name) data gets inserted - let say Name is 101 length. The bulk insert fails and the method will log the Name column has the length issue.


***

private void InsertData(DataTable targetTable, string deleteSql = null)
{

	using (var conn = new SqlConnection("YOUR_CONNECTION_STRING"))
	{
		conn.Open();
		using (var trans = conn.BeginTransaction())
		{
			using (var bulk = new SqlBulkCopy(conn, SqlBulkCopyOptions.Default, trans)
			{ DestinationTableName = targetTable.TableName, BatchSize = 5000 })
			{
				try
				{
					// 1. Wipe out all rows in table that will have insert later
					if(!string.IsNullOrEmpty(deleteSql))
					{
						SqlCommand cmd = new SqlCommand(deleteSql, conn, trans);
						cmd.CommandType = CommandType.Text;
						cmd.ExecuteNonQuery();
					}

					// 2. Bulk insert all records
					foreach (DataColumn m in targetTable.Columns)
					{
						bulk.ColumnMappings.Add(m.ColumnName, m.ColumnName);
					}

					bulk.WriteToServer(targetTable);

					trans.Commit();
				}
				catch (SqlException sqlEx)
				{
					Logger.Instance.Error(sqlEx);
					try { trans.Rollback(); }
					catch (Exception exRoll)
					{
						Logger.Instance.Error("SQL Bulk Insert Rollback Exception within SqlException", exRoll);
					}
					LogColumnLengthMismatch(sqlEx, bulk);

					throw;
				}
				catch (Exception ex)
				{
					Logger.Instance.Error(ex);
					try { trans.Rollback(); }
					catch (Exception exRoll)
					{
						Logger.Instance.Error("SQL Bulk Insert Rollback Exception within Exception", exRoll);
					}

					throw;
				}
			}
		}
	}
	
}



private void LogColumnLengthMismatch(SqlException ex, SqlBulkCopy bulkCopy)
{

	if (ex.Message.Contains("Received an invalid column length from the bcp client for colid"))
	{
		string pattern = @"\d+";
		Match match = Regex.Match(ex.Message.ToString(), pattern);
		var index = Convert.ToInt32(match.Value) - 1;

		FieldInfo fi = typeof(SqlBulkCopy).GetField("_sortedColumnMappings", BindingFlags.NonPublic | BindingFlags.Instance);
		var sortedColumns = fi.GetValue(bulkCopy);
		var items = (Object[])sortedColumns.GetType().GetField("_items", BindingFlags.NonPublic | BindingFlags.Instance).GetValue(sortedColumns);

		FieldInfo itemdata = items[index].GetType().GetField("_metadata", BindingFlags.NonPublic | BindingFlags.Instance);
		var metadata = itemdata.GetValue(items[index]);

		var column = metadata.GetType().GetField("column", BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance).GetValue(metadata);
		var length = metadata.GetType().GetField("length", BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance).GetValue(metadata);

		var msg = $"Column: {column} contains data with a length greater than: {length}";

		Logger.Instance.Error(msg);
	}
}