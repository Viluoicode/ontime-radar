# Clean Up – dọn sạch hạ tầng

Hai phần:

- **A. Chạy thử trên stack tạm** (`shipment-sla-test`, vùng `us-east-1`): chứng minh template dựng được từ đầu và **xoá
  được sạch**, trong khi hệ thống thật vẫn chạy.
- **B. Xoá hạ tầng thật** (`shipment-sla`, vùng `ap-southeast-1`): **chỉ làm sau khi nộp và được chấm xong.**

> Trạng thái: phần A **đã chạy thật ngày 02/12/2026, ĐẠT** – kết quả ở mục A7. Phần B chưa chạy (chỉ sau khi chấm xong).

## Vì sao stack tạm phải ở vùng khác

Dùng đúng `template.yaml` của hệ thống thật, không sửa. Đặt cùng vùng sẽ đụng hệ thống đang chạy:

| Thứ dùng chung nếu cùng vùng | Hậu quả |
| --- | --- |
| Glue database tên cố định `shipment_sla_lake` | Tạo stack thất bại vì trùng tên |
| Metric `ShipmentSla / Service = shipment-sla` tên cố định | Webhook thử cộng vào số liệu và cảnh báo của hệ thống thật |
| Lịch EventBridge Scheduler tên `ReplayerFunctionEvery15Minutes` (SAM đặt, không có tiền tố stack) | Trùng tên với lịch đang chạy thật |
| Giới hạn Lambda chạy cùng lúc tính theo vùng (lúc chạy thử sáng 02/12 vẫn là 10; quota ap-southeast-1 được nâng lên 1.000 chiều 02/12) | Tranh chỗ với API thật → 503 |

**Vẫn dùng chung toàn tài khoản** (phải lọc đúng tên `shipment-sla-test`): IAM, tên bucket S3, CloudFront.

## A. Chạy thử trên stack tạm

Khoảng 30 phút, phần lớn là chờ CloudFront. Chi phí ước tính dưới 0,05 USD. Chạy trong **một** cửa sổ PowerShell 5.1, từ
thư mục gốc của repo. Ảnh chụp: che số tài khoản AWS (12 số) và domain CloudFront.

### A0. Biến và chốt an toàn

```powershell
$ErrorActionPreference = "Stop"
$env:AWS_PAGER = ""; $env:PYTHONUTF8 = "1"; $env:SAM_CLI_TELEMETRY = "0"
$S = "shipment-sla-test"; $R = "us-east-1"
$work = Join-Path $env:TEMP "ontime-cleanup"; New-Item -ItemType Directory -Force $work | Out-Null

# Mọi bước xoá gọi hàm này trước: sai tên stack hoặc sai vùng thì dừng.
function Assert-Test {
    if ($S -ne "shipment-sla-test" -or $R -ne "us-east-1") { throw "DUNG LAI: khong phai stack tam" }
}
# Lệnh aws lỗi không tự dừng PowerShell → kiểm tra mã thoát.
function Assert-Ok($what) { if ($LASTEXITCODE -ne 0) { throw "Loi o buoc: $what" } }
Assert-Test

$acct = aws sts get-caller-identity --query Account --output text      # không in ra màn hình
```

Trước khi bắt đầu, chụp trạng thái hệ thống thật để so sau cùng:

```powershell
.\tools\daily-check.ps1 -SaveTo docs\evidence       # ảnh / file 1: trước khi thử
```

### A1. Boundary và bucket chứa code (ngoài stack)

Mọi role trong template gắn boundary tên `<stack>-boundary`, nên phải tạo trước. Bản tạm chép từ bản thật, chỉ đổi vùng.

```powershell
$srcArn = "arn:aws:iam::${acct}:policy/shipment-sla-boundary"
$ver = aws iam get-policy --policy-arn $srcArn --query "Policy.DefaultVersionId" --output text; Assert-Ok "get-policy"
$doc = (aws iam get-policy-version --policy-arn $srcArn --version-id $ver --query "PolicyVersion.Document" --output json) -join "`n"
Assert-Ok "get-policy-version"
[IO.File]::WriteAllText("$work\boundary.json", $doc.Replace("ap-southeast-1", $R))     # UTF-8 không BOM
aws iam create-policy --policy-name "$S-boundary" --policy-document "file://$work\boundary.json" --query "Policy.PolicyName" --output text
Assert-Ok "create-policy"

# Bucket riêng thay cho --resolve-s3: lệnh đó tạo thêm stack aws-sam-cli-managed-default ở vùng này và để lại.
$art = "$S-artifacts-" + [guid]::NewGuid().ToString("N").Substring(0, 8)
aws s3 mb "s3://$art" --region $R; Assert-Ok "s3 mb"
```

### A2. Dựng stack

`--config-file` trỏ tới file rỗng để **không đọc `samconfig.toml`** (chứa secret, email và vùng của hệ thống thật).

```powershell
[IO.File]::WriteAllText("$work\sam.toml", "version = 0.1`n")
sam build --config-file "$work\sam.toml" --build-dir "$work\build"; Assert-Ok "sam build"

$secret = [guid]::NewGuid().ToString("N")            # secret dùng 1 lần, không in ra
sam deploy --config-file "$work\sam.toml" --template-file "$work\build\template.yaml" `
    --stack-name $S --region $R --s3-bucket $art --s3-prefix $S `
    --capabilities CAPABILITY_IAM --no-confirm-changeset --no-progressbar `
    --parameter-overrides "WebhookSecret=$secret ReplayState=DISABLED"
Assert-Ok "sam deploy"

aws cloudformation update-termination-protection --enable-termination-protection --stack-name $S --region $R --query "'protection on'" --output text
aws cloudformation list-stack-resources --stack-name $S --region $R --query "length(StackResourceSummaries)" --output text
```

📷 **Ảnh 2:** kết quả `sam deploy` (CREATE_COMPLETE) và số tài nguyên.

### A3. Cho stack có dữ liệu

Stack rỗng xoá rất dễ. Gửi webhook và tải website để cả 2 bucket có file, giống hệ thống thật.

```powershell
$o = @{}
aws cloudformation describe-stacks --stack-name $S --region $R --query "Stacks[0].Outputs" --output json |
    ConvertFrom-Json | ForEach-Object { $_ } | ForEach-Object { $o[$_.OutputKey] = $_.OutputValue }

Invoke-RestMethod "$($o.ApiUrl)/health"
$h = @{ "X-Webhook-Secret" = $secret }
foreach ($f in "sample-webhook-ghn.json", "sample-webhook-ghn-delivered.json", "sample-webhook-ghn.json") {   # file 3 = bản trùng
    (Invoke-WebRequest -UseBasicParsing -Method Post "$($o.ApiUrl)/carriers/ghn/webhook" -Headers $h `
        -ContentType "application/json" -InFile "tools\$f").StatusCode
}
.\tools\deploy-web.ps1 -StackName $S -Region $R

Start-Sleep 15
aws dynamodb scan --table-name $o.TableName --region $R --select COUNT --query "Count" --output text          # chờ đợi: 3
aws s3 ls "s3://$($o.DataBucketName)/events/" --recursive --summarize | Select-Object -Last 2                 # ≥ 1 file
aws s3 ls "s3://$($o.WebBucketName)/" --recursive --summarize | Select-Object -Last 2                          # ≥ 1 file
```

Chờ đợi: `/health` ok, 3 lần `202`, bảng có **3 item** (1 `STATE` + 2 `EVENT`; bản trùng không thêm dòng).

📷 **Ảnh 3:** kết quả trên.

### A4. Thử xoá khi còn bảo vệ (phải bị từ chối)

```powershell
Assert-Test
$ErrorActionPreference = "Continue"
aws cloudformation delete-stack --stack-name $S --region $R      # chờ đợi: ValidationError … TerminationProtection is enabled
"Ma thoat: $LASTEXITCODE (phai khac 0)"
$ErrorActionPreference = "Stop"
aws cloudformation describe-stacks --stack-name $S --region $R --query "Stacks[0].StackStatus" --output text   # vẫn CREATE_COMPLETE
```

📷 **Ảnh 4:** lệnh xoá bị từ chối (lỗi có thể in ARN chứa số tài khoản → che).

### A5. Xoá theo đúng thứ tự

1. **Ngừng ghi:** Replayer đang tắt, chờ hàng đợi về 0 (nếu không, file mới rơi vào bucket vừa làm trống).
2. **Làm trống 2 bucket** (CloudFormation không xoá bucket còn file).
3. Tắt bảo vệ, xoá stack.
4. Xoá thứ nằm **ngoài** stack: boundary, bucket code. Boundary phải xoá **sau** stack vì role còn đang gắn nó.

```powershell
Assert-Test
aws sqs get-queue-attributes --queue-url $o.EventsQueueUrl --region $R `
    --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible --query "Attributes" --output json   # cả 2 = 0

foreach ($b in $o.DataBucketName, $o.WebBucketName) {
    if (-not $b.StartsWith("$S-")) { throw "Bucket la: khong thuoc stack tam" }
    aws s3 rm "s3://$b" --recursive --region $R --only-show-errors; Assert-Ok "s3 rm"
}

aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name $S --region $R --query "'protection off'" --output text
Assert-Ok "protection off"
$t0 = Get-Date
aws cloudformation delete-stack --stack-name $S --region $R; Assert-Ok "delete-stack"
aws cloudformation wait stack-delete-complete --stack-name $S --region $R; Assert-Ok "wait delete"     # CloudFront: khoảng 5–15 phút
"Xoa xong sau {0:mm\:ss}" -f ((Get-Date) - $t0)

aws s3 rb "s3://$art" --force --region $R; Assert-Ok "s3 rb"
aws iam delete-policy --policy-arn "arn:aws:iam::${acct}:policy/$S-boundary"; Assert-Ok "delete-policy"
```

