CREATE TABLE "usuaris" (
	"user_id"	INTEGER NOT NULL,
	"user"	TEXT,
	"password"	TEXT,
	"email"	TEXT UNIQUE,
	PRIMARY KEY("user_id" AUTOINCREMENT)
);


CREATE TABLE "tasca" (
	"id"	INTEGER NOT NULL,
	"user_id"	INTEGER,
	"task"	TEXT NOT NULL,
	"status_id"	INTEGER,
	"data"	TEXT NOT NULL,
	PRIMARY KEY("id" AUTOINCREMENT),
	FOREIGN KEY("status_id") REFERENCES "status"("id") ON UPDATE cascade
);

CREATE TABLE "status" (
	"id"	INTEGER NOT NULL,
	"state"	TEXT,
	PRIMARY KEY("id")
);

CREATE TABLE "sqlite_sequence" (
	"name"	,
	"seq"	
);