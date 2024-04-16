config set stop-writes-on-bgsave-error no (error snapshot)

check memory job : memory usage key_name
run job: lpop key_name
count total job on queue: 
	count(Redis::lrange('queues:'. queuename, 0, -1));
	zcard laravel_database_queues:queuename
	zcard laravel_database_queues:queuename:reserved

optimize redis : https://aws.amazon.com/vi/blogs/database/optimize-application-memory-usage-on-amazon-elasticache-for-redis-and-amazon-memorydb-for-redis/