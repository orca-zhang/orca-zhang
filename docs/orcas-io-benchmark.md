# OrcaS object I/O benchmarks

## SDK write, read and delete / SDK 读写删

Measured December 2, 2026 at [OrcaS v0.2.2](https://github.com/orcastor/orcas/tree/834b519de87a219fb303f8198d97029bdc5a6e11). Windows 10 Pro 22H2 (build 19045), Xeon E5-2696 v4 (22 cores / 44 threads), 256 GiB RAM, ZHITAI TiPlus7100 NVMe SSD on NTFS, Go 1.27.3 `windows/amd64`. `-cpu=4` sets GOMAXPROCS to four. The SDK allows up to 16 workers.

Each case used a fresh temporary bucket. Generated objects had distinct deterministic content, with roughly half seeded random bytes and half zeros. Deduplication was disabled. The benchmark timed local `SDK.Upload`, `SDK.Download` to the same SSD and one `LocalHandler.DeleteBatch` call per batch. It verified the encoding flags, SHA-256 of every downloaded file and that the object listing was empty after deletion. Source file generation and verification ran outside the timers.

下表为五轮中位数，4 KiB 以文件数计吞吐，64 MiB 以原始数据量计吞吐。读回紧跟写入，使用正常操作系统缓存。批删统计整个 `DeleteBatch` 返回的耗时。打包区域在碎片整理时回收，独立数据块的删除计入默认 5 秒等待。

| Objects per batch / 每批对象 | Mode / 模式 | Write / 写 | Read / 读 | Delete batch / 批删 |
| --- | --- | ---: | ---: | ---: |
| 200 × 4 KiB | Plain | 768.96 files/s | 1,441.89 files/s | 10.52 ms |
| 200 × 4 KiB | Snappy | 177.80 files/s | 1,406.49 files/s | 10.11 ms |
| 200 × 4 KiB | AES-256 | 791.95 files/s | 1,313.65 files/s | 10.52 ms |
| 200 × 4 KiB | Snappy + AES-256 | — | Readback failed in 5/5 runs | — |
| 2 × 64 MiB | Plain | 190.37 MiB/s | 757.55 MiB/s | 5.026 s |
| 2 × 64 MiB | Snappy | 184.11 MiB/s | 554.92 MiB/s | 5.021 s |
| 2 × 64 MiB | AES-256 | 131.38 MiB/s | 611.81 MiB/s | 5.023 s |
| 2 × 64 MiB | Snappy + AES-256 | 141.48 MiB/s | 473.68 MiB/s | 5.023 s |

All 35 timed rows passed the I/O and content checks before logging. Five small-file Snappy + AES-256 runs failed during readback with `cipher: message authentication failed`. Windows also reported five temporary-directory cleanup errors after successful timed I/O. The batch deletes for unpacked files include the release's five-second data-file deletion delay.

## Local SDK fix validation

The SDK encodes and stores each chunk in `listener.OnData`. In v0.2.2, `listener.OnFinish` writes the final compression buffer again and adds its encoded length to `DataInfo.Size`. For packed objects, the extra length makes the read include bytes outside the object's ciphertext, so AES-GCM rejects it. The fix removes the duplicate write and adds a regression test for two adjacent packed objects. It applies to new uploads. Objects written before the fix require separate validation. [v0.2.3 release](https://github.com/orcastor/orcas/releases/tag/v0.2.3).

SDK 在 `listener.OnData` 已逐块编码并写入数据。v0.2.2 在上传收尾时又写入最后一块压缩缓冲区，导致打包对象的 `DataInfo.Size` 偏大，读回超出密文边界，AES-GCM 因此拒绝认证。v0.2.3 删除重复写入，并验证同一包内相邻的两个对象都能正确读回。旧对象需单独核验。[v0.2.3 发布说明](https://github.com/orcastor/orcas/releases/tag/v0.2.3)。

A complete rerun on the same machine passed all **40 rounds**, including **1,000** Snappy + AES-256 4 KiB objects, each checked with SHA-256. The parent process successfully removed the scratch directory after Go exited. The five-run medians below were measured at the fix commit shipped in v0.2.3. [Tested commit](https://github.com/orcastor/orcas/commit/b7cc1224ba70b766a5c497f39f65148a5ae2d433).

同一台机器完整复测 **40 轮**全部通过，其中 4 KiB 压缩加密组共 **1,000 个对象**，逐个通过 SHA-256 校验。Go 退出后，外层进程完成临时目录清理。下表为 v0.2.3 所含修复提交的五轮中位数。[实测提交](https://github.com/orcastor/orcas/commit/b7cc1224ba70b766a5c497f39f65148a5ae2d433)。

| Objects per batch / 每批对象 | Mode / 模式 | Write / 写 | Read / 读 | Delete batch / 批删 |
| --- | --- | ---: | ---: | ---: |
| 200 × 4 KiB | Plain | 691.85 files/s | 1424.15 files/s | 10.58 ms |
| 200 × 4 KiB | Snappy | 698.84 files/s | 1258.66 files/s | 13.01 ms |
| 200 × 4 KiB | AES-256 | 690.82 files/s | 1353.39 files/s | 11.00 ms |
| 200 × 4 KiB | Snappy + AES-256 | 699.94 files/s | 1346.50 files/s | 11.05 ms |
| 2 × 64 MiB | Plain | 180.06 MiB/s | 840.24 MiB/s | 5.029 s |
| 2 × 64 MiB | Snappy | 173.48 MiB/s | 582.68 MiB/s | 5.018 s |
| 2 × 64 MiB | AES-256 | 134.04 MiB/s | 597.09 MiB/s | 5.028 s |
| 2 × 64 MiB | Snappy + AES-256 | 148.19 MiB/s | 505.62 MiB/s | 5.018 s |

## Historical VFS write benchmark / 历史 VFS 写入基准

The November 14, 2025 report used Apple M4 Pro on macOS (arm64). It timed the VFS `RandomAccessor` write and close path on synthetic data.

| Workload / 负载 | Encoding / 模式 | Write throughput / 写入吞吐 |
| --- | --- | ---: |
| 200 buffered writes × 4 KiB | Plain | 115,645.91 writes/s (451.74 MiB/s) |
| 1 × 100 MiB | Plain | 4,406.93 MiB/s (4.30 GiB/s) |
| 1 × 100 MiB | Snappy + AES-256 | 3,057.01 MiB/s (2.99 GiB/s) |

The 4 KiB case is a series of writes into one VFS object. The 100 MiB figures come from the report's scenario table. The test computes the throughput unit using 1,024² bytes. [VFS report](https://github.com/orcastor/orcas/blob/master/vfs/PERFORMANCE_OPTIMIZATION_FINAL.zh.md).

2025 年 11 月 14 日的 M4 Pro / macOS 报告计时覆盖本地 VFS `RandomAccessor` 写入和关闭。4 KiB 场景是在同一个文件中执行 200 次写入，100 MiB 数据采用原报告场景表的结果。

## Reproduction / 复现

In an isolated checkout of OrcaS v0.2.3 or v0.2.2, place the test below at `sdk/profile_io_bench_test.go`. From the repository root, run the following in PowerShell with Python 3 and Go available. Background statistics flushing can reopen SQLite after the connection pool closes. The launcher waits for the Go process to exit before removing its temporary directory. On v0.2.2, the five small-file Snappy + AES-256 rounds are expected to fail.

在独立检出目录中运行。外层进程等待 Go 退出、SQLite 文件句柄关闭后，再删除临时目录。v0.2.2 会在五轮 4 KiB 压缩加密测试中返回读回认证错误。

```powershell
@'
import os
import subprocess
import tempfile

with tempfile.TemporaryDirectory(prefix="orcas-io-") as scratch:
    env = dict(os.environ, ORCAS_ADMIN_PASSWORD="orcas", ORCAS_BENCH_SCRATCH=scratch)
    with open("orcas-sdk-io.log", "w", encoding="utf-8") as log:
        result = subprocess.run(
            ["go", "test", "-mod=readonly", "-run", "^TestProfileOrcaSObjectIO$",
             "-count=1", "-cpu=4", "-v", "-timeout", "4m", "./sdk"],
            env=env, stdout=log, stderr=subprocess.STDOUT)
raise SystemExit(result.returncode)
'@ | python -
Select-String -Path orcas-sdk-io.log -Pattern 'PROFILE_IO,|^--- FAIL:'
```

`PROFILE_IO` rows log the workload, mode, round, object count, write/read/delete nanoseconds, and the sum of encoded sizes in the object metadata. Divide batch size by median elapsed time to compute throughput.

<details>
<summary>Benchmark test source / 基准测试代码</summary>

```go
package sdk

import (
	"bytes"
	"crypto/sha256"
	"fmt"
	"math/rand"
	"os"
	"path/filepath"
	"testing"
	"time"

	"github.com/orcastor/orcas/core"
)

func TestProfileOrcaSObjectIO(t *testing.T) {
	modes := []struct {
		name                    string
		compression, encryption uint32
	}{
		{"plain", 0, 0},
		{"snappy", core.DATA_CMPR_SNAPPY, 0},
		{"aes256", 0, core.DATA_ENDEC_AES256},
		{"snappy-aes256", core.DATA_CMPR_SNAPPY, core.DATA_ENDEC_AES256},
	}
	for _, work := range []struct {
		name        string
		size, count int
	}{
		{"4KiB", 4 << 10, 200},
		{"64MiB", 64 << 20, 2},
	} {
		for round := range 5 {
			for i := range modes {
				mode := modes[(round+i)%len(modes)]
				t.Run(fmt.Sprintf("%s/%s/%d", work.name, mode.name, round+1), func(t *testing.T) {
					must := func(err error) {
						t.Helper()
						if err != nil {
							t.Fatal(err)
						}
					}
				scratch := os.Getenv("ORCAS_BENCH_SCRATCH")
				if scratch == "" {
					t.Fatal("set ORCAS_BENCH_SCRATCH to a parent-owned temporary directory")
				}
				// ponytail: the parent removes scratch after exit, when SQLite handles are closed.
				root, err := os.MkdirTemp(scratch, "orcas-io-case-")
				must(err)
					store, input, output := filepath.Join(root, "store"), filepath.Join(root, "input"), filepath.Join(root, "output")
					must(os.Mkdir(store, 0700))
					must(os.Mkdir(input, 0700))
					must(core.InitDB(store, ""))
					t.Cleanup(func() { core.GetDBPool().Close() })
					client := New(core.NewLocalHandler(store, store))
					t.Cleanup(client.Close)
					cfg := core.Config{UserName: "orcas", Password: "orcas", RefLevel: OFF, WorkersN: 16,
						CmprWay: mode.compression, CmprQlty: 1, EndecWay: mode.encryption,
						EndecKey: "orcas synthetic benchmark key only"}
					ctx, _, _, err := client.Login(cfg)
					must(err)
					bucket := core.NewID()
					must(core.InitBucketDB(store, bucket))
					admin := core.NewLocalAdmin(store, store)
					t.Cleanup(admin.Close)
					must(admin.PutBkt(ctx, []*core.BucketInfo{{ID: bucket, Name: "profile-io", Type: 1, Quota: -1}}))
					checksums := make(map[string][sha256.Size]byte, work.count)
					payload := make([]byte, work.size)
					for j := range work.count {
						rng := rand.New(rand.NewSource(int64(j + 827)))
						for offset := 0; offset < len(payload); offset += 4096 {
							_, err := rng.Read(payload[offset : offset+2048])
							must(err)
						}
						copy(payload, "orcas synthetic benchmark payload")
						name := fmt.Sprintf("object-%04d.bin", j)
						checksums[name] = sha256.Sum256(payload)
						must(os.WriteFile(filepath.Join(input, name), payload, 0600))
					}

					start := time.Now()
					must(client.Upload(ctx, bucket, bucket, input))
					write := time.Since(start)

					parent, err := client.Path2ID(ctx, bucket, bucket, "input")
					must(err)
					objects, _, _, err := client.H().List(ctx, bucket, parent, core.ListOptions{Count: 1000})
					must(err)
					if len(objects) != work.count {
						t.Fatalf("uploaded %d files; expected %d", len(objects), work.count)
					}
					ids := make([]int64, 0, len(objects))
					var encoded int64
					for _, object := range objects {
						ids = append(ids, object.ID)
						info, err := client.H().GetDataInfo(ctx, bucket, object.DataID)
						must(err)
						if info == nil || info.Kind&core.DATA_CMPR_MASK != mode.compression ||
							info.Kind&core.DATA_ENDEC_MASK != mode.encryption {
							t.Fatalf("wrong storage format for %s: %+v", object.Name, info)
						}
						encoded += info.Size
					}

					start = time.Now()
					must(client.Download(ctx, bucket, parent, output))
					read := time.Since(start)
					for name, want := range checksums {
						actual, err := os.ReadFile(filepath.Join(output, "input", name))
						must(err)
						sum := sha256.Sum256(actual)
						if !bytes.Equal(sum[:], want[:]) {
							t.Fatalf("SHA-256 mismatch for %s", name)
						}
					}

					start = time.Now()
					failures := client.H().(*core.LocalHandler).DeleteBatch(ctx, bucket, ids)
					del := time.Since(start)
					if len(failures) != 0 {
						t.Fatalf("DeleteBatch failed: %v", failures)
					}
					remaining, _, _, err := client.H().List(ctx, bucket, parent, core.ListOptions{Count: 1000})
					must(err)
					if len(remaining) != 0 {
						t.Fatalf("%d objects remain after DeleteBatch", len(remaining))
					}
					t.Logf("PROFILE_IO,%s,%s,%d,%d,%d,%d,%d,%d",
						work.name, mode.name, round+1, work.count, write.Nanoseconds(), read.Nanoseconds(), del.Nanoseconds(), encoded)
				})
			}
		}
	}
}
```

</details>
