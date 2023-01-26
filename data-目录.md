
```
.
└── metaserver
    └── 1
        ├── main.db
        │   ├── goleveldb_data
        │   │   ├── 000001.log
        │   │   ├── CURRENT
        │   │   ├── LOCK
        │   │   ├── LOG
        │   │   └── MANIFEST-000000
        │   └── LOCK
        ├── snapshots
        │   ├── 2-35072-1674737659542
        │   │   ├── meta.json
        │   │   └── state.bin
        │   ├── 2-43464-1674739346646
        │   │   ├── meta.json
        │   │   └── state.bin
        │   └── 2-51729-1674741009052
        │       ├── meta.json
        │       └── state.bin
        └── store
            ├── 000002.log          // 是 WAL 文件，写入的键值对，都会先写到这个日志文件中；
            ├── 000003.ldb          // 是 SSTable 文件，存储了持久化到磁盘的键值对；
            ├── CURRENT             // 在进行一次 Compaction 后，生成新的版本信息，会将变化写入到 MANIFEST 文件中，
            │                          如果 MANIFEST 太大，下次打开时会重写 MANIFEST 文件，会新增一个 MANIFEST，
            │                          而 CURRENT 则保存了当前使用的 MANIFEST 文件，是为了安全地重写 MANIFEST 文件。
            ├── LOCK                // LOCK 文件是锁文件，一个 LevelDB 数据库同时只允许被一个进程操作，
            │                          一个进程打开一个数据库时，会对这个文件加锁，防止其它进程并发打开这个数据库；
            │                       
            │                       
            ├── LOG                 // LOG 是通用日志文件，在里面打印一些系统运行的信息；
            └── MANIFEST-000000     // 是资源文件，记录了版本信息，LevelDB 有一系列的 ldb 文件，各个文件在不同的 Level，
                                       而资源文件记录了当前各个文件在哪一层，下一个待分配的文件编号是什么等信息；

9 directories, 18 files
```