📷 **Ảnh 5:** xoá xong, kèm thời gian.

### A6. Kiểm tra không còn gì

```powershell
function Left($name, $value) { [pscustomobject]@{ "Loai" = $name; "Con lai" = $value } }
$p = "$S-"
@(
    Left "CloudFormation"    (aws cloudformation list-stacks --region $R --query "length(StackSummaries[?StackName=='$S' && StackStatus!='DELETE_COMPLETE'])" --output text)
    Left "Lambda"            (aws lambda list-functions --region $R --query "length(Functions[?starts_with(FunctionName,'$p')])" --output text)
    Left "DynamoDB"          (aws dynamodb list-tables --region $R --query "length(TableNames[?starts_with(@,'$p')])" --output text)
    Left "SQS"               @((aws sqs list-queues --region $R --queue-name-prefix $p --query "QueueUrls[]" --output text) -split "\s+" | Where-Object { $_ -and $_ -ne "None" }).Count
    Left "S3 (toan cau)"     (aws s3api list-buckets --query "length(Buckets[?starts_with(Name,'$p')])" --output text)
    Left "CloudWatch Logs"   (aws logs describe-log-groups --region $R --log-group-name-prefix "/aws/lambda/$p" --query "length(logGroups)" --output text)
    Left "CloudWatch Alarm"  (aws cloudwatch describe-alarms --region $R --alarm-name-prefix $p --query "length(MetricAlarms)" --output text)
    Left "API Gateway"       (aws apigatewayv2 get-apis --region $R --query "length(Items[?Name=='$S'])" --output text)
    Left "Cognito"           (aws cognito-idp list-user-pools --region $R --max-results 60 --query "length(UserPools[?Name=='$S-users'])" --output text)
    Left "Glue"              (aws glue get-databases --region $R --query "length(DatabaseList[?Name=='shipment_sla_lake'])" --output text)
    Left "Athena"            (aws athena list-work-groups --region $R --query "length(WorkGroups[?Name=='$S-wg'])" --output text)
    Left "SNS"               (aws sns list-topics --region $R --query "length(Topics[?contains(TopicArn,'$p')])" --output text)
    Left "Scheduler"         (aws scheduler list-schedules --region $R --query "length(Schedules[?Name=='ReplayerFunctionEvery15Minutes'])" --output text)
    Left "CloudFront (toan cau)" (aws cloudfront list-distributions --query "length(DistributionList.Items[?Comment=='$S dashboard'])" --output text)
    Left "IAM role (toan cau)"   (aws iam list-roles --query "length(Roles[?starts_with(RoleName,'$p')])" --output text)
    Left "IAM policy (toan cau)" (aws iam list-policies --scope Local --query "length(Policies[?starts_with(PolicyName,'$p')])" --output text)
) | Format-Table -AutoSize

# Thứ duy nhất được phép còn: bản sao lưu hệ thống của bảng (xem ghi chú bên dưới)
aws dynamodb list-backups --region $R --backup-type SYSTEM --query "BackupSummaries[?starts_with(TableName,'$p')].[BackupStatus,BackupType]" --output text

Remove-Item $work -Recurse -Force
.\tools\daily-check.ps1 -SaveTo docs\evidence       # hệ thống thật không bị ảnh hưởng: vẫn 11 đạt
```

**Đạt khi:** mọi dòng = **0** (ô trống nghĩa là lệnh lỗi, **không** phải 0); `daily-check` sau cùng vẫn 11 đạt.

📷 **Ảnh 6:** bảng toàn số 0 và `daily-check`.

Ghi chú:

- Bảng bật PITR → khi xoá, DynamoDB tự tạo **1 bản sao lưu hệ thống**, giữ 35 ngày, không tính phí
  ([tài liệu AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html)).
- "CloudWatch Logs" còn > 0: Lambda có thể ghi log trễ và tự tạo lại log group sau khi stack xoá. Xoá bằng
  `aws logs delete-log-group --region $R --log-group-name <tên>` rồi kiểm tra lại.
- Metric CloudWatch không xoá được, tự hết hạn theo thời gian và không tính phí khi không gửi thêm.

### Nếu có lỗi

