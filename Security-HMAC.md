# HMAC Implementation for Microsoft SQL Server.

- **Security_HMAC** - Implements HMAC algorithm. Supported and tested algorithms: MD2, MD4, MD5, SHA, SHA1, SHA2_256, SHA2_512.
- **Security_HashPassword** - Returns base64 string which contains random salt and password hash inside. Use SHA-256 algorithm.
- **Security_IsValidPassword** - Returns 1 if base64 string and password match. Use SHA-256 algorithm.

Example:
```TSQL
DECLARE @password varchar(max) = 'Password'
-- Get base64 string which contains random salt and password hash inside.
DECLARE @base64 varchar(max) = dbo.Security_HashPassword(@password)
-- Validate password against base64 string.
DECLARE @isValid bit = dbo.Security_IsValidPassword(@password, @base64)
-- Print results.
PRINT '@password: ' + @password
PRINT '@base64:   ' + @base64
PRINT '@isValid:  ' + CAST(@isValid as varchar(1))
```
Prints Results:
```txt
@password: Password
@base64:   PWuI+pImYkmS9k1ZmQ5ECBvGGYNrXMxBn6NwBNoN/Xo=
@isValid:  1
```
<hr />

```TSQL
CREATE FUNCTION [dbo].[Security_HMAC] (
       @algorithm sysname,
       @key varbinary(max),
       @message varbinary(max)
)
RETURNS varbinary(max)
AS
BEGIN
	-- Author: Evaldas Jocys, https://www.jocys.com
	-- Created: 2019-07-25
	/* Example:
	-- Convert from Unicode to bytes.
	DECLARE @key  varbinary(max) = CAST(CAST(N'Password' AS nvarchar(max)) AS varbinary(max))
	DECLARE @message varbinary(max) = CAST(CAST(N'Message'  AS nvarchar(max)) AS varbinary(max))
	SELECT @key, @message
	-- Convert from ASCII to bytes.
	SET @key  = CAST('Password' AS varbinary(max))
	SET @message = CAST('Message'  AS varbinary(max))
	SELECT @key, @message
	-- Return hash.
	SELECT dbo.Security_HMAC('SHA2_256', @key, @message)
	*/
	-- Set correct block size for the @algorithm: MD2, MD4, MD5, SHA, SHA1, SHA2_256, SHA2_512.
	DECLARE @blockSize int = 64
	IF @algorithm IN ('MD2')
		SET @blockSize = 16
	IF @algorithm IN ('SHA2_512')
		SET @blockSize = 128
	-- If key is longer than block size then...
	IF LEN(@key) > @blockSize 
		-- hash key to make it block size.
		SET @key = CAST(HASHBYTES(@algorithm, @key) AS varbinary(max))
	-- If key is shorter than block size then...
	IF LEN(@key) < @blockSize 
		-- pad it with zeroes on the right.
		SET @key = CAST(@key AS varbinary(max))
	-- Create inner padding.
	DECLARE
		@i int = 1,
		-- Block-sized inner padding.
		@ipad bigint = CAST(0x3636363636363636 AS bigint),
		-- Inner padded key.
		@i_key_pad varbinary(max) = CAST('' AS varbinary(max))
	WHILE @i < @blockSize
	BEGIN
		SET @i_key_pad = @i_key_pad + CAST((SUBSTRING(@key, @i, 8) ^ @ipad) AS varbinary(max))
		SET @i = @i + 8
	END
	-- Create outer padding.
	DECLARE
		@o int = 1,
		-- Block-sized outer padding
		@opad bigint = CAST(0x5C5C5C5C5C5C5C5C AS bigint),
		-- Outer padded key.
		@o_key_pad varbinary(max) = CAST('' AS varbinary(max))
	WHILE @o < @blockSize
	BEGIN
		SET @o_key_pad = @o_key_pad + CAST((SUBSTRING(@key, @o, 8) ^ @opad) AS varbinary(max))
		SET @o = @o + 8
	END
	-- Return keyed hash.
	RETURN HASHBYTES(@algorithm, @o_key_pad + HASHBYTES(@algorithm, @i_key_pad + @message))
END
```
<hr />

View required for Security_HashPassword function in order to generate random salt.

```TSQL
CREATE VIEW [dbo].[Security_NewID]
AS
SELECT NEWID() AS uniqueidentifier
GO
```
<hr />

```TSQL
CREATE FUNCTION [dbo].[Security_HashPassword] (
	@password varchar(max)
)
RETURNS varchar(max)
AS
BEGIN
	-- Author: Evaldas Jocys, https://www.jocys.com
	-- Created: 2019-07-25
	/* Example:
	DECLARE @base64 varchar(max) = dbo.Security_HashPassword('Password')
	SELECT dbo.Security_IsValidPassword('Password', @base64) as [valid], @base64 as [base]
	*/
	-- Limit hash and salt size to 16 bytes. This will produce base64 which will fit into a varchar(44) field.
	DECLARE @size int = 16
	DECLARE @algorithm sysname = 'SHA2_256'
	-- Use ASCII encoding.
	DECLARE @password_data varbinary(max) = CAST(@password  AS varbinary(max))
	DECLARE @password_salt varbinary(max) = CAST('' as varbinary(max))
	WHILE LEN(@password_salt) < @size
		SET @password_salt = @password_salt + CAST((SELECT * FROM Security_NewID) AS varbinary(16))
	SET @password_salt = SUBSTRING(@password_salt, 1, @size);
	DECLARE @password_hash varbinary(max) = SUBSTRING(dbo.Security_HMAC(@algorithm, @password_salt, @password_data), 1, @size)
	-- Combine salt and hash and convert to HEX.
	DECLARE @salt_hash_bin varbinary(max) = @password_salt + @password_hash
	DECLARE @salt_hash_hex varchar(max) = CONVERT(varchar(max), @salt_hash_bin, 2)
	-- Convert salt and hash to Base64 string.
	DECLARE @base64 varchar(max) = (SELECT @salt_hash_bin FOR XML PATH(''), BINARY BASE64)
	RETURN @base64
END
```
<hr />

```TSQL
CREATE FUNCTION [dbo].[Security_IsValidPassword] (
	@password varchar(max),
	@base64 varchar(max)
)
RETURNS bit
AS
BEGIN
	-- Author: Evaldas Jocys, https://www.jocys.com
	-- Created: 2019-07-25
	/* Example:
	DECLARE @base64 varchar(max) = dbo.Security_HashPassword('Password')
	SELECT dbo.Security_IsValidPassword('Password', @base64) as [valid], @base64 as [base]
	*/
	-- Limit hash and salt size to 16 bytes. This will produce base64 which will fit into a varchar(44) field.
	DECLARE @size int = 16
	DECLARE @algorithm sysname = 'SHA2_256'
	-- Salt and Hash size.
	DECLARE @password_data varbinary(max) = CAST(@password  AS varbinary(max))
	DECLARE @salt_hash_bin varbinary(max) = CAST(N'' as xml).value('xs:base64Binary(sql:variable("@base64"))', 'varbinary(max)');
	DECLARE @salt varbinary(max) = SUBSTRING(@salt_hash_bin, 1, @size)
	DECLARE @hash varbinary(max) = SUBSTRING(@salt_hash_bin, 1+ @size, @size + @size)
	DECLARE @password_hash varbinary(max) = SUBSTRING(dbo.Security_HMAC(@algorithm, @salt, @password_data), 1, @size)
	-- If @base64 string, which contains salt and hash, match with supplied password then...
	IF @password_hash = @hash
		RETURN 1
	RETURN 0
END
```