```
./metaserver
2784:S 26 Jan 2023 17:29:21.082 # starting metaserver version 0.1.0
2784:S 26 Jan 2023 17:29:21.212 * server listening at 127.0.0.1:11001
2784:S 26 Jan 2023 17:29:21.494 * initial configuration: index=1 servers="[{Suffrage:Voter ID:1 Address:127.0.0.1:9999}]"
2784:F 26 Jan 2023 17:29:21.494 * entering follower state: follower="Node at 127.0.0.1:11001 [Follower]" leader-address= leader-id=
2784:F 26 Jan 2023 17:29:22.592 # heartbeat timeout reached, starting election: last-leader-addr= last-leader-id=
2784:C 26 Jan 2023 17:29:22.592 * entering candidate state: node="Node at 127.0.0.1:11001 [Candidate]" term=6
2784:C 26 Jan 2023 17:29:22.698 * election won: term=6 tally=1
2784:L 26 Jan 2023 17:29:22.698 * entering leader state: leader="Node at 127.0.0.1:11001 [Leader]"
2784:L 26 Jan 2023 17:29:23.495 * logs loaded: ready for commands
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x188 pc=0x550574]

goroutine 14 [running]:
github.com/syndtr/goleveldb/leveldb.(*DB).GetSnapshot(0xc0001ec000?)
	/home/work/.jumbo/lib/go/site/pkg/mod/github.com/syndtr/goleveldb@v1.0.0/leveldb/db.go:900 +0x14
main.snapshot({0x0?, 0x0?})
	/home/work/opdir/wangbin34/uhaha/examples/metaserver/main.go:63 +0x25
github.com/tidwall/uhaha.(*machine).Snapshot(0xc000002000)
	/home/work/opdir/wangbin34/uhaha/uhaha.go:1587 +0x54
github.com/hashicorp/raft.(*Raft).runFSM.func4(0xc0006dd4a0)
	/home/work/.jumbo/lib/go/site/pkg/mod/github.com/hashicorp/raft@v1.3.11/fsm.go:216 +0xfa
github.com/hashicorp/raft.(*Raft).runFSM(0xc0001d0dc0)
	/home/work/.jumbo/lib/go/site/pkg/mod/github.com/hashicorp/raft@v1.3.11/fsm.go:249 +0x34b
github.com/hashicorp/raft.(*raftState).goFunc.func1()
	/home/work/.jumbo/lib/go/site/pkg/mod/github.com/hashicorp/raft@v1.3.11/state.go:146 +0x62
created by github.com/hashicorp/raft.(*raftState).goFunc
	/home/work/.jumbo/lib/go/site/pkg/mod/github.com/hashicorp/raft@v1.3.11/state.go:144 +0x8d
```