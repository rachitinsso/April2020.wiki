S3 : It is object storage. It allows you to upload file and stored in Buckets.

* Universal Namespace.
* if file upload is successful then it gives Http 200 code.
* S3 is object based and it consists of : 
  a) Key - Name of object
  b) Value
  c) Version ID
  d) Metadata
  e) Sub resource
     Access contol list
     torrent

How does consistency work for S3?
* Read after Write consistency for PUTS of new objects.
* Eventual consistency for overwriting PUTS and DELETES.

Availability : 99.9% avail
Durability : 99.11*9s