| Tình huống | Cách xử lý |
| --- | --- |
| `sam deploy` lỗi, stack `ROLLBACK_COMPLETE` | Xem lý do: `aws cloudformation describe-stack-events --stack-name $S --region $R --query "StackEvents[?ResourceStatus=='CREATE_FAILED'].[LogicalResourceId,ResourceStatusReason]" --output text`; sau đó vẫn làm A5 (bỏ bước làm trống bucket nếu chưa có) |
| `DELETE_FAILED` vì bucket còn file | Làm trống lại bucket rồi chạy lại `delete-stack` |
| `delete-policy` báo `DeleteConflict` | Còn role đang gắn boundary → stack chưa xoá xong |
| Cửa sổ PowerShell bị đóng giữa chừng | Chạy lại A0, gán lại `$art` (tìm bằng `aws s3 ls`), nạp lại `$o` ở A3, làm tiếp A5 |

### A7. Kết quả chạy thật

| Bước | Kết quả | Ngày giờ |
| --- | --- | --- |
| A0 hệ thống thật trước khi thử | `daily-check` 11 đạt; `us-east-1` có 0 stack | 02/12 09:29 |
| A1 boundary + bucket code | `shipment-sla-test-boundary` v1, bucket `shipment-sla-test-artifacts-…` | 02/12 ~09:30 |
| A2 dựng stack | `CREATE_COMPLETE` sau **4:57**, **39 tài nguyên**, bật termination protection | 02/12 ~09:37 |
| A3 webhook / item / file | `/health` ok; 3 webhook → 3 × `202`; bảng **3 item** (bản trùng không thêm dòng); `events/` 2 file, web 11 file | 02/12 ~09:38 |
| A4 xoá bị từ chối | `ValidationError … cannot be deleted while TerminationProtection is enabled`, mã thoát 254; stack vẫn `CREATE_COMPLETE` | 02/12 ~09:38 |
| A5 xoá stack (thời gian) | Hàng đợi 0/0; 2 bucket về 0 object; xoá stack xong sau **3:55**; xoá bucket code + boundary | 02/12 ~09:41 |
| A6 còn lại | **16/16 loại = 0**; còn 1 bản sao lưu hệ thống của bảng (`SYSTEM`, `AVAILABLE`, đúng dự kiến); hệ thống thật sau đó vẫn 11 đạt | 02/12 09:46 |

Evidence (`docs/evidence/`, không commit): `cleanup-test-2026-12-02.txt` (toàn bộ log, đã che số tài khoản / domain),
`cleanup-test-2026-12-02-a0-truoc.png` … `-a6-con-lai.png` (7 ảnh), `daily-check-2026-12-02_0929.txt` (trước) và
`_0946.txt` (sau).

Khác với lệnh trong mục A0–A6: khi chạy thật, mỗi bước chạy trong 1 cửa sổ PowerShell riêng để chụp ảnh, và mọi dòng in
ra đều qua bộ lọc che số tài khoản / domain CloudFront / secret. Các lệnh AWS giống hệt.

## B. Xoá hạ tầng thật (chỉ sau khi chấm xong)

Cùng thứ tự như A5, thêm các thứ riêng của hệ thống thật. **Không hoàn tác được** – lưu evidence và số liệu trước.

1. **Lưu lại:** `docs/evidence/`, kết quả Athena cần dùng, Cost Explorer cuối kỳ.
2. **Tắt Replayer:** trong `samconfig.toml` đổi `ReplayState=DISABLED`, `sam build; sam deploy`. Chờ 1 lượt 15 phút qua
   và hàng đợi về 0. Bỏ bước này thì bucket lại có file mới và stack xoá lỗi.
3. **Tắt workflow Deploy** trên GitHub (Actions → Deploy → Disable) để không có lượt nào dựng lại stack.
4. **Làm trống `DataBucket` và `WebBucket`** (lấy tên từ Outputs).
5. **Tắt termination protection**, xoá stack `shipment-sla`, chờ xong.
6. **Xoá stack `github-oidc-deploy`** (chứa OIDC provider, deploy role và boundary) – **sau** bước 5, vì role của
   Lambda đang gắn boundary. Dự án khác trong tài khoản có dùng chung OIDC provider của GitHub thì phải giữ provider.
7. **Bucket code của SAM** (`aws-sam-cli-managed-default`): ngày 01/12/2026 chỉ có thư mục `shipment-sla/`. Kiểm tra lại,
   nếu vẫn vậy thì xoá mọi phiên bản object rồi xoá stack này.
8. **GitHub:** xoá environment `production` và secret `AWS_DEPLOY_ROLE_ARN`.
9. Kiểm tra lại như A6 với tiền tố `shipment-sla-` ở `ap-southeast-1`; xem Cost Explorer sau 1–2 ngày.

**Không đụng tới** (của dự án khác trong cùng tài khoản): `Logistics-Network`, `Logistics-Ecr`, `CDKToolkit`,
CloudFront `Job Market Radar`, các lịch Scheduler `job-market-radar-*`.
