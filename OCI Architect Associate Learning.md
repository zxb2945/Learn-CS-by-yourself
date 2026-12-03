# OCI Architect Associate Learning

1. Compute: Bare Metal, Dedicated Virtual Hosts, VM, Container Engine, Functions

2. Storage: Block Volume(SSD), Local NVMe(SSD based temporary storage), File Storage(NFS, SMB), Object Storage(Unstructured), Archive Storage

3. Networking: Virtual Cloud Network(VCN), DRG(A virtual router，用于VCN与其他端点的直连), IPSec VPN和FastConnect(Private, dedicated connectivity)用于连接on-premises network，通过Service Gateway去访问OCI的公共服务如Object Storage，也有Network Security Group, Load Balancer

4. IAM: 用Policies定义Groups去访问Compartment的规则，Instance Principals, Authentication

5. Database Services: VM DB Systems, Bare Metal DB Systems, RAC(Managed High Availability), Exadata DB Systems, Autonomous Shared, Autonomous Dedicated.

=>OCI以上五大部分是最核心的服务，可见Database对于OCI的特殊



[OCI Foundations Associate](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-foundations-associate-2025-/150679)

[OCI Architect Associate](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-architect-associate-2025-/152367)  必考

[OCI Networking Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-networking-professional-2025-/153027)  

[OCI Architect Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-architect-professional-2025-/151802) 进阶补全

[OCI Developer Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-developer-professional-2025-/153341) 

[Oracle Data Platform Foundations Associate](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oracle-data-platform-foundations-associate-2025-/154414) 

[Oracle Cloud Database Service Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oracle-cloud-database-service-professional-2025-/153955)  补充看看

[Oracle Autonomous Database Cloud Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oracle-autonomous-database-cloud-professional-2025-/153823)

[OCI Migration Architect Professional](https://mylearn.oracle.com/ou/learning-path/become-an-oci-migration-architect-professional-2025/148010)

[OCI AI Foundations Associate](https://mylearn.oracle.com/ou/learning-path/japanese-become-a-oci-ai-foundations-associate-2025-/153174) 认真看看

[OCI Generative AI Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-generative-ai-professional-2025-/153868) 认真看看



2026再整理：

[OCI Architect Associate](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-architect-associate-2026-/164999)

[OCI Architect Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-architect-professional-2026-/163169)

[OCI AI Foundations Associate](https://mylearn.oracle.com/ou/learning-path/become-an-oci-ai-foundations-associate/163544) Completed

[Oracle Agentic AI Foundations Associate](https://mylearn.oracle.com/ou/learning-path/become-an-oracle-agentic-ai-foundations-associate-2026/163239) Completed

[OCI Enterprise AI Professional](https://mylearn.oracle.com/ou/learning-path/become-an-oci-enterprise-ai-professional-2026/163234) 

[OCI Data Science Professional](https://mylearn.oracle.com/ou/learning-path/become-an-oci-data-science-professional/162289)

[Oracle AI Agent Studio for Fusion Applications Foundations Associate](https://mylearn.oracle.com/ou/learning-path/oracle-ai-agent-studio-for-fusion-applications-foundations-associate-training-and-certification/151552)



[Codex Foundations](https://mylearn.oracle.com/ou/learning-path/codex-foundations/166599)

[Agentic Engineering with Codex](https://mylearn.oracle.com/ou/learning-path/agentic-engineering-with-codex/166692)

# [OCI Architect Associate](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-architect-associate-2025-/152367) 



## IAM 20260308

アーキテクチャ 20260307

**物理的側面**：Region => AD => Fault Domains

​	在一个AD有3个Fault Domains，各自有独立的机架，交换机

​	日本有 东京大阪两个Region，均是单一AD的Region

**論理的側面**：Tenancy=>Root Compartment=>Compartment

​	Compartment 隔离控制对一个资源群的访问



IAM：認証（Authentication）と認可（Authorization）

> Tenancy与Users可以理解为 “公司/账户” 和 “员工账号” 的关系

=>Microsoft Active Directory 可以成为OCI 的 IdP，但在使用 AD Bridge 时，AD 本身并不是 IdP，而只是作为用户目录源被同步到 OCI。即AD Bridge 的作用是同步用户，而不是认证。

**Defaultドメイン**の管理ユーザーは、テナンシの最初のIAMユーザーであり、自動的にAdministrators Groupに属します。

```
Tenancy
   ├─ Compartments
   │     ├─ Dev
   │     └─ Prod
   │
   ├─ Policies
   │
   └─ Identity Domains
         ├─ Users
         ├─ Groups
         └─ IdP
```

> Identity Domain可以理解为 OCI IAM 的一个逻辑隔离区域，每个 Domain 都有自己的用户、组、应用和登录策略。

=>比如，Group层级不好去控制类似MFA设置什么的，需要Identity Domains等级去控制

=>OCI中Identity Domains负责 Authentication，而Policies负责Authorization，因此Policies是属于Tenancy层级的。Policy 引用 Identity Domain 里的 Group，但不属于 Domain，去控制Compartments中的资源

=>在 OCI 中，Compartment 可以最多嵌套六层(包括 root，也就是 Tenancy）)。Policy 可以在 Tenancy 或某个特定的 Compartment 中创建，并用于授予访问该 Compartment 及其子 Compartment 中资源的权限。

```shell
#OCI Policy基本结构
Allow group <group-name> to <verb> <resource-type> in <location>
#例1
Allow group NetworkAdmins to manage virtual-network-family in compartment Network
#例2：添加条件限制 => 只允许从特定 IP 访问
Allow group Admins to manage all-resources in tenancy where request.networkSource.name = 'CorpNetwork'
```



**ネットワーク・ソース**

> Network Source 是 OCI IAM 中用于限制请求来源网络（IP / CIDR / VCN）的安全对象，通常配合 Policy 的 `where` 条件使用。如：
>
> 1. 创建一个：Network Source: OfficeNetwork，包含特定IP：203.0.113.10，203.0.113.0/24
>
> 2. 然后Policy：
>
>    ```
>    Allow group Administrators to manage all-resources in tenancy
>    where request.networkSource.name='OfficeNetwork'
>    ```



**動的グループ**

> Dynamic Group = 给“机器 / 实例”用的 Group。而普通 Group 是给 用户（User） 用的。

=>OCI Dynamic Group + Policy 的组合，在功能上相当于 AWS IAM Role。

> ```
>             OCI IAM
>                   │
>         ┌─────────┼─────────┐
>         │         │         │
>        User     Instance   Service
>      （用户）   （实例）    （云服务）
>         │         │         │
>       Group   Dynamic Group Service Principal
>         │         │         │
>         └─────────┴─────────┘
>                  │
>                Policy
>                  │
>               Resource
> ```

=>还不知道Service Principal怎么搞

> 1. 创建 Dynamic Group，取名为WebServers
>
>    ```
>    ALL {instance.compartment.id='ocid1.compartment.oc1..aaaa'}
>    ```
>
> 2. 写Policy
>
>    ```
>    Allow dynamic-group WebServers to read buckets in compartment Storage
>    ```
>
> WebServers 里的 实例 可以读取 Storage compartment 的 Object Storage。





## ネットワーキング 20260309

仮想クラウド・ネットワーク：Virtual Cloud Network



CIDRブロック・プレフィックス

サブネット

ルート表

インターネット・ゲートウェイ

> 让 VCN 中的实例 直接与互联网双向通信。

=>Internet Gateway可以理解为一个VCN的“边界路由器”。公网里的instance不是光有一个Public IP就能被外部网络访问到的，必须配这个边界路由器。

NATゲートウェイ

> 允许 Private Subnet 的实例访问互联网，但互联网无法访问它们。

サービス・ゲートウェイ



トラフィックを制御する二つの仮想ファイアウォール機能：

SL：セキュリティ・リスト（サブネットに関連付ける）

NSG：ネットワーク・セキュリティ・グループ（VNICに関連付ける）

SLとNSGの両方を同時に使用した場合、いずれかのルールがトラフィックを許可していれば、許可されます。

SL中写Ingress Rule时有选项：

​	Stateful：允许请求就自动允许返回流量  
​	Stateless：请求和返回流量都必须单独写规则

>  SL 控子网，NSG 控资源；一个管“网络”，一个管“业务”
>
>  NSG = Stateful（有状态）， Security List（SL）= Stateless（无状态）



IP管理：VNIC,Private/Public IPアドレス

各VNICはサブネットに常駐します。

Bring Your Own IP Address(BYOIP)

予約済パブリックIP：インスタンスの存続期間を超えて存在します。

パブリックIPプール

> BYOIP：把你自己公司的公网IP带到OCI使用
>
> Public IP Pool：用于管理和分配公网IP的地址池，可以是OCI提供的，也可以是BYOIP导入的。
>
> Reserved Public IP：从IP池里拿出来固定分配给资源的IP

=>DHCP 只负责分配 Private IP，与 Public IP Pool 没有关系



接続：ローカルピアリング、リモートVCNヒアリング、トランジット・ルーティング

> Transit Routing：让一个VCN充当中转路由，连接多个网络。

> DRG（Dynamic Routing Gateway）：连接 VCN 和 外部网络  
> LPG（Local Peering Gateway）：连接同一个 Region 里的两个 VCN

VCN接続性：Site-to-Site VPN, FastConnect

動的ルーティング・ゲートウェイ（DRG）の機能拡張：トランジット・ハブ(Transit Hub), ECMPサポート

BGPの基本



**ロード・バランサ**：Load Balancer

OCIフレキシブル・ロード・バランサ：Flex Load Balancer

FLB: TCP/HTTP/HTTPS  OCIリリースからある機能

NLB:TCP/UDP/ICMP　2021/3リリースの新サービス

=>FLB历史要比NLB老啊，一般说LB还是指FLB

=>LB还可以分给Public和Private

ポリシーとヘルス・チェック：Health Check

ロード・バランシング・ポリシー：ラウンドロビン、IPハッシュ、最小接続

> FLB（Flexible Load Balancer）：支持 L4 / L7，支持多种负载均衡策略，功能丰富（L7应用层）
> NLB（Network Load Balancer）：主要是 L3 / L4 转发，策略更简单，性能优先（L3/L4网络层）



DNSサービス



## コンピューター 20260310

Bare Metal, VM, Dedicated VM Hosts(DVH)

シェイプ => VM.Standard.E4.Flex 一类的

イメージ =>  Bring Your Own Image

> Shape → 硬件规格，Image → 操作系统 / 软件模板

> プリエンプティブル・インスタンス（Preemptible Instance） 是云计算中的一种 低价格但可随时被回收（中断）的计算实例。
>
> 容量予約（Capacity Reservation） 是一种机制，用来 提前预留计算资源容量，确保在需要创建实例时一定有资源可用。
>
> 専用仮想マシン・ホスト（Dedicated VM Host） 指的是一种 专用物理服务器，该服务器只供 一个租户（tenant）使用，不会与其他客户共享。

=>**OCI OCPU / vCPU 总结**

> 1. OCPU 定义
>    - 1 OCPU = 1 个物理核心（physical core）
>    - 原始物理核心本来一次只能执行 1 个线程，但利用 Intel/AMD 超线程技术 (Hyper-Threading)，每个核心可以同时处理 2 个线程
> 2. vCPU 定义
>    - vCPU = OS 可调度的 CPU
>    - 每个 vCPU 对应物理核心的一个线程
>    - OS 调度 vCPU 时，就像调度普通 CPU 一样
> 3. OCPU 与 vCPU 关系
>    - **1 OCPU → 1 核 → 2 线程 → 2 vCPU**
>    - 例如：4 OCPU VM → 4 核 → 8 vCPU
> 4. 在 OCI 选 Shape 时
>    - 显示的是 OCPU 数量
>    - OS 和应用看到的是 vCPU 数量
> 5. 应用角度理解
>    - 数据库 / 多线程应用可以利用多个 vCPU 并行执行
>    - 单线程应用最多占用 1 个 vCPU

=>均在创建instance的扩张机能选项里

> バースト可能インスタンス（Burstable Instance） 指的是一种 平时使用较低 CPU，但在短时间内可以“突发”使用更多 CPU 的虚拟机实例类型。它的设计目标是：降低成本，同时在需要时提供额外性能。
>

> インスタンス構成（Instance Configuration） / インスタンス・プール（Instance Pool） / 自動スケーリング（Autoscaling） 是一组经常一起使用的 Compute 自动扩展机制。可以理解为 模板 → 实例集合 → 自动扩容/缩容 的关系。
>
> 具体流程：
>
> 1. 创建 Instance Configuration（模板）：保存 创建 VM 的模板配置，当你需要批量创建实例时，就可以使用这个模板。
>
> 2. 创建 Instance Pool（实例组）：Instance Pool 会根据 Instance Configuration 创建多个 VM
>
> 3. 配置 Autoscaling（自动扩容）：Autoscaling 可以根据 监控指标 自动调整 Instance Pool 的实例数量。

> 垂直スケーリング是云计算中一种扩展方式，意思是：提升单个实例（VM）的资源能力，例如增加 CPU 或内存，而不是增加机器数量。在 OCI中，垂直扩展通常通过 修改实例的 Shape 或资源配置 来实现。

> Oracleクラウド・エージェント（Oracle Cloud Agent） 是运行在 VM 内部的一个 轻量级管理代理程序（agent），用于让OCI能够 管理、监控和自动化操作 Compute 实例。
>
> OS管理ハブ（OS Management Hub） 是 OCI中的一个服务，用于 集中管理云中实例的操作系统更新、补丁和软件包。它通过实例中的 Oracle Cloud Agent 插件来执行操作。

=>**tenant** 指的是 使用云服务的组织或客户, **tenancy** 指的是 该 tenant 在云平台中的逻辑隔离环境。

> Agent 的 Plugin「実行コマンド（Run Command）」 是 Oracle Cloud Agent 提供的一个功能插件，用来 远程在实例内部执行脚本或 Linux 命令，而不需要 SSH 登录。
>
> インスタンス・コンソール接続（Instance Console Connection） 是一种 直接访问 VM 控制台的方式，类似于物理服务器的 Serial Console。

=>Console Connection不依赖实例自己的网络（VCN / IP / SSH）, 但它 仍然通过 OCI 的基础设施网络访问。

=>所以Console Connection一般用来trouble shooting，一般登录仍旧是使用SSH

在 OCI 里确实有一种 安全防护增强的实例，目的是 防止篡改、恶意访问和底层固件攻击，通常称作 Shielded VM / Shielded Instance。

機密コンピューティング（Confidential Computing） 是 OCI 提供的一类 针对数据安全和隐私的增强型实例，它属于 Shielded / Confidential VM 的进阶版本，普通 VM 保护数据在 静态状态（存储卷） 和 传输中，Confidential Computing 还保护 内存中运行的数据，防止被云内部管理员或攻击者读取。

インフラストラクチャ・メンテナンス（Infrastructure Maintenance） 指的是 OCI 官方对底层硬件、网络、存储、Hypervisor 等进行定期或紧急维护的操作，目的是保证云环境稳定、安全和性能。Live Migration（实时迁移）对于支持实时迁移的 VM（大部分标准 VM），OCI 会把实例从维护中的宿主机迁移到健康宿主机。实例几乎无停机，用户感受不到。

=>还有 reboot Migration，Mannual Migration，共3种

## ストレージ 20260318

**オブジェクト・ストレージ 20260312**

=> OCI Object Storage ≈ AWS S3

```
Namespace    每个 Tenancy 只能有一个 Namespace，Namespace = 租户的 Object Storage 总空间
   └─ Bucket   Bucket 是存放 Object 的容器，类似 文件夹
        └─ Object   Object 就是实际存储的文件
```

> OCI Object Storage 的3种 Tier：OCI Object Storage 的 Tier，Infrequent Access，Archive
>
> マルチパート・アップロード（Multipart Upload） 是一种 把大文件分成多个部分并行上传的机制。
>
> 自動階層化(Auto-tiering) = 根据使用频率自动调整存储层级，节约成本
>
> ライフサイクル管理（Lifecycle Management）= 自动管理对象的存储和删除策略
>
> プリケーション（Replication）= 把对象自动复制到其他Region/Availability Domain，防止数据丢失
>
> バージョニング = 同一个对象保留多个历史版本
>
> 保持（Retention）ルール 是指 为对象设置最短保留期限，在此期间对象不能被删除或覆盖 的策略。
>
> オブジェクトのコピー（Object Copy） 是指 将一个对象复制到同一 Bucket、另一个 Bucket，甚至跨 Region 的目标 Bucket，用于 备份、迁移或数据共享。
>
> ロギング（Logging） 是指 对 Bucket 中的对象访问操作（PUT、GET、DELETE 等）进行记录和跟踪 的功能，用于安全审计、访问分析或合规管理。
>
> アクセス認証の管理（Access Authentication Management） 是指 管理谁可以访问对象、以什么方式访问，以及如何验证身份。它是 安全控制的第一道防线。



**ブロック・ストレージ 20260312**

> ブロック・ストレージ（**Block Storage**） 是一种 基于块（block）的持久化存储服务，类似传统服务器的硬盘（HDD/SSD），可挂载到 OCI 的 Compute 实例（虚拟机） 使用。
>
> - Block Storage = 块存储这个概念（硬盘存储类型）
> - Block Volume Service = OCI 提供的具体服务，你通过它创建和管理块存储卷
>
> 所以 你要用块存储，一定要通过 Block Volume Service 来实现。
>
> ブート・ボリューム（**Boot Volume**） 是指 用于启动 Compute 实例的块存储卷，类似虚拟机的系统盘（OS Disk）。它包含操作系统以及实例启动所需的系统文件。
>
> =>Boot Volume 并不是你手动单独创建的，而是 在创建实例（Compute Instance）时自动生成的块存储卷。
>
> =>但Boot Volume也是跟Block Storage一样网络连接的，而不是在同一台物理机上。2026.9.3
>
> 動的パフォーマンス・スケーリング（Dynamic Performance Scaling） 是 OCI Block Volume（块存储） 的一个性能功能，用来 根据负载自动调整存储性能（IOPS / Throughput）
>
>  OCI Block Volume 的一个成本优化功能：デタッチ済ボリューム自動チューニング（Detached Volume Auto-tuning）。它的作用是 当卷没有挂载到实例时自动降低性能等级，从而减少费用。

20260317:

> OCI 通过 Backup Policy 为 Block Volume 设置自动备份计划，可以定义备份频率、保留时间以及跨 Region 复制，实现自动化数据保护
>
> Volume のクローン（Volume Clone） 指的是：把一个现有的 Block Volume 复制成一个新的 Volume，并且数据完全相同。
>
> Backup 和 Clone 的区别：
>
> |                | Backup         | Clone         |
> | -------------- | -------------- | ------------- |
> | 速度           | 慢             | 很快          |
> | 存储位置       | Object Storage | Block Storage |
> | 是否可直接使用 | 不可以         | 可以          |
> | 是否跨 Region  | 可以           | 不可以        |
> | 主要用途       | 灾备           | 快速复制      |
>
> クロス・リージョン・ボリューム・レプリケーション 是在OCI 中 持续将 Volume 数据复制到另一个 Region 用于快速灾备，而 Backup 是 定期把 Volume 数据保存到 OCI Object Storage 用于长期数据保护，需要 restore 才能使用。
>
> ボリューム・グループ（Volume Group） 指的是：把多个 Block Volume 组合成一个逻辑组，以便对它们进行统一的备份或恢复。
>
> Cross-AD Replication = 同一 Region 内，不同 AD 之间的 Volume 复制，用于提高高可用性。
>
> =>Block Volume 在 Availability Domain 内部默认已经做了多副本冗余（跨 Fault Domain 的复制），因此用户不需要配置 Cross-AD replication；而 Cross-Region Replication 是用户可以在 Console 中 主动开启的复制功能。

**ファイル・ストレージ 20260318**

> ファイル・ストレージ是一个基于 NFS 的托管共享文件系统，支持多个计算实例同时访问同一数据。
>
> ```
>             Mount Target（一个就够）
>                  10.0.0.6
>                      │
>      ┌───────────────┼───────────────┐
>      │               │               │
> Export A        Export B        Export C
>      │               │               │
> FS1              FS2              FS3
> ```
>
> Mount Target 是位于 VCN 子网中的 NFS 访问入口，可以被多个文件系统共享，每个文件系统通过创建 Export 来暴露访问路径。Mount Target 是“门”，**Export 是“门禁规则”，决定谁能进、怎么进。**=>算是在IAM，SL/NSG之外加了层Security
>
> Snapshot 是某一时间点的数据只读备份，用于数据保护和恢复；而 Clone 是基于现有数据创建的可读写副本，可以直接用于业务或测试环境。Clone 通常基于 Snapshot 实现，并采用写时复制机制以提高创建速度。
>
> ファイルシステム・レプリケーション（File System Replication）是一种异步跨 Region 数据复制机制，用于将源文件系统的数据持续复制到目标文件系统，以实现灾难恢复。目标文件系统通常为只读，需要在故障切换时才能提供写入能力。



# [OCI Architect Professional](https://mylearn.oracle.com/ou/learning-path/japanese-become-an-oci-architect-professional-2025-/151802) 

## ソリューション設計 20260323

セキュリティ

OCIマルチクラウド：

在Azure Region中使用的Oracle Database@Azure 可以利用 OCI Region中的Object Storage来做Automatic backup, 也可以利用OCI Vault服务管理密钥，Data Guard的 做灾备（主备复制），这就是所谓的マルチクラウド?

> Oracle Database@Azure 本质是：Oracle把OCI的数据库服务“部署到Azure数据中心里”

DR：災害復旧　　＝＞目標復旧時点RPOと目標復旧時間

> OCI Full Stack Disaster Recovery（全栈灾难恢复）可以帮你把“整个系统（应用 + 数据库 + 网络 +计算资源）”在另一个Region或AD中一键切换恢复，而不仅仅是单个资源。

HA：高可用性

## クラウド・ネイティブ・ソリューション 20260324

マイクロサービス

コンテナ化

**Oracle Cloud Infrastructure Registry**

> OCIR 就是 OCI 里的私有 Docker 镜像仓库，用于存储、管理、分发容器镜像，并和 Kubernetes / CICD 深度集成。
>
> OCIR = OCI里的 Docker Hub（但更安全、企业级）
>
> Repository（仓库）= 放镜像的“文件夹”
> Image（镜像）= 实际的“内容（版本）”

**OCI Container Instance**

>  OCI Container Instance 是一种无需管理服务器或 Kubernetes，就可以直接运行容器的托管服务。
>
> =>内部使用 container runtime（比如 containerd）来直接创建运行容器

=>可以把OCI Container Instance当成你没法直接控制用于专门创建container的VM

> Container Instance 的真正定位更接近Serverless Container（无服务器容器），类似AWS Fargate, Azure Container Instances
>
> 一个成熟云架构通常是这样的：
>
> ```
> 核心微服务        → Kubernetes（OKE）
> 批处理 / 临时任务 → Container Instance
> 函数逻辑          → Functions
> ```
>
> Container Instance 不适合复杂云原生系统，但在“简单、临时、无需集群”的场景中非常有价值。比如 批处理 / 一次性任务，CI/CD 临时执行

**OKE** 20260329

Container Engine for Kubernetes

Cluster = 一整套 Kubernetes 运行环境

Virtual Kubelet 是一个让 Kubernetes 可以把 Pod 调度到外部（如 serverless的OCI Container Instance 或其他平台）运行的“虚拟节点适配器”。

kubeconfig 是一个用于连接和认证 Kubernetes 集群的配置文件。文件默认位置 `~/.kube/config`, kubectl 默认读这个文件

**OCI DevOps**

CICD

**Oracle Function**

OCI Functions = OCI 上的 AWS Lambda

service

**API Gateway** 20260330

 API Gateway = 把后端服务统一对外暴露，并负责安全、路由和流量控制的入口服务

```
客户端（用户 / 前端 / 系统）
          ↓
     API Gateway
          ↓
 后端服务（Functions / OKE / VM / LB）
```

API Gateway的认证授权体系： OAuth + JWT

```
用户登录（OAuth）=> OAuth 2.0 = 让你通过“第三方授权服务器”获取 token，从而访问资源
      ↓
获取 JWT Token  =>OAuth 获取的 Access Token 通常就是 JWT:  Json Web Token
      ↓
调用 API Gateway（带 token）
      ↓
① 验证 token（认证）
② 检查权限（授权）
      ↓
转发到后端服务
```

```
你 → 网站 → Google（登录授权） => OAuth 是授权框架，JWT 是令牌格式（既可用于认证信息，也可用于授权信息）
                 ↓
            返回 Access Token
                 ↓
        网站用这个 token 获取你的信息
```

OAuth 负责“发 token”，JWT 负责“装信息”，认证和授权是系统用它们实现的功能

OAuth 是规则，不是工具；是流程规范，不是代码框架

API Gateway 可以用 NSG 控制访问

API Gateway 支持mTLS

**ストリーミング（Streaming）** OSS

Streaming = 实时数据管道（持续流动的数据，而不是一次性数据）

 普通 API：一次请求 → 一次响应， Streaming：数据不断产生 → 不断处理

```
数据源（日志 / 事件 / IoT）
        ↓（持续不断）
   Streaming 服务
        ↓
消费者（应用 / 分析系统 / Function）
```

OCI Streaming ≈ AWS Kinesis， 类似于 Apache **Kafka** 的托管服务

```
Logging → Service Connector Hub → Streaming → Function
```

**Service Connector Hub**是OCI提供的无代码 / 低代码的数据集成与流转服务，在 OCI 内自动把数据从一个服务传到另一个服务的“数据管道”，类似AWS Kinesis Data Firehose

**Events Service**

 Events Service是一个 事件驱动（Event-driven）服务，用于监听资源变化并触发后续处理

```
OCI资源变化（事件发生）
        ↓
Events Service 捕获
        ↓
匹配规则（Rule）
        ↓
触发 Action（目标服务）
```

类似 Amazon EventBridge 

## Infrastucture as Code(IaC) 20260624

核心就是用**Terraform**

| 项目              | 说明                                                         |
| ----------------- | ------------------------------------------------------------ |
| Terraform Command | 用于操作 Terraform 的 CLI 命令，例如 `terraform init`、`terraform plan`、`terraform apply`、`terraform destroy` 等。 |
| Provider          | Terraform 与外部平台交互的插件。例如 OCI Provider、AWS Provider、Azure Provider。Provider 定义 Terraform 如何调用对应云服务的 API。 |
| Resources         | Terraform 管理的实际基础设施对象，例如 OCI Compute Instance、VCN、Load Balancer、OKE Cluster 等。 |
| Variables         | 用于参数化 Terraform 配置，使代码更灵活、可复用。例如定义实例形状、CIDR、区域等。 |
| Outputs           | Terraform 执行完成后输出的结果，例如实例 IP 地址、OCID、负载均衡器地址等。 |
| Modules           | Terraform 配置的可复用组件。可以将一组资源封装成模块，在多个项目中重复使用。 |
| State             | Terraform 用来记录当前基础设施状态的文件（通常是 `terraform.tfstate`）。Terraform 通过 State 对比实际环境与配置文件的差异，并决定需要创建、修改或删除哪些资源。 |

1.Terraform Command

用于操作 Terraform 的 CLI 命令，例如 `terraform init`、`terraform plan`、`terraform apply`、`terraform destroy` 等。

=>进入 Terraform 配置所在目录后执行 `terraform plan/apply/destroy` 即可, Terraform 会先读取所有 `.tf` 文件，构建一个资源依赖图，然后根据依赖关系执行。

实际工作中，最常见的命令顺序如下：

```
编写 main.tf
      │
      ▼
terraform fmt   =>整理格式
      │
      ▼
terraform init（首次或依赖变化时）  =>下载 Provider，创建 .terraform/ 目录...
      │
      ▼
terraform validate   =>检查配置是否正确
      │
      ▼
terraform plan  => 查看 Terraform 将做什么, 例如：Plan: 2 to add, 1 to change, 0 to destroy.
      │
      ▼
确认变更
      │
      ▼
terraform apply
      │
      ▼
terraform output（查看输出）
      │
      ▼
完成部署
```

=>进入Oracle Cloud Shell, 直接可以使用Terraform命令，比如用以下main.tf创建vcn

```
terraform {
  required_providers {
    oci = {
      source = "oracle/oci"
    }
  }
}

provider "oci" {
  auth = "InstancePrincipal"
}

resource "oci_core_vcn" "test_vcn" {
  compartment_id = "ocid1.tenancy.xxx"
  display_name   = "terraform-test-vcn"
  cidr_blocks    = ["10.0.0.0/16"]
}
```

2.Provider 

Terraform 通过 Provider 与 OCI 进行交互。Provider 相当于 Terraform 与 OCI 之间的适配层，负责将 Terraform 配置转换为 OCI API 调用。

=>Provider 负责定义 Terraform Resource 的类型（Resource Type）和 Schema（例如哪些字段必填、哪些字段可选、哪些字段只读）。当 Terraform 执行时，Provider 会接收用户在 Resource 中配置的数据，对其进行校验和解析，然后组装成对应的 SDK 请求对象，通过 OCI SDK 调用后端 REST API，最终由 OCI Service 执行实际操作。执行结果返回后，Provider 再将资源状态和属性返回给 Terraform，并写入 State。

```
resource "oci_xxx" {
    ...
}
        │
        ▼
Terraform Core
        │
        ▼
OCI Provider
  ├─ Resource Type 定义
  ├─ Schema 校验
  ├─ CRUD 实现
  └─ 请求参数组装
        │
        ▼
OCI SDK
        │
        ▼
REST API
        │
        ▼
OCI Service
        │
        ▼
Result
        │
        ▼
OCI Provider
        │
        ▼
Terraform State
```

3.Resources

HCL语言：

```hcl
resource "oci_core_instance" "vm" {

  compartment_id = var.compartment_ocid

  availability_domain = "Uocm:PHX-AD-1"

  display_name = "demo-vm"

  shape = "VM.Standard.E4.Flex"

}
```

| 部分                  | 含义                                  |
| --------------------- | ------------------------------------- |
| `resource`            | Terraform Resource                    |
| `oci_core_instance`   | Resource Type（OCI Compute Instance） |
| `vm`                  | Terraform 内部名称（Logical Name）    |
| `compartment_id`      | Resource 属性                         |
| `availability_domain` | Resource 属性                         |
| `display_name`        | Resource 属性                         |
| `shape`               | Resource 属性                         |

=>Resource Type与Resource 属性需要Provider 提前定义

4.Variables 

=>Variables 用于定义输入参数。通常在 `.tf` 文件（如 `variables.tf`）中声明，在 `.tfvars` 文件中赋值，并通过 `var.xxx` 的方式在 Resource 中引用，从而使同一套 Terraform 代码能够适用于不同客户、不同环境以及不同配置场景，提高代码的复用性和可维护性。

```
variables.tf
    ↓
定义变量

terraform.tfvars
    ↓
赋值

main.tf
    ↓
resource 使用 var.xxx
```

5.Outputs

=>Terraform 的 Outputs（`output`）主要作用是将 Terraform 配置中的某些值暴露出来，供外部或其他模块使用.

```
=>暴露instance_id,像"aws_instance.web.id"中最后的id这个attribute是由provider定义的
output "instance_id" {
  value = aws_instance.web.id
}


=>供外部或其他模块使用
resource "aws_eip" "web_ip" {
  instance = module.web.instance_id
}
```





**Resource Manager**是OCI提供的一个托管 Terraform 服务。把 Terraform 执行环境 + state 管理 + 凭证 全部托管在 OCI 里，你就不要安装 Terraform，理 state 文件，配 API key

```
Stack        = Terraform代码
Job          = 执行（plan/apply）
Template     = 模板库
CSP          = Git连接
Private EP   = 内网访问能力
```

## データベースの設計実装運用 20260402

Oracle Base Database Service

Exadata Database Service

Autonomous Database



OCI Console Menu:

```
Oracle AI Database → Oracle DB（核心数据库）
│
├── Autonomous（自动化）
│   ├── Serverless
│   ├── Dedicated(专属硬件版)
│   └── Global Distributed(全球分布式)
│
├── Exadata（高性能）
│   ├── Dedicated
│   ├── Exascale（弹性更强）
│   └── Cloud@Customer(Exadata 放在客户机房)
│
├── Base DB（传统）
│   └── VM / Bare Metal / RAC : 
│
└── 扩展能力
    ├── External DB : 管理“非 OCI 上的数据库”,统一监控
    └── Multicloud : 多云集成,跨云访问数据库
    
Databases → 开源 + 数据生态服务
│
├── MySQL HeatWave（增强MySQL）: 基于MySQL,Oracle 自研HeatWave
│   ├── DB Systems
│   ├── Backups / Channels
│
├── PostgreSQL（开源DB）
│
├── NoSQL（键值/文档）: 类似 DynamoDB
│
├── OpenSearch（搜索/日志）
│
└── Cache（Redis）    
    
```



**Oracle Base Database Service** 20260402

Base Database是一整套数据库运行环境, 因此创建时要选择像instance那样的Shape和Storage

```
Base Database Service
│
├── VM / Bare Metal（计算）
├── Storage（磁盘/ASM）
├── OS（Oracle Linux）
└── Oracle Database（数据库软件）
```

=> Base Database最普通的Shape是4OCPU 64GB RAM，即四核八线程，但我的HP笔记本是16核22线程 16GB RAM，可见处理性能上Base Database用的Shape也没见得很强，倒是RAM管够，加上高网络带宽适合跑大规模缓存

Storage中要选择 如何管理数据库存储

1. Oracle Grid Infrastructure： Oracle 自家的存储管理方案，主要组件是 **Oracle ASM (Automatic Storage Management)**，它可以自动管理磁盘、做条带化 (striping)、冗余 (mirroring) 等，对于 RAC / 高可用数据库 必须使用 ASM

   ```
   ASM Disk Group
        │
    ┌───┼────┐
    Disk1 Disk2 Disk3  <-- 每个 Disk 对应一个 OCI Block Storage Volume，底层物理存储硬件以SSD为主
   ```

2.  Logical Volume Manager ：LVM 是 Linux 系统自带的逻辑卷管理工具，部署简单，适合快速搭建数据库实验环境



RAC(**Oracle Real Application Clusters**) = 多台服务器共同运行同一个数据库（共享数据），实现高可用 + 高性能

```
Client
  │
  ▼
+------------------+
| SCAN / Listener  | <-- 单一访问入口
+------------------+
     │    │
     ▼    ▼
  Node1    Node2     => 最少需要2 个节点，理论上可以到几十个节点，节点可以是物理机或虚拟机
  (DB Instance)      => 高可用 + 并发 + 扩展性
     │    │
     ▼    ▼
+------------------+
|  Shared Storage  |  => 所有节点共享 同一套存储（通常是 ASM 或共享存储）
|   (ASM / LVM)    |
+------------------+
```

单节点数据库叫 单实例 (Single Instance Database)，不是 RAC

但别误以为：选了 Grid Infrastructure = 一定是 RAC，再选择Node=2 → 才是 RAC





Backup Destination:

1. Object Storage 模式:  DB → RMAN → Object Storage（你来管理策略）
2. Autonomous Recovery Service: DB → Recovery Service → 自动优化 + 存储(Oracle 帮你管一切）

> Autonomous Recovery Service解决了传统痛点：
>
> - backup policy 要自己设
> - retention 要自己管
> - restore 流程复杂
> - backup 可能失败你都不知道



**Autonomous Database** 20260404

Autonomous AI Database – Workload Type 对比表

| Workload Type | Workload Type                     | 类型           | 核心用途        | 典型操作                 | 性能特点                  | 典型场景                 |
| ------------- | --------------------------------- | -------------- | --------------- | ------------------------ | ------------------------- | ------------------------ |
| ADW           | Autonomous Data Warehouse         | OLAP           | 数据分析 / 数仓 | 大量 SELECT              | 并行查询、列存优化        | BI报表、数据分析、ETL    |
| ATP           | Autonomous Transaction Processing | OLTP           | 事务处理        | INSERT / UPDATE / DELETE | 低延迟、高并发            | 电商、订单系统、电信业务 |
| JSON          | JSON Database                     | NoSQL / 文档型 | JSON 数据处理   | JSON 查询 / API          | 灵活 schema、文档存储优化 | 微服务、API 后端         |
| APEX          | Application Development           | 低代码平台     | 快速开发应用    | Web App 开发             | 内置开发框架              | 内部系统、管理工具       |

 OLTP(Online Transaction Processing) 用于高并发、低延迟的日常事务处理（以增删改为主），而 OLAP(Online Analytical Processing) 用于对海量历史数据进行复杂查询和分析（以读取和聚合为主）

Shared 是多租户、类似 serverless 的共享环境；Dedicated 是单租户、资源独占的高性能环境；**Exadata Cloud@Customer 是部署在本地机房但由 Oracle Corporation 托管的云数据库环境**

=> Oracle Autonomous AI Database 底层统一运行在 Oracle Exadata 上（不论 Shared 还是 Dedicated）

> Base Database = 普通云数据库（VM级）
> Exadata Database Service = 高端专用数据库平台
> Autonomous Database = 在 Exadata 上的全自动数据库服务
>
> ```
>                 Autonomous Database
>                         ↑
>         （自动化数据库服务，跑在 Exadata 上）
>                         ↑
>         Exadata Database Service
>         （高性能基础设施 + 你自己管 DB）
>                         ↑
>         Base Database Service
>         （普通 VM 数据库）
> ```
>
>  区别本质只有两个：1. 跑在哪里？2.谁来管数据库？









スケーリング

クローニング

> ADB 三种克隆
>
> 1. Full Clone  完整复制数据库（结构 + 数据），独立且可读写。后续和源库没有关系
> 2. Metadata Clone 只复制结构（schema），不包含数据。 生成一个“空壳数据库”，用于快速建环境（特别适合 CI/CD）
> 3. Refreshable Clone 只读副本，可以从源库同步更新。 常用于报表/分析

バックアップとリカバリ、リストア

パッチ適用および更新

　　RU　＝＞　リリース・アップデート



**ADBのAutonomous Data Guard**  => AuDG  20260408

Autonomous Data Guard = 自动化的主备数据库 + 自动切换 + 零运维。系统会自动帮你：创建 Primary（主库） + Standby（备库），实时同步数据（Redo Apply），在故障时自动切换（Failover），和普通 Data Guard 的区别就是 全部自动化（无需 DBA(Database Administrator) 操作）

=> Standby 可读, 可以用来：报表查询,BI分析, 减轻 Primary 压力

=>Physical Standby 可以转化为  Snapshot Standby，Snapshot Standby 是一个临时可读写的 Standby，在此期间暂停与 Primary 的同步且无法用于故障切换，但可随时恢复为同步状态。**本质是拿 DR 资源临时做测试**

**RTO 和 RPO** 是灾难恢复（DR）里两个最核心的指标：

```
RTO（Recovery Time Objective）=> 多久能恢复服务
RPO（Recovery Point Objective） => 最多能丢多少数据

时间轴：
09:50 ---- 09:55 ---- 10:00(故障) ---- 10:30(恢复)

RPO = 5分钟 → 回到 09:55
RTO = 30分钟 → 10:30恢复
```

> Autonomous Exadata Infrastructure = 物理 Exadata 资源（底层硬件）
> Autonomous Exadata VM Cluster = 在上面创建的数据库运行环境
>
> ```
> Autonomous Exadata Infrastructure（硬件）
>    └── Autonomous Exadata VM Cluster （虚拟集群）
>          └── Autonomous Database（ADB）
> ```



Autonomous Database - バックアップ・ベースのディザスタ・リカバリ（**Backup-based DR**）是OCI中基于备份实现灾难恢复的一种方案，通常作为 Autonomous Data Guard（ADG）的低成本替代方案。

```
Primary ADB（东京）
   ↓（自动备份）
Object Storage（备份）
   ↓（跨Region复制）
Object Storage（大阪/新加坡）

   ↓（需要时）
新建 ADB（恢复）
```

=>在 ADB 控制台的 DR 选项卡中，有一个“添加 Peer Database”的按钮，点击后可以选择 Autonomous Data Guard（ADG）或 Backup-based DR 两种方式。

=>ADB console中 Backup 里的备份默认只在本 Region 使用（恢复)，DR（Backup-based DR）里的 backup= 同样的备份 + 跨 Region 复制机制，即同一份 backup，在 DR 中被“扩展使用”（跨 Region）

Autonomous Recovery Service（**ARS**） 是 Oracle 提供的全自动备份与恢复服务，通过持续接收 redo 日志，实现接近零数据丢失，并支持快速时间点恢复。。在 ADB 里：ARS 是默认启用、自动工作的

Data Guard 防“宕机”(高可用)，ARS 防“数据丢失”(做数据恢复)

=>ADB console中 Backup就是ARS的可视化入口，Backups 页面展示的所有备份，其实都是 ARS 创建和管理的。但除了这些Backup上可看见的Full Backup与Incremental Backup， ARS背后还持续接收 redo，支持Point-in-Time Recovery



**Globally Distributed ADB** 20260409

```
Globally Distributed ADB
│
├── Shard A（部分数据）
│     ├── Raft Replication（Region 内，多副本强一致 HA）
│     └── Data Guard（跨 Region 的 Standby，用于 DR）
│
├── Shard B（另一部分数据）
│     ├── Raft Replication
│     └── Data Guard
```

Globally Distributed ADB = 把一个数据库拆分到多个地区（Region），实现全球低延迟 + 高可用

依赖两大核心技术：Shard（分片）+ Raft Replication（一致性复制）

Shard = 数据分片（横向拆分数据库）,  把一个数据库拆成多个“小数据库”：比如 Shard 1 → 日本用户，Shard 2 → 美国用户。每个 Shard：是一个独立的数据库（通常一个ADB实例），存储一部分数据（按 key 分布），数据通过 Sharding Key 决定去哪一个 shard。**Shard 是把数据横向拆分到多个数据库节点，实现扩展性和低延迟。**

Raft Replication是基于 Raft Consensus Algorithm 的复制机制。 每个 Shard 有多个node，这些node通过 Raft 保持一致。**Raft Replication 是保证每个 shard 内部数据一致和高可用的复制机制。**

Data Guard（Shard-level replication）整个数据库（一个 shard），用于灾难恢复（DR），而Raft（Chunk / Replica Set level）复制对象：更细粒度的数据块 / 日志，用于高可用 + 一致性（HA）



OCI Cache 就是 Oracle 云上的 Redis，用来缓存热点数据，提高性能、减少数据库压力。

OpenSearch 是一个分布式搜索和日志分析引擎，用于实现全文搜索、日志分析和实时监控，不用于替代数据库。

```
用户请求
   ↓
OCI Cache（Redis）→ 加速
   ↓
ADB（结构化数据）
   ↓
OpenSearch（搜索 / 日志分析）
```





## セキュリティ・ソリューションの設計 20260410

**OCI要塞(Bastion)サービス**

云上的“跳板机（Jump Server）”，但更加安全、托管化。

=>SSH 公钥就像公司门禁系统里登记的“指纹模板”，而私钥就像你本人独一无二的真实指纹，用来验证身份并实现无密码登录。

=>本地生成 公钥与私钥，公钥就上传到服务器，本地用私钥去SSH连接



**OCI Zero Trust Packet Routing** (ZPR)是一种基于身份和策略的网络控制机制，用来替代传统“基于 IP/端口”的访问控制。=> 其设计理念与 IAM Policy 类似。

=>在考虑某个应用是否可以访问某个数据库时，通常会先想到使用 OCI 的 Dynamic Group + IAM Policy 进行控制。确实，可以通过 Dynamic Group 来定义应用实例，并通过 Policy 控制其调用创建或管理数据库等 API 的权限，但这些都属于 Control Plane 层面的操作。然而，对于 Data Plane 中应用到数据库的实际网络流量是否能够通信，IAM 是无法控制的，仍然需要依赖 NSG 或 Security List 等传统网络访问控制机制。此时，ZPR 的优势就体现出来了，它可以在数据平面基于身份对访问进行精细化控制。



**OCI Network Firewall** 基于 Palo Alto Networks 的下一代防火墙（NGFW）技术构建，由 Oracle 提供全托管的云原生安全服务，实现应用层和内容级别的流量检测与控制。

OCI Network Firewall = 云原生平台（Oracle）\+ NGFW安全能力（Palo Alto）

> NGFW（下一代防火墙）相比传统防火墙，从“只看 IP/端口”升级为“识别应用 + 分析内容 + 防御攻击”。传统防火墙（L3/L4）基于：IP + Port + Protocol，看不出 443 是：正常 HTTPS，还是恶意流量，无法检测攻击（SQL 注入、漏洞利用等。而NGFW 的核心优势： 应用层识别（Application Awareness）

> IPS / IDS（入侵检测/防护）:  IDS 用于检测和告警潜在攻击行为（比如SQL 注入攻击，恶意扫描，异常流量），而 IPS 在此基础上进一步对恶意流量进行实时拦截和防护，两者分别对应“可见性”和“主动防御”。
>
> IDS = 摄像头（看到问题）, IPS = 保安（直接拦人）



**OCI証明書サービス**（OCI Certificates Service） 是OCI中提供的一项托管证书管理服务，主要用于安全地创建、存储、部署和自动轮换 TLS/SSL 证书。

```
场景1：Load Balancer HTTPS
Client → HTTPS → OCI Load Balancer → Backend
                ↑
        Certificate Service 提供证书
        
场景2：mTLS（微服务安全）
Service A ←→ Service B
   ↑             ↑
   证书         证书
     \         /
   Private CA (OCI)
```

TLS介绍：

> TLS 用“**非对称加密**”完成握手和密钥交换，用“**对称加密**”完成后续的数据传输。
>
> 🔹 1. Handshake（握手阶段）
>
> - 协商加密算法
> - 验证身份
> - 生成会话密钥
>
> 简化流程：
>
> 1. Client Hello
> 2. Server Hello
> 3. Server 返回证书
> 4. Client 验证证书
> 5. 生成共享密钥（Key Exchange）  => 共享密钥从不在网络中以明文传输，而是由双方根据各自的私有随机数 + 对方的公开参数独立计算出来的。
> 6. 建立安全连接
>
> ------
>
> 🔹 2. Data Transfer（数据传输）
>
> 👉 用握手生成的对称密钥加密通信
>
> 原因：对称加密更快

SSH 也是“非对称 + 对称”的组合，但它不依赖 CA 证书体系，而是使用主机密钥（Host Key）和密钥交换算法来建立信任。



**OCI Webアプリケーション・ファイアウォール**(WAF) 

> OCI WAF（Web Application Firewall） 是运行在 Layer 7（应用层） 的安全服务，主要用于：
>
> - 保护 HTTP / HTTPS 流量
> - 防御 Web 攻击（如 SQL 注入、XSS）
> - 控制访问策略（IP、地理位置等）
> - 提供可视化监控与日志

核心功能: 攻击防护，Access Control（访问控制）， Rate Limiting（限流），基础 Bot 防护(检测异常流量模式)，TLS / SSL 终止， Logging & Monitoring

WAF 通常绑定在：Load Balancer，Public endpoint（公网入口）

=> Console创建Load Balancer，接着创建WAF Policy，其中选项去绑定某个Load Balancer

=>NGFW 虽然具备一定的 Application Awareness，但在未开启 SSL inspection 的情况下无法直接解密 HTTPS 流量，因此通常只能基于流量特征（如 IP、端口、SNI 等）对应用类型进行推测；而 WAF 通常作为反向代理部署，在 TLS 终止后可以获取明文 HTTP 内容，从而对应用层请求进行更精确的安全检测。

WAF Policy = 一组规则集合（防攻击 + 控访问 + 限流 + 定源站）

```
WAF Policy
 ├── Protection Rules（防攻击）
 ├── Access Rules（放行/阻断）
 ├── Rate Limiting（防刷）
 ├── Caching（性能优化）
 ├── Origin（后端定义）
 └── Logging（审计）
```

WAF = 默认有一套“开箱即用的安全能力”，同时允许用户按业务再做定制化规则。



「ボールト（Vault）」

**OCI Vault** 是“密钥和秘密的管理服务”，而 KMS（Key Management）是 Vault 里面负责“加密密钥管理与加密操作”的核心能力。 => 一个是保险柜，一个是保险柜里的锁和钥匙系统

```
OCI Vault（服务层）
   │
   ├── Secrets（密码、Token等）
   └── Keys（加密密钥）
          │
          ▼
        KMS（能力层）
          │
          ▼
        HSM（硬件安全模块）
```

 OCI Vault（你直接使用的服务）: 存储API Key，DB Password，TLS 私钥

 KMS（Key Management）：创建和管理加密密钥（Key），执行Encrypt / Decrypt，Key rotation



创建一个Vault，这个其实是用来存储 MEK（Master Encryption Key，主密钥）的，而MEK是用来加密DEK（Data Encryption Key，数据加密密钥），DEK 用于加密实际数据。也就是说MEK是一个专门用来“加密其他密钥”的密钥，是一个Wrapping Key

> 🗄️ 数据 = 你要存的钱
>
> 🔑 DEK = 保险箱的钥匙（直接开箱）
>
> 🔐 MEK = 管钥匙的总钥匙（锁着钥匙）

Vault中创建MEK时有两个mode

1. software, 存储在软件层，成本较低
2. HSM, 存储在硬件安全模块（HSM），更高安全性

key算法种类主要就是

1. AES（Advanced Encryption Standard），一种对称加密算法
2. RSA（Rivest–Adleman），一种非对称加密算法，公钥（Public Key）→ 加密，私钥（Private Key）→ 解密

（DEK一般使用AES，MEK多数情况下也是使用AES进行wrapping，RSA多用于密钥传输或导入场景）

比如说你创建一个Block Volume，它会要求你选一个Encryption Key，这个key就是MEK。这时候有两个选项：

1. Oracle-managed key（默认）
2. Customer-managed key（选择你的MEK）

=> Oracle管理Key和Customer管理Key本质上是同一类“MEK”，区别在于是否由客户控制

然后创建过程中系统会自动生成一个DEK给Block Volume，这个DEK会使用MEK加密后存储在metadata里。

通常来说，Block Volume运行过程中，DEK会以明文形式存在于受保护的内存中（因为加密算法在执行时需要使用明文key），用于高速的数据加密和解密。

因此：
- 日常读写不会调用MEK（保证性能）
- 在以下情况才会重新使用MEK解密DEK：
  - attach / detach
  - reboot
  - key rotation
  - DEK失效或被清除

因为MEK（尤其在HSM中）操作成本较高，所以不会参与高频IO路径。

```
    MEK（Vault / HSM）
        ↓（初始化时解密）
 加密的 DEK（存储在Volume metadata）
        ↓
     DEK（内存中缓存）
        ↓
       数据加密/解密
```

HSM（Hardware Security Module，硬件安全模块）可以理解为“带防篡改机制的安全设备”。

- MEK在HSM内生成并使用
- 明文形式不会离开HSM
- 提供受控接口（如 encrypt / decrypt）
- 具备防物理攻击能力（如检测异常时清除或保护密钥）

本质上，HSM通过硬件设计 + 固件控制 + 接口限制，确保密钥安全。

Key Backup本质是把Vault中的Key（MEK）导出为一个加密后的数据（Backup Blob），而不是明文密钥。

Virtual Private Vault可以理解为在HSM集群中为单一租户隔离出来的专属安全域（或资源分区）。其Key Backup会以加密形式存储在OCI控制平面的内部存储中（底层类似Object Storage，但对用户不可见、不可直接访问）。发生灾害时，可以通过restore操作将Key恢复到Vault中。



Secret（シークレット）是用来安全存储“敏感信息”的功能。例如：数据库密码等。用 Vault 中的 Key（密钥）来加密。



## マルチクラウドとハイブリッド・ソリューションの設計 20260419

OCI-Azure Interconnectの概要

OCI-Azure Interconnect 是一种将 Oracle Cloud 与 Microsoft Azure 通过专用网络直接连接的服务，无需经过公网。

连接方式：OCI：FastConnect  <=>  Azure：ExpressRoute 

典型使用场景: 数据库部署在 OCI，应用运行在 Azure



Oracle Interconnect for Google Cloud(GCP) 



Oracle Database@Azureの概要

Oracle Database@Azure 将 Oracle Exadata 数据库服务 **原生部署**在 Azure 数据中心中，使用户可以在 Azure 上运行应用时同时使用企业级 Oracle 数据库（如 Exadata、Autonomous Database），实现低延迟的应用与数据库连接。并通过 Azure 控制台进行统一管理。



注意 VM Cluster与RAC的关系：VM Cluster 是 基础设施，RAC 是 运行在上面的数据库形态

Exadata VM Cluster （虚拟机集群）：在 Exadata 专用硬件上划分出来的一组数据库虚拟机环境，用来运行 Oracle 数据库（通常是 RAC）

=> Exadata VM Cluster 提供多个数据库节点（VM），每个节点运行一个 Instance，这些 Instance 可以组成 RAC，共享同一个数据库，实现高可用和扩展性。

```
Exadata Infrastructure（物理硬件）
    ↓
Exadata VM Cluster（虚拟机集群） 👈 提供计算资源
    ↓
多个 VM（节点）
    ↓
每个 VM 上运行一个 DB Instance
    ↓
多个 Instance 组成 RAC（一个数据库）
```

=>多个 Instance 同时打开同一个CDB，CDB去管理各个PDB，所以Instance与PDB不是一对一关系

> CDB = 一栋大楼 🏢，PDB = 楼里的各个公司 🏬
>
> Instance = 大楼的“运营系统 + 工作人员” 

=>Azure Console 中创建Exadata VM Cluster， OCI Console中管理CDB



Oracle Database@Google Cloudの概要

Oracle Cloud VMware Solutionの概要 =>OCI 有原生方案，而且更“云”；OCVS 只是为了兼容 VMware 的过渡/特定需求方案.         VMware 的核心是：把一台物理服务器虚拟成很多台虚拟机（VM）来运行,还包括一整套管理和网络/存储能力.



## OCIへのワークロードの移行 20260422

Oracle Cloud Migrationsの概要 ： Oracle 提供的一套用于将本地数据中心或其他云平台的工作负载迁移到 Oracle Cloud Infrastructure（OCI） 的一体化迁移服务。

データベース移行概要

OCIデータベース・ターゲット：Exadata Database, ADB， Base Database，Exadata Cloud@Customer

Oracle Home = Oracle 软件安装目录（运行数据库所需的程序环境）, 举例,在 Linux 上常见路径：

```
/u01/app/oracle/product/19.0.0/dbhome_1
```

移行のタイプと方法

移行プロセス



RMANによる移行

​	Recovery Manager(RMAN)

Data Pumpによる移行

> Data Pump 是 Oracle Database 的一种 逻辑导出/导入工具
>
> 它的作用是把数据库里的对象和数据导出来，再导入到另一个数据库。可以理解成“把数据库内容打包搬家”，但它搬的是 逻辑对象，比如表、索引、视图、存储过程、schema、权限等，而不是像 RMAN 那样搬数据库的数据文件。

> RMAN 像“整栋房子搬迁”，你不是只搬桌子椅子，而是把房子的砖、墙、水管、电线、地板都按原样搬过去。Data Pump 像“把家具、文件、装修清单搬到新房子”。
>
> RMAN 像克隆一台电脑的硬盘。
> Data Pump 像把电脑里的文件、软件配置、用户资料导出，再装到另一台电脑上。
>
> 所以：
>
> - RMAN：硬盘镜像级复制
> - Data Pump：文件/资料级搬迁

リモート　クローニングによる移行

> 通过网络，从源数据库直接在OCI 目标 CDB上复制出一个新的PDB。

アンプラグ＆プラグによる移行

> | 方法          | 比喻                               | 迁移对象               |
> | :------------ | :--------------------------------- | :--------------------- |
> | RMAN          | 搬整栋房子的地基和墙               | 物理数据库/数据文件    |
> | Data Pump     | 搬家具和文件                       | schema、表、数据、对象 |
> | Remote Clone  | 照着旧房间远程复制一个房间         | PDB                    |
> | Unplug & Plug | 把一个可移动房间拔下来再插到新楼里 | PDB                    |

Enterprise Manager Database Migration Workbench

> Oracle Enterprise Manager 里的一个数据库迁移向导/工作台，用图形界面帮助你规划、执行和监控数据库迁移。它不是一种底层迁移技术本身，而是一个 管理平台。底层可能会调用或编排其他迁移方式，比如：Data Pump, RMAN...

Data Guardによる移行

> Data Guard 迁移就是先在 OCI 建一个实时同步的“备用数据库”，等它追上源库后，再切换角色，让 OCI 数据库接管业务。
>
> RMAN 先造出 OCI 备用库, Data Guard 负责之后持续同步.
>
> Data Guard 是物理级同步，传的是 redo 日志，备用库会持续恢复这些变化。

Oracle GoldenGateによる移行

> Data Guard 是把数据库底层产生的 redo 原样传过去并恢复；GoldenGate 是从日志里解析出业务级变更，再在目标库重新执行。
>
> Data Guard 是 redo 级的物理恢复同步；GoldenGate 是基于日志解析的逻辑事务复制。
>
> Data Guard 的优势是简单、稳定、物理一致性强；GoldenGate 的优势是灵活、可选择、可转换、适合复杂低停机迁移。

Zero-Downtime Migrationによる移行

> ZDM 是 Oracle 官方的迁移自动化工具，会根据场景编排 RMAN、Data Guard、GoldenGate 等技术，把数据库迁移到 OCI。
>
> 它的目标是低停机或接近零停机，不是所有场景都绝对 0 秒停机。

OCI DataBase Migrationサービス

> 在 OCI 控制台里配置迁移任务，由 OCI 托管服务帮你把数据库迁到 OCI。
>
> 它和 ZDM 很像，都是“迁移编排工具”，不是单纯的底层复制技术。但区别是：
>
> - ZDM：你自己部署和运行的迁移工具
> - OCI Database Migration Service：OCI 提供的云上托管服务



## 監視ソリューションの設計 20260526

モニタリングサービスの概要

アラーム

通知サービス Notifications



ロギング　サービスの概要

> OCI Logging 是 Oracle Cloud Infrastructure 提供的全托管、可扩展的集中式日志管理服务。它用于收集、管理、搜索和查看 OCI 资源产生的日志，帮助运维、安全和开发团队快速诊断问题、审计访问行为、分析系统运行状态。
>
> OCI Logging 通常包括三类日志：
>
> 1. Audit Logs
>    记录 OCI Audit 服务产生的事件，例如谁在什么时候对哪个资源执行了什么操作。
> 2. Service Logs
>    由 OCI 原生服务产生，例如 Load Balancer、Object Storage、API Gateway、Functions、VCN Flow Logs 等。
> 3. Custom Logs
>    用户自己的应用或主机产生的日志，可以通过 agent 或 API 发送到 OCI Logging。
>
> 核心概念
>
> - Log Group：日志组，用于组织和管理多个日志。
> - Log：具体日志对象，例如某个负载均衡器的访问日志。
> - Search：可以在 OCI Console 中查询日志内容。
> - Service Connector Hub：可把日志转发到 Object Storage、Streaming、Functions、Logging Analytics 等目标。



# Oracle Cloud Database Service Professional

## Base Database Service - VM(BaseDB) 20260602

介绍了 License，Shapes

Provision Oracle Base Database Service

> BaseDB 数据库运行在 Virtual Machine, 而不是：Bare Metal, Exadata

> 在 OCI Base Database Service（BaseDB）或者 Exadata DB System 中，Oracle 预配置了几个重要的 OS 账户
> ```
> root
>  └── opc
>        ├── oracle
>        │      └── Oracle Database
>        └── grid
>               ├── ASM
>               └── Clusterware
> ```
>
> 一句话总结：
>
> - opc：OCI 默认 SSH 登录账户（相当于云上的运维入口）。
> - root：Linux 超级管理员，负责系统层面。
> - oracle：Oracle Database 软件拥有者，负责数据库实例。
> - grid：Oracle Grid Infrastructure 软件拥有者，负责 ASM、RAC、Clusterware。
>
> 在 BaseDB 单机环境中，你最常打交道的是 opc → oracle；在 RAC/Data Guard 环境中，则会经常用到 grid。

=>可以把 CDB/PDB 看成：Linux OS + Docker Container



Manage Oracle Base Database Service

Scale Storage Up, Scale OCPU   =>即使是Base Database，也拥有Scale的基本能力，否则干嘛上云呢

Create Database from Backup从一个已有的备份恢复出一个数据库。Clone a Base Database直接复制一个现有运行中的数据库。 =>前者技术难度更复杂，后者其实很多基础设施都是共享的，变化时才切出来分支嘛

Enable Data Guard

Data Guard 的目标是“灾备和高可用”；Active Data Guard 的目标是在灾备基础上，让 Standby 数据库保持实时同步的同时还能对外提供只读查询服务，并提供自动块修复等高级功能。=>花几百万买个备份待机太浪费了，于是增强功能



Patch and Upgrade : OS => Gird Infrastructure => Database home

Run precheck => Apply

>  自底向上、先检查后执行
>
> OS：Linux 本身，内核、库、安全补丁
>
> Grid Infrastructure：Clusterware、ASM、RAC 相关组件
>
> Database Home：Oracle 数据库二进制文件和补丁

=> 对一个Base Database的操作其实也就是 扩展CPU，备份，打补丁版本升级这么几个而已，客户询问主要也就这三个场景



## Exadata Database Service(ExaDB) 20260615

Database Home => Grid Infrastructure Home => Virtual Machines in Exadata VM Cluster =>Exadata Infrastructure 

> Exadata Database Machine（简称 Exadata） 是 Oracle 推出的一体化数据库平台（Engineered System，软硬件协同设计系统），专门针对 Oracle Database 优化设计，集成了计算、存储、网络和软件栈，主要用于运行高性能、高可用性的企业级数据库。
>

=>硬件层面上，Exadata 的 Storage Cell 不仅是存储设备，而是带有 CPU、内存和 NVMe 的独立存储服务器，可以在存储层执行 Smart Scan 等计算逻辑；DB Server 与 Storage Cell 之间通过支持 RDMA 的高速网络通信，由 RDMA (Remote Direct Memory Access)网卡直接完成内存间的数据搬运(DMA)，减少 CPU 和协议栈开销；Storage Cell 内部使用大量 NVMe Flash 作为 Smart Flash Cache，对热点数据提供远高于传统磁盘的访问速度。



 Exadata Database Machine

> 传统的 Exadata Database Machine（客户机房里的 Exadata）本质上就是运行在 Bare Metal 上的。
>
> ```
> Oracle Database
>       ↓
> Oracle Linux   =>OS为Oracle Linux
>       ↓
> Physical CPU / Memory / NIC
>       ↓
> Exadata Hardware   =>不同于Dell这类通用计算机，专为DB设计的
> ```
>
> 没有VMware ESXi, Hyper-V这种 Hypervisor 层。
>
> =>对于传统的 Exadata 来说，通常可以这么理解：一个物理服务器（Node）对应一个 Linux 操作系统实例。

 Exadata VM Cluster

> OCI 上的 Exadata VM Cluster **底层存在 Hypervisor/虚拟化层**，这是云服务实现资源隔离、弹性扩缩容和多租户共享的基础。与传统 Exadata Database Machine 的 Bare Metal 架构不同，数据库运行在 VM 中。
>
> 不过，这种虚拟化并不是传统 VMware ESXi 那种通用虚拟化模式。Oracle 针对数据库场景进行了专门优化，通过 SR-IOV、RDMA Virtualization、设备直通（Passthrough） 等技术，使 VM 能够近乎直接访问 Exadata 硬件资源。
>
> 因此，虽然 Exadata VM Cluster 运行在虚拟化环境中，但数据库仍然能够充分利用 Exadata 的核心能力：
>
> - Storage Cell：存储节点拥有独立 CPU 和内存，可执行 Smart Scan 等存储层计算；
> - RDMA 网络：支持内存到内存的高速数据传输，显著降低 CPU 和协议栈开销；
> - NVMe Flash Cache：为热点数据提供超低延迟、高 IOPS 的访问能力。
>
> 正因为关键的数据路径仍然建立在 Exadata 专用硬件之上，所以 Exadata VM Cluster 的性能通常非常接近 Bare Metal Exadata，而明显优于普通云 VM + Block Volume 的架构。
>
> 可以简单概括为：
>
> ```
> Exadata Database Machine
> = Oracle DB + Bare Metal Exadata
> 
> Exadata VM Cluster
> = Oracle DB + Lightweight Virtualization + Bare Metal Exadata
> ```
>
> 两者最大的区别在于是否引入虚拟化层，而 Exadata 的核心硬件能力（Storage Cell、RDMA、NVMe Flash）在两种架构中都得到了保留。

=>VM Cluster 是 Exadata 专有的资源抽象层（也可以理解为同一套 Exadata 中的资源隔离单元），用于承载 Oracle RAC、Grid Infrastructure、ASM 和多个数据库；而 Base Database Service 没有 VM Cluster 这一层，数据库直接运行在 DB System 上。

Exadata Hardware Rack

> Exadata Hardware 不是一台机器，而是一整套机柜级系统（Rack）
>
> ```
> +--------------------------------+
> | Database Server 1             |
> | Oracle Linux                  |
> +--------------------------------+
> 
> +--------------------------------+
> | Database Server 2             |
> | Oracle Linux                  |
> +--------------------------------+
> 
> +--------------------------------+
> | Storage Cell 1                |
> | Oracle Linux + Cell Software  |
> +--------------------------------+
> 
> +--------------------------------+
> | Storage Cell 2                |
> | Oracle Linux + Cell Software  |
> +--------------------------------+
> 
> +--------------------------------+
> | Storage Cell 3                |
> | Oracle Linux + Cell Software  |
> +--------------------------------+
> 
> +--------------------------------+
> | RDMA Switch                   |
> +--------------------------------+
> ```
>
> =>每个物理节点对应一个 Linux
>
> 一个 Exadata Rack = 多个运行 Oracle Linux 的 Database Server + 多个运行 Oracle Linux 和 Cell Software 的 Storage Cell + 高速 RDMA 网络组成的数据库专用集群。

Exadata Infrastructure Maintenance 

> OCI 中的 Exadata Infrastructure Maintenance 是对 Exadata 底层硬件平台进行滚动维护和升级的过程，主要包括 Database Server、Storage Cell、RDMA/RoCE 网络交换机、ILOM 及相关 Firmware 和 Exadata System Software 的更新，不涉及数据库软件本身。OCI 通过 Rolling Maintenance 方式逐节点升级，在 RAC 和 ASM 的支持下通常无需业务停机。用户可以配置 Maintenance Window（维护窗口），指定 Oracle 执行维护的时间段，例如每周固定时段或自定义时间，以尽量降低维护对业务的影响。

Multi-VM 

> Multi-VM 是 OCI Exadata 的多租户架构能力，允许在同一套 Exadata Infrastructure（Exadata Rack）上创建多个相互隔离的 VM Cluster。各 VM Cluster 共享底层的 Storage Cell、RDMA 网络和 NVMe Flash 等 Exadata 硬件资源，但拥有独立的 Grid Infrastructure、RAC、Database Home、OS 环境和网络配置，实现软件栈和计算资源的逻辑隔离。
>
> 引入 Multi-VM 的主要目的是提高 Exadata 资源利用率并满足多租户需求。例如生产、测试和开发环境可以部署在不同的 VM Cluster 中，多个业务团队也可以共享同一套 Exadata 硬件而互不影响，同时支持不同数据库版本的独立维护和升级。

Exadata Cloud@Customer

> Exadata Cloud@Customer（ExaCC）是在客户数据中心部署 Exadata Rack，但由 Oracle 以云服务方式提供和管理的解决方案。客户获得与 OCI Exadata 类似的云化体验和 Exadata 性能，同时满足数据本地驻留和合规要求。
>
> ```
> 客户机房
> │
> ├── Exadata Rack
> │      ├── DB Server
> │      ├── Storage Cell
> │      └── RDMA Network
> │
> └── OCI Control Plane
>         (Oracle Cloud)
> ```

=>Oracle的其他服务通过FastConnect与客户本地机房连接



Oracle Grid Infrastructure

> Oracle Grid Infrastructure（GI） 是 Oracle 提供的一套基础设施软件，用于管理数据库服务器集群、高可用性和共享存储。它是 Oracle Real Application Clusters（RAC）和 Oracle Restart 的基础组件。
>
> Grid Infrastructure 主要由两个核心部分组成：
>
> | 组件                                      | 作用                                              |
> | ----------------------------------------- | ------------------------------------------------- |
> | Oracle Clusterware                        | 管理整个集群，节点通信、故障切换、资源管理        |
> | Oracle Automatic Storage Management (ASM) | Oracle 自带的卷管理和文件系统，负责管理数据库存储 |
>
> Oracle Database 负责数据处理，ASM 负责存储管理，Clusterware 负责高可用与集群管理，而 Grid Infrastructure 则将这些能力整合成一个统一的平台，为单机和 RAC 环境提供可靠的运行基础。

Patch & Upgrade

> Patch 是在同一版本内修复 Bug、漏洞和性能问题；Upgrade 是升级到新的数据库版本，引入新功能并升级数据字典。



## Heat Wave MySQL Technical Overview 20260709

=>MySQL HeatWave基本可以理解为Oracle为了吸引原本使用 MySQL的用户，在保证MySQL本来的事务处理（OLTP）的基本功能基础上通过加了HeatWave Cluster这一层新的组件，使它具有了实时分析（OLAP）能力，原本客户需要MySQL上存储数据，通过ETL清洗数据到专门实时分析（OLAP）能力的平台如Snowflake，进行BI，现在MySQL HeatWave将这个一体化了。

```
                 Application
                       │
                MySQL Protocol
                       │
             +-------------------+
             |    MySQL Server   |
             |-------------------|
             | SQL Optimizer     |
             | InnoDB (OLTP)     |
             +-------------------+
                │            │
      OLTP SQL  │            │ OLAP SQL
                │            ▼
                │    +----------------------+
                │    |   HeatWave Cluster   |
                │    | 内存列式分析引擎        |
                │    | Massive Parallel     |
                │    +----------------------+
                │
        Transaction Data
```

> MySQL Server 仍然是数据库的"大脑"，负责接收所有 SQL、优化和调度。InnoDB 负责事务处理（OLTP）。HeatWave Cluster 是外挂的高性能分析计算引擎，保存从 InnoDB 加载的数据副本到内存中，专门执行分析型查询（OLAP）。SQL 是否交给 HeatWave 执行，由 MySQL Optimizer 自动决定，应用程序通常无需修改。这样才能真正做到“一套 MySQL，同时支持 OLTP 和 OLAP”。

=>相对于 MySQL，Oracle Database 原本就具有非常强的 OLAP 能力

=>Heat Wave MySQL修改了MySQL的源码，但不是完全重写

HeatWave  MySQL = MySQL Enterprise Edition + HeatWave 分布式内存分析引擎 + 云服务能力。

```
MySQL HeatWave
│
├── 组件（Components）
│     ├── MySQL DB System
│     └── HeatWave Cluster
│
└── 功能（Features）
      ├── Query Accelerator
      ├── Lakehouse
      ├── AutoML
      ├── Vector Store
      ├── GenAI
      └── Autopilot
```

**MySQL HeatWave Lakehouse**

> Oracle 发现很多客户的数据并不全在 MySQL 里，而是大量存放在 OCI Object Storage、AWS S3、Azure Blob 等对象存储中。如果还要求客户先做 ETL，再导入数据库，成本和复杂度都会增加。
>
> MySQL HeatWave Lakehouse = 让 MySQL 能直接分析存放在对象存储（Object Storage）里的海量数据，而不用先导入数据库。

=>数据虽然没有经过 MySQL Server 的存储层（InnoDB），但还是需要MySQL来调度到HeatWave Engine，然后去读取Object Storage进行分析

=>MySQL HeatWave Lakehouse 的目标之一，就是进入原本由 Snowflake、Databricks、BigQuery 等 Lakehouse/Data Warehouse 占据的市场，与它们竞争。

```
客户端
    │
    ▼
MySQL（项目经理）
    │
    ├── 普通表 → InnoDB
    │
    └── External Table
            │
            ▼
      HeatWave（施工队）
```

**MySQL HeatWave Autopilot**

=>MySQL HeatWave Autopilot 的目标就是把许多原本依赖经验丰富 DBA 的性能调优工作自动化(判断 SQL 是否适合并行,优化 JOIN 顺序...)，利用机器学习和统计分析替代人工决策，其设计理念与 Oracle Autonomous Database 的 "Self-Driving Database" 非常相似，但两者自动化的对象和范围有所不同。

=>DBA是不是也没有前途了啊，至少就业市场缩小？

=>创建一个MySQL HeatWave instance，通常在private subnet，同时要创建一个compute instance作为跳板机去连接它



## NoSQL Database Service Technical Overview 20260712

Oracle 对标 DynamoDB 等云原生 NoSQL 服务的解决方案，用于承载需要高并发、低延迟且数据模型灵活的业务。

> 关系型数据库（RDBMS）以数据关系（Relation）为中心，采用规范化（Normalization）的数据模型，**先定义数据之间的关系，再存储数据**。它强调数据一致性（ACID）、完整性约束和复杂查询能力（**如 JOIN**、聚合、多表事务），适合核心业务系统，如订单、支付、ERP、CRM 等。

> NoSQL 数据库以水平扩展（Scalability）和高性能（High Performance）为中心，数据模型围绕应用的访问模式设计，**每条记录尽量独立**，避免跨节点关联操作。它通过数据分片（Sharding）、复制（Replication）等机制实现海量数据存储和高并发访问，适合互联网场景下的用户画像、Session、缓存、日志、IoT、实时推荐等业务。

> 现代大型系统通常采用多数据库架构，根据不同业务场景选择最合适的数据存储：
>
> - 关系型数据库：核心交易、订单、支付、库存、财务等需要强一致性的业务。
> - NoSQL 数据库：用户画像、缓存、会话、日志、消息、实时分析等需要高并发、低延迟和大规模扩展的业务。

=>NoSQL Database Service 某些简单的SQL语句还是能够实现的。所以NoSQL 理解为Not Only SQL更合适。另外NoSQL Database的Data Model有很多类型，其中Oracle采用了Table这种形式，更方便从关系型数据库过来的人理解，但底层仍然是一个分布式 Key-Value 存储。

=>关系数据库是"关系优先"（Relation-first），围绕JOIN，ACID来设计，而NoSQL 是"键优先"（Key-first）,聚焦于如何最快找到这条数据（Key）.

=>至于NoSQL Language SDKs, Oracle肯定优先JAVA的嘛

## OCI Database Management Service 20260714

=>OCI界面上 Observability & Management => Database Management, 在具体某个Database上还需要enable Database Management，可以选择Full Management （收费）和Basic Management（免费）, 然后你就可以在Database 界面看Performance Hub了。在Database Management可以可以统一管理整个数据库集群Fleet Management。

> **OCI Database Management Service（OCI 数据库管理服务，简称 DMS）** 是 Oracle Cloud Infrastructure (OCI) 提供的一项托管数据库管理服务，用于统一监控、管理、诊断和优化 Oracle 数据库。它为 DBA（数据库管理员）提供一个集中式控制台，无需部署和维护额外的管理服务器即可管理整个数据库集群。

=>Database Management Service 是 Oracle 托管的区域级（Regional）服务，运行在 Oracle 管理的服务基础设施中，而不是部署在客户自己的 VCN 中。对于部署在 OCI 私有 VCN 中的数据库，由于 Database Management Service 无法直接访问客户 VCN，因此需要在客户的 VCN 中创建 **Database Management Private Endpoint**。该 Private Endpoint 在客户 VCN 中提供一个私有 IP，作为 Database Management Service 访问数据库的入口，使所有通信都通过 OCI 内部私有网络（Oracle Backbone） 完成，而无需经过公网。对于部署在 On-Premises（本地数据中心） 或 其他云环境 的 Oracle 数据库，由于不存在 OCI VCN 中的 Private Endpoint，因此通常需要安装 Oracle Cloud Agent + **Oracle Management Agent**（根据部署方式，也可能仅安装 Management Agent）。Management Agent 会主动与 OCI 服务建立安全连接，将数据库的监控和管理数据上传到 Database Management Service。

> OCI Database Management 可以看作是 **Oracle Enterprise Manager** 在 OCI 云上的轻量级托管版本，保留了核心数据库管理能力，同时免去了部署和维护管理平台的复杂性，特别适合以 OCI 为主或采用混合云架构的企业。
>
> 主要区别就是Oracle Enterprise Manager (OEM)需要用户行部署和维护，用于大规模本地数据中心或高度定制化环境

启用了 OCI Database Management Full Management，无需登录数据库服务器即可查看 AWR 报告；在 Performance Hub 中结合 AWR、ASH、Top Activity 和 SQL Monitoring 进行综合分析；导出 AWR 报告用于性能诊断和问题排查。这使得 DBA 可以直接在 OCI 控制台完成大部分性能分析工作。



> AWR Report（Automatic Workload Repository）：AWR 是 Oracle 自动生成的数据库性能报告。反映数据库整体负载。
>
> Active Session History（ASH）：Oracle 数据库的活动会话历史记录。它会每秒钟采样一次（默认），记录数据库中所有正在工作的 Session（Active Session）。
>
> SQL Tuning Advisor：Oracle 自带的SQL 自动优化专家。输入一条 SQL输出如何优化这条 SQL。
>
> 可以用一个简单的比喻来理解：
>
> - **AWR Report**：看整个城市一天的交通统计（宏观分析）
> - **ASH**：看每一辆正在行驶的汽车（微观分析）
> - **SQL Tuning Advisor**：根据拥堵情况给出优化建议（解决方案）
>
> **在日常 DBA 工作中，这三者通常是连续使用的：AWR 发现问题 → ASH 定位问题 → SQL Tuning Advisor 提供优化方案。这种组合也是 OCI Database Management 的 Performance Hub 中最核心的性能诊断流程。**

```
数据库变慢
      │
      ▼
AWR Report
（发现整体变慢）
      │
      ▼
ASH
（定位是哪几个 Session、SQL 出问题）
      │
      ▼
SQL Tuning Advisor
（分析具体 SQL 并给出优化建议）
      │
      ▼
创建索引 / 更新统计信息 / 调整执行计划
      │
      ▼
数据库恢复正常
```

> SQL Plan Management（SPM，SQL 执行计划管理） 是 Oracle Database 的一项功能，用于保证 SQL 执行计划的稳定性，避免因为优化器（Optimizer）选择了新的执行计划而导致 SQL 性能突然下降。SPM 的核心概念就是 SQL Plan Baseline（执行计划基线）。可以把它理解为：一份经过验证、允许使用的执行计划白名单。

=>SQL Plan Management 相当于给 SQL Tuning Advisor（或者更准确地说给 Optimizer）画了一条红线：新的优化方案不能直接在生产环境生效，必须经过验证，证明性能确实更好，才能加入 SQL Plan Baseline 并被正式采用。



# SME training

## Bare Metal Provisioning (BMP) 20260114

**HoPS** is the first and most fundamental OCI service that securely **provisions bare metal hardware** from a zero-trust state and prepares it for use by higher-level OCI cloud services and customers.   =Host Provisioning System？

=> 配置裸机，清除并重新配置许多固件，如BIOS，SmartNIC ，ILOM 

SmartNIC 负责网络与隔离，BIOS 负责主机启动，ILOM 负责带外管理与硬件健康，HoPS 会在零信任前提下统一清理和重置它们，确保裸金属主机的安全与可信

HoPS uses a strict state-machine-driven workflow to securely wipe, configure, validate, and provision bare metal hosts from a zero-trust state, ensuring only clean and healthy hardware is handed off to Compute or SCCP.

=>HoPS 也会暂时性载入Live Image,但本质上它是为了干活一次性的、**内存里**的 Linux 工具环境，而OCI Compute OS载入的image由客户控制，存储在本地盘中。



=>service teams还开发了一套 Hops CI/CD Design， 一个无人值守、可观测、可回滚、可扩展的发布平台



> - 介绍 OCI 里 HOPS/BMP（Host Provisioning / Bare Metal Provisioning） 的定位：介于数据中心上架与 Compute 控制面之间，负责把新到的服务器安全擦除、固件/配置更新、压力测试后交付给后续系统使用。
>
> 从“机架到站”到“可分配”的主流程（Happy Path）：
>
> 1. 机架到站/上电，服务器物理信息先进入 Storekeeper（物理元数据/库存系统）。
> 2. Storekeeper 把主机“交给” HOPS，开始自动化 provisioning。
> 3. HOPS 按硬件“信任链”推进擦除与初始化（会议里描述为：先 RoT，再到 ILOM/BMC 等，再到网卡/磁盘等），确保交付前无前租户残留、固件到位、机器可用。
> 4. 完成后把主机交接到 Compute Control Plane（C4PO） 等后续系统，进入可供分配/售卖的路径。
>
> 状态机与操作红线（最重要的“别踩坑”）：
>
> - 常见状态：waiting → wiping progress → ready → allocated，失败则进入 repair。
> - allocated = 高风险状态：可能已经挂了客户实例；即使有防护也不是绝对，操作前务必去 C4PO 等确认实例/走变更流程。会议里明确说“连 HOPS 工程师也不会随便动 allocated”。
>
> 控制面/数据面与服务分工（用于排障定位）：
>
> - HOPS service（控制面）：编排 provisioning 工作流、生成/调度各个 jobs（你在 UI 里看到的 job 链）。
> - HOPS worker（数据面）：执行具体 job 的“重活”（通过 gateway 连接硬件组件并操作）。
> - Host service（数据面的一部分）：部分步骤在服务器启动的 Linux 环境里执行（会议提到该服务偏 Python/Linux）。
> - HOPS gateway：提供连到 ILOM/RoT/网卡等组件的“连接通道”，连接失败会表现为 provisioning 失败回传给 worker。
> - FRS：只负责分发固件包/二进制，不负责实际“应用固件”。
>
> 工具与日常使用：
>
> - Monocle UI：看主机状态、job 编排可视化、失败点、日志链接、rack 视图、近期 provisioning 活动趋势等。
> - HOP CLI + all-proxy + PAC 代理配置：访问/操作相关系统的前置；复杂筛选（如 not equals）更适合用 CLI；UI 若缺筛选可下载 CSV 再过滤。
>
> 发布/变更（Shepherd）：
>
> - 通过 Shepherd/DevOps 做分 realm/region 的分批发布；基础设施与应用发布通常分开；生产变更通过变更单推进（会议里提到发布可能跨两周逐步铺开）。
>



## Remote Site Connectivity(RSC) 20260115 

Connecting Customer Location to Oracle Cloud: Public internet, IPSec VPN, FastConnect

=> FastConnect不走互联网

FastConnect Peering 用于给客户通过internet去连接OCI的公共服务如Object Storage. 有Private Virtual Circuit, Public Virtual Circuit之分，前者用于客户管理VCN资源，后者用于连接OCI的公共服务

Dynamic Routing Gateway => DRG

BGP is a protocol that exchanges routing information between different networks (autonomous systems).

FC Network Hardware Components

介绍了FC Architecture, Control Plane, Data Plane

> Juniper Device 指的是 Juniper Networks（瞻博网络） 公司生产的网络设备。Juniper Device ≈ 网络设备厂商 Juniper 的路由器 / 交换机 / 防火墙

VCN Peering, remote peering business case用得不是那么多   => 不同 VCN 默认是 完全隔离的,VCN Peering 让它们 不经过公网、不走 Internet 直接通信

> backbone（骨干） 指的是 网络中的核心传输部分，负责承载和转发大量数据流量。



FastConnect Overview：

FastConnect 是一条从你本地数据中心到 OCI 的专用物理线路（专线），不走公网。

```
Internet VPN = 走公网 + IPSec加密
FastConnect = 专线直连 + 不走公网
```

两种 Peering 模式：

1. Private Peering：可以理解为把 OCI 变成你数据中心的一个分支机房。
2. Public Peering：通过专线访问 Oracle 公共服务，不走互联网。

FastConnect 本身 不提供加密。它是物理专线 + BGP 路由。但也可以额外要求在 FastConnect 之上再跑 IPSec。

> Public Peering 是从本地数据中心通过 FastConnect 专线访问 OCI 公共服务。
> Service Gateway 是在 OCI VCN 内部私网访问 OCI 公共服务。

几个重要概念：

1. Cross-Connect 是你设备和 Oracle 设备之间的一根物理光纤连接。只是物理连接，没有建立路由。

2. Virtual Circuit 是在物理链路上创建的一个逻辑通道。建立 BGP 会话。

3. DRG 是FastConnect 的流量进入VCN的大门。



Site-to-Site VPN Overview:

**IPSec** 使用加密算法（如 AES、SHA 等），在公共互联网之上建立一条安全的“虚拟专线”。它工作在 OSI 第三层（网络层），通过对 IP 数据包进行加密，实现站点之间的安全通信。=>加一个新IP头，原始内部 IP 也会被加密

=>IPSec 就是利用公网，在两个局域网之间建立一条加密隧道，两端由网关设备负责加密和解密。

=>在OCI架构中，CPE 和 DRG 两端形成 IPSec Tunnel，双方各自负责本端的加密与解密。

而 **TLS** 主要用于单个应用的数据加密。简单来说：IPSec 是对整个网络流量进行加密，TLS 是对某个具体应用的数据进行加密。

**MPLS** 不经过公共互联网，而是运行在运营商内部的 MPLS 骨干网络之上。它默认不提供加密功能，而是通过标签转发和逻辑隔离来区分不同客户的流量。相比之下，IPSec 属于基于公共互联网的加密隧道技术。

Remote Peering Management

Remote Peering 是通过 DRG 上的 RPC 连接不同 Region 的 VCN，流量通过 Oracle 私有骨干网络传输，实现跨 Region 私网通信。

RPC（Remote Peering Connection） 是DRG 上的一个特殊 Attachment。



## Internal Oracle Database(IOD) 20260120 

IOD（Internal Oracle Database） 是 OCI 内部使用的、最高级别（Tier-0）的数据库托管服务团队，专门为 OCI 各个云服务 提供统一、集中、托管的 Oracle 数据库能力。

一个 IOD 数据库（CDB + 所有 PDB），通常由 3 个成员组成一个 Data Guard 集合。

=>**VM**：共享租赁公寓, **Bare Metal**：独栋别墅.   因为对延迟稳定性有要求，IOD 大量用 Bare Metal

RMAN ( Recovery Manager ) ：IOD Databases backup is taken using RMAN

Grafana ：Monitoring the IOD setup for troubleshooting and identifying any issues that are causing impact to the IOD databases 

=>Grafana 几乎用于大部分OCI服务



Architecture Overview：

> ### 1.整体数据库架构
>
> Oracle Multitenant 架构：CDB + PDB
>
> ```
> CDB
> ├── PDB1
> ├── PDB2
> └── PDB3
> ```
>
> 一个数据库是 Container Database (**CDB**)
>
> CDB 里面包含一个或多个 Pluggable Database (**PDB**)
>
> =>CDB只有系统级元数据，业务scheme在PDB里
>
> 
>
> ### 2.Data Guard 三成员架构
>
> 每个数据库通常有 三个成员：Primary，Standby，Bystander
>
> 🔹 PRIMARY：接受读写请求，客户端真正连接的节点
>
> 🔹 STANDBY：物理备库，PRIMARY 故障时自动接管，Data Guard 自动切换
>
> 🔹 BYSTANDER：作为“第三保险”，当 PRIMARY + STANDBY 同时出问题时接管，可以升级为 PRIMARY 或 STANDBY
>
> =>Data Guard 是 Oracle 数据库内部的一种复制机制，它分别运行在 Primary 和 Standby 实例中，并通过网络协同工作，从而在多台服务器之间实现实时数据同步。
>
> ```
> 服务器 A
> └── Oracle Instance (Primary)
>   └── Data Guard 发送 redo
> 
> 服务器 B
> └── Oracle Instance (Standby)
>   └── Data Guard 接收并应用 redo
> ```
>
> 
>
> 
>
> ### 3.物理部署模式
>
> 根据服务类型有两种部署方式：
>
> 🔹 REGIONAL 模式：三个成员分布在 不同 Availability Domain (AD)
>
> 🔹 AD Local 模式：三个成员在 同一个 AD，但位于不同物理机架
>
> 
>
> ### 4.Observer 架构（自动故障切换核心）
>
> Observer 是一个监控进程，负责监控 PRIMARY，当 PRIMARY 挂掉时自动触发 Failover
>
> Observer 监控的数据库不在自己所在的 AD，每个数据库有 两个 Observer，处于Active / Passive 状态
>
> =>Observer 通常运行在独立的第三台主机上，用于监控 Primary 并在满足条件时自动触发 Failover；它属于 Data Guard Broker 框架的一部分，而不是核心的 Data Guard 复制机制。
>
> 
>
> ### 5.客户端连接流程
>
> Oracle Listener是数据库主机上的一个网络监听进程它监听多个端口。
>
> =>Kiev 通过 Listener 的 1521 端口连接到 PDB（业务数据库），而 Data Guard Observer 通过 1522 端口连接到 CDB Root（实例级数据库） 用于监控和故障切换。
>
> =>用户通常通过 Web API 访问部署在 Public Subnet 中的应用服务器。该应用服务器内部比如集成 Java JDBC 驱动。当需要访问数据库时，应用服务器会通过 TCP 建立一个到 1521 端口的 socket 连接，连接位于 Private Subnet 中的 Oracle 数据库。1521 端口本质上是一个 TCP 端口，其上运行的是 Oracle Net（SQL*Net）协议用于实现客户端与数据库之间的通信。
>
> ```
> User Browser
> ↓ HTTPS (443)
> Web / App Server (Public Subnet)
> ↓ TCP 1521
> Oracle Database (Private Subnet)
> ```
>
> =>登录数据库所在实例时，我们实际上登录的是一台 Linux 服务器。Oracle Database 作为一组后台进程和内存结构运行在该操作系统之上，负责管理数据文件和客户端连接。
>
> 
>
> ### 6.备份架构
>
> 备份服务器是 ZFS Volume，通过 NFS Export，挂载到数据库主机
>
> =>ZFS 的全称是Zettabyte File System，最初由SUN开发，后背Oracle收购，是一个为超大规模、高可靠性存储设计的高级文件系统。注意与本质是网络文件共享协议的NFS相区别。 底层使用 ZFS 文件系统、并对外运行 NFS 服务进行共享的主机，就是一台 NFS 服务器；ZFS 负责存储，NFS 负责通过网络访问。
>
> RMAN 负责生成数据库的物理备份文件，这些文件通过 NFS 写入远端 ZFS 存储服务器进行持久化保存。
>
> =>真正执行备份动作的是**RMAN**（Recovery Manager），通常在Standby 上跑 RMAN，这样不影响 Primary 性能
>
> ```
> Primary  ← redo →  Standby
>                ↓
>              RMAN 备份
>                ↓
>              NFS / ZFS
> ```
>
> =>Data Guard 像实时镜像服务器，RMAN 像定期拍快照并保存历史版本。Data Guard 保证数据库“现在不宕机”，RMAN 保证数据库“出问题还能回到过去”。
>
> 
>
> ### 7.完整架构逻辑图
>
> ```
> Client (Kiev)
> ↓
> Oracle Listener (1521)
> ↓
> PRIMARY (CDB → PDB)
> 
> Data Guard:
> PRIMARY
> ↕
> STANDBY
> ↕
> BYSTANDER
> 
> Observers:
> AD1 Observer
> AD2 Observer
> 
> Backups:
> Database Host
> └── RMAN
>    ↓ 写备份文件
> ↓ NFS mount
> Backup Server (ZFS)
> 
> ```



## Workload Protection(WLP) 20260122 

> 主要在介绍 OCI Cloud Guard Instance Security / Workload Protection（简称 CGIS/WLP） 这个“主机安全扫描”服务的定位、工作方式和架构流程，面向外部客户和 OCI 内部（各个 realm）都有不同使用方式。
>
> 要点总结如下：
>
> 1. 产品是什么、做什么
>
>    - WLP/CGIS 是 Cloud Guard 里的一个“配方/能力（recipe）”，用于 扫描 OCI 实例（主机），属于“inside-out scanning”（**在实例内部装代理**来采集安全信息）。
>
>    - Cloud Guard 本身可免费开通，但 CGIS/WLP 这个 host scanning recipe 是付费的（外部客户场景）wlp-session1-transcript.txt。
>
>    - 该产品的职责是 检测漏洞/威胁并生成问题（finding/problem），但不负责自动修复，是否修复由客户决定；它“只检测，不响应”wlp-session1-transcript.txt。
>
> 2. 控制面与数据面分工
>
>    - WLP/CGIS 只有数据面（data plane）能力，它不自带控制面；其控制面是 Cloud Guard（也叫 CSPM：Cloud Security Posture Management）。
>
>    - 客户与 Cloud Guard（控制面）交互，Cloud Guard 再把相关请求/配置下发到 WLP 数据面执行wlp-session1-transcript.txt。
>
> 3. Onboarding（接入）和 Agent（代理）怎么工作
>
>    - 外部客户：在 Cloud Guard 里选择 CGIS recipe 后，系统会在租户下的实例上 安装 WLP Agent，Agent 将安全遥测（telemetry）发送到数据面；数据面分析后把问题回传到控制面展示。
>
>    - 内部客户（OCI 内部租户）：由于各 realm 有强制的合规/安全姿态要求，内部租户会被自动接入，内部客户“没有选择权”；Cloud Guard 会识别内部租户并自动为其启用 WLP/CGIS。
>
> 4. Detector Rules（检测规则，DR）的概念与内外部差异
>
>    - Cloud Guard Instance Security recipe 里包含很多 Detector Rules（DR），本质就是“按一定频率在特定 OS/范围上做检查”的规则wlp-session1-transcript.txt。
>
>    - DR 分为 external（外部） 与 internal（内部） 两套：
>      - 内部 DR 更偏向满足 OCI 各 realm 的合规/安全姿态控制，因此不对外暴露；
>      - 外部 DR 仅对外部客户使用；当前两套规则基本互斥。
>
> 5. 技术实现：Agent 基于 osquery
>    - WLP Agent 底层使用 osquery：把主机抽象成“可用 SQL 查询的数据库”，DR 里核心通常是一段 SQL `select ...` 查询，用来采集安全相关信息并回传。
>
> 6. 高层架构与数据流（从采集到出问题单）
>
>    - 控制面通知数据面租户已接入；数据面组件负责授权、下发任务、收集结果，把结果写入流（stream）并由处理器评估；发现问题后再上报wlp-session1-transcript.txt。
>
>    - 外部客户的 finding 回到 Cloud Guard；内部的 finding 进入 Security Central（OCI 内部集中安全运营平台）



Cloud Security Posture Management（CSPM，云安全态势管理）是一类用于持续评估、监控和改进云环境安全配置的安全能力/解决方案。   

Cloud Guard = OCI 原生 CSPM

=>但OCI的CSPM只是detect问题，而不自动修复他们

CGIS（Cloud Guard Investigation Service）：Cloud Guard 的调查与分析能力（偏 SOC / SecOps）

WLP（Workload Protection）： 工作负载层面的安全防护（偏运行时 / 预防），覆盖对象：Compute（VM） =>类比成云实例的杀毒软件

CSPM主要作用于 Control Plane， WLP 主要作用于 Data Plane。

> WLP 负责在实例里发现安全问题，Cloud Guard 负责把这些问题集中管理、分析并触发告警或响应。

=>也用Grafana



## Autonomous Database Service(ADBS) 20260204

> Oracle Autonomous Database Service（自治数据库服务，简称 ADB）是 Oracle Cloud Infrastructure（OCI）上提供的一种全托管、自运维的云数据库服务。
>
> ADB 通过 Oracle 内置的自动化与机器学习技术，实现了数据库在 部署、运维、调优、扩展和安全 等方面的高度自动化，大幅降低了用户的运维负担。
>
> Autonomous Database 提供多种使用场景对应的类型，例如：
>
> - Autonomous Transaction Processing（ATP）
>   适用于 OLTP、业务系统、事务处理类应用
> - Autonomous Data Warehouse（ADW）
>   适用于数据分析、报表、BI、数据仓库场景

> **在 Oracle 12c 以后，数据库结构大致是这样：**
>
> ```
> CDB（Container Database）
> ├─ PDB1（业务数据库A）
> ├─ PDB2（业务数据库B）
> ├─ PDB3（业务数据库C）
> ```
>
> ### 1️⃣ CDB（Container Database）
>
> - 是数据库引擎本体
> - 负责：
>   - 内存
>   - 后台进程
>   - 数据字典的公共部分
> - 类似“操作系统 + 内核”
>
> ### 2️⃣ PDB（Pluggable Database）
>
> - 真正存放业务数据和对象
> - 每个 PDB 都有：
>   - 自己的用户
>   - 自己的表、索引、Schema
>   - 自己的应用数据
> - 对应用来说：
>   👉 PDB ≈ 一个独立的数据库



> 会议主要围绕 ADBS 在 OCI（Oracle Cloud Infrastructure） 上的网络布局、负载均衡器配置以及核心中台组件展开。以下是该文件的核心内容总结：
>
> ### 1. 核心网络架构 (VCN)
>
> ADBS 在每个区域（Region）的标准部署模式包含 3 个专用的虚拟云网络（VCN） ：
>
> - Service VCN（服务 VCN）：核心网络，承载所有生产服务组件。其子网（Subnet）多达 60-70 个，用于应用、数据库等不同用途 。
>
> - Bastion VCN（堡垒机 VCN）：提供安全的管理接入，允许操作员登录服务器 。
>
> - Mon VCN（监控 VCN）：专门用于模拟客户场景（如私有端点监控）和运行 Canary 监控任务 。
>
> 
>
> ### 2. 负载均衡器 (Load Balancers)
>
> ADBS 部署了多种类型的负载均衡器（LB），具有严格的命名规范和功能区分 ：
>
> - lb-0 to lb-2(Public)：面向外部客户，处理数据库连接请求（如通过 1522 端口） 。
>
> - plb-0 to plb-2(Public)：用于 D-bass 控制平面与 ADBS Broker 之间的内部通信（如执行数据库创建、删除等生命周期管理操作） 。
>
> - alb-0 (Admin LB)：用于内部工具，如 Jenkins 和管理界面（Admin UA） 。
>
> - logrlb-0：负责将各服务器的日志转发至 OpenSearch 进行审计和排错 。
>
> 
>
> ### 3. 核心中间件组件 (Midtier  Components)
>
> 这些是运行在 OCI 实例上的关键服务组件 ：
>
> - Broker (WLS)：ADBS 的“大脑”，负责处理所有业务逻辑和元数据管理 。
>
> - CMAN (Connection Manager)：连接管理器，极度关键。负责 SSL 握手、访问控制列表（ACL）检查并分发连接到数据库 。
>
> - ZEP：通用的虚拟机资源池。根据客户需求动态创建 Docker 容器，运行 OML（机器学习）笔记本或 Cloud SQL 等功能 。
>
> - Metrics Broker：负责收集数据库指标并推送到遥测系统供客户查看 。
>
> - ORDS Broker：提供 REST 数据服务和低代码开发平台支持 。
>
> 
>
> ### 4. 故障排查工具
>
> 主讲人介绍了两个主要的调试工具，以避免工程师直接登录服务器查看原始日志 ：
>
> - Admin UI：基于 Web 的图形化仪表盘，可以查看作业（Job）状态（如数据库创建是否失败）并直接跳转到关联日志 。
> - ADWCLA：命令行工具，功能与 Admin UA 类似，支持通过 Job ID 查询任务详情 

> ADBS 在 VCN 内部署了多种网关，并有明确的职责划分 ：
>
> - Internal NAT Gateway:供私有子网中的中间件访问互联网 。
> - EXTERNAL NAT Gateway：处理来自数据库节点的所有外发（Egress）流量 。
> - Internet Gateway：供管理子网（Admin Subnet）进行外部互联网访问 。
> - Service Gateway：仅用于访问对象存储（Object Storage）的流量 。
> - LPG (Local Peering Gateway)：用于 Service VCN 与 Bastion VCN 之间的私有对等连接，确保操作员可以通过私有通道 SSH 访问内部资源 。

=>NSG 可以针对特定实例（更准确是 VNIC: Virtual Network Interface Card）设定安全规则；Security List（ACL）只能针对整个 Subnet 设定统一规则。

=>ADB 对用户来说是“点几下就能用的数据库服务”，但背后实际上是运行在 OCI 上，由大量基础设施和控制平面服务协同组成的复杂系统。所以ADB不是“一台服务器”, 而是一整套自动化数据库平台。

> ADBS（自治数据库服务）的 Service VCN 架构非常复杂，包含多达 60 到 70 个子网（Subnets）。虽然纪要没有列出全部，但明确强调了这种基于功能划分的子网结构。
>
> 以下是这些核心子网的职责和它们在平台中的角色：
>
> ### 1. App Subnet (应用子网)
>
> - 承载组件：主要运行 Broker (WLS)、CMAN、ORDS 等中间件。
> - 功能：这是整个服务的“业务逻辑层”。比如 Broker 处理元数据和生命周期管理，CMAN处理连接安全。这些组件通常分布在不同的子网中，以实现网络隔离和流量管理。
>
> ### 2. Admin Subnet (管理子网)
>
> - 承载组件：Admin UI（Web 管理界面）、Jenkins、以及操作员使用的各种内部工具。
> - 功能：用于服务的运维和内部管理。它允许授权的人员通过特定渠道访问管理后端。
> - 安全性：虽然它有互联网访问权限，但受到严格的 NSG（安全组）保护，且通常需要通过 Bastion VCN 进行访问。
>
> ### 3. DB Subnet (数据库子网)
>
> - 承载组件：实际的数据库实例（Data Warehouse 或 Transaction Processing 节点）。
> - 功能：这是数据存储的核心。为了安全，这些子网通常是私有的（Private），不直接暴露给互联网。
> - 流量控制：所有进出数据库子网的流量都必须经过 CMAN或特定的负载均衡器进行转发和校验。
>
> ------
>
> ### 补充：为什么需要这么多子网？
>
> 主讲人在文件中提到，之所以有 60-70 个子网，是为了实现极细粒度的隔离和标准化的自动化部署：
>
> - 每类组件专属：例如，会有专门的 `Logger Subnet` 用于日志收集，`Zepp Subnet` 用于运行用户定义的代码容器。
> - 多可用域（AD）覆盖：在拥有多个可用性域（Availability Domains）的区域，每个功能组件可能在每个 AD 都有独立的子网，以确保高可用性。
> - 安全策略的一致性：通过给不同子网分配不同的 Security List (ACL)，可以确保即使一个组件被攻破，攻击者也很难横向移动到其他核心子网。

=>客户的VCN只是入口，ADB正真运行在Oracle托管的内部VCN上

=>**PaaS**（例如 AWS RDS、OCI ADB）提供的是一个平台，你可以在上面构建自己的系统，需要自己设计数据库结构和整体架构。 **SaaS**（例如 Gmail）则是现成的软件服务，用户只需要使用功能，不需要也不能设计底层架构。



## Identity Cloud Service(IDCS) 20260212

> Authentication（认证）= 你是谁？, Authorization（授权）= 你能做什么？

IDCS 是一个基于 OCI 核心服务构建的**多租户** IAM 平台，采用微服务 + Kubernetes + 分区架构 + 主备数据库 + 全链路加密，并依赖 OCI 基础设施组件运行。

20251205 Overview：

> - ## 1. 核心功能与定位
>
>   - 身份与访问管理 (IAM)：IDCS 提供身份管理（用户、组、应用）和访问管理（SSO 单点登录、MFA 多因子认证、OAuth、SAML 协议等）服务。
>   - 服务范围：不仅支持 OCI 内部基础设施服务（如计算、存储、网络），也支持 PaaS、SaaS 以及外部客户的身份验证需求。
>   - 微服务架构：IDCS 包含 14 到 16 个微服务，包括管理服务、SSO、SAML、UI 及报告等。
>
>   ------
>
>   ## 2. 部署与技术架构
>
>   - Service Cell 架构：IDCS 采用“服务单元 (Service Cell)”模式，在每个区域（Region）内部署。大区域可能有多个 Service Cell，而较小的 Realm（如 OC40/50）通常只有一个。
>   - 底层技术栈：
>     - 容器化：部署在 OKE (Oracle Container Engine for Kubernetes) 上，并使用 Istio 和 Envoy 构建 Service Mesh（服务网格）进行流量管理和 SSL 终止。
>     - 数据库：使用 Oracle 数据库（OC1 使用 Exadata，其他区域通常使用 ADBS/自主数据库），设有主库和本地备库。
>     - 缓存与流量控制：使用 Oracle Coherence 作为内存缓存，并逐步从 Oracle Traffic Director (OTD) 迁移到更现代的流量控制架构。
>   - 容灾机制 (DR)：提供本地 DR 和跨区域 DR，当主区域故障时可执行 DR 故障转移。
>
>   ------
>
>   ## 3. 运维与流程规范
>
>   - 培训计划：包括每周培训、工作坊认证，后续将涵盖监控（利用 T2/Grafana 画板和 Lumberjack 日志）以及排错实操。
>   - 变更管理 (CM)：工程师通过 Shepherd 平台执行不同微服务的部署和变更操作。
>   - 安全合规：强调生产环境不鼓励创建本地用户，所有操作员需通过 BMC Operator 租户进行联邦登录（Federated Login）以降低安全风险。
>
>   ------
>
>   ## 4. 关键依赖关系
>
>   - 强依赖项：IDCS 的运行依赖于 DNS、计算资源 (Compute)、存储 (Storage/Block Storage)、网络 (VCN/Subnets) 及底层数据库。



> 根据会议纪要，**服务单元 (Service Cell)** 的核心定义和特点如下：
>
> - 在地理分布上，虽然每一个地区都会部署 IDCS，但**服务单元是该地区内最小的完整部署实体** 。
> - 在规模较大的地区（如 OC1 中的 Phoenix 或 IAD），由于需要服务更多的客户，同一个地区内会存在多个服务单元 。
> - 每个服务单元都是一个功能完备的服务群，包含一个独立的虚拟网络（VCN），内部集成了 14 到 16 个微服务，并拥有自己独立的 Kubernetes (OKE) 集群、数据库、负载均衡器和网络子网 。
> - 这种架构允许系统通过增加单元数量来扩展容量，同时也起到隔离作用。在 OC40 或 OC50 等较小的环境中，一个地区通常只部署一个服务单元来满足需求 。
> - 从管理角度看，每个服务单元在 OCI 控制台中通常对应一个特定的隔离舱 (Compartment)，其名称代表了该单元的身份 。

IDCS Architecture：

> 以下是对该架构图信息的分类总结：
>
> ### 1. 核心分层架构
>
> 架构被划分为两个平行的主要平面，均运行在 OCI 的区域（Region）内：
>
> - 控制面 (Control Plane): 主要负责管理、监控和追踪。包含 Web 层、应用层（Metrics, Tracing, UI）以及 EMCC（Enterprise Manager Cloud Control）子网。
> - 数据面 (Data Plane): 核心业务处理逻辑所在地。包含 DMZ 层、Web 层、应用层（负责 OAuth, SSO, SAML 等核心身份功能）、缓存层（Cache）以及最底层的数据层（Exadata 数据库）。

=>图中明确将架构划分为左侧的 Control Plane (控制面) 和右侧的 Data Plane (数据面)。这种物理或逻辑上的隔离实现了管理职能与核心执行职能的隔离。基于零信任原则，即便是两者之间的通信，也必须经过https端口。

> ### 2. 网络与访问控制
>
> - 外部进入: 流量通过 Internet Gateway 进入。使用了负载均衡器（LB），部分链路强制要求 mTLS（双向 TLS 加密）以增强安全性。
> - 运维访问: 设有专门的 Service Operator 路径，通过 Bastion VCN（堡垒机）并利用 LPG（本地对等连接网关）进行跨 VCN 的安全管理。
> - 出口流量: 内部组件通过 NAT Gateway 访问互联网，或通过 Service Gateway 访问 OCI 的核心服务（如对象存储、日志、身份服务等）。

=>流量入站时，通过 Internet Gateway 接入负载均衡器（LB），最终分发至运行在虚拟机节点上的 OKE（Kubernetes）Pod 微服务；而在出站场景下，内部微服务则通过 NAT Gateway 主动访问外部网络。这种入出分离的设计，通过不同类型的网关实现了业务接入与内网安全访问的有效隔离。

=>流量经过 LB -> Ingress Controller -> 后端 Service。Ingress Controller 根据 HTTP/HTTPS 请求的 主机名 (Hostname) 或 URL 路径，将请求准确地转发到后端对应的微服务（如 OAuth、SSO、SAML 或 UI 等组件）。LB 属于 L4 (网络层)转发，而Ingress Controller是 L7 (应用层) 转发。

> ### 3. 技术栈与组件
>
> - 容器化: 广泛使用 OKE (Oracle Container Engine for Kubernetes)，图中绿色小方块代表 K8s Pods，涵盖了 UI、OAuth、SSO、SAML、微服务等。
> - 存储与缓存:  数据层: 使用 Exadata 集群，分为 Frontend DB 和 Backend DB。
>   - 缓存层: 位于应用层和数据库层之间，用于提升性能。
> - 辅助工具: 包含 Fluentd（日志收集）、EMCC（监控）、OTD（Oracle Traffic Director）等。
>
> ### 4. 安全与高可用特性
>
> - 加密通信: 图中红色实线代表 HTTPS/SSH 加密流量。数据库之间通过 Active Data Guard (ADG) 进行同步，并使用 TDE (透明数据加密)。
> - 多可用区部署: 注释提到除单 AD 区域外，所有部署均跨至少两个可用区（AD）以实现高可用。
> - 安全扫描: 集成了 Nessus 漏洞扫描、ClamAV 病毒防御以及 OCI SIEM (Splunk) 监控。
>
> ### 5. 关键端口与协议
>
> - 443/https: 用于绝大多数外部 and 内部服务间通信。
> - 1521/tcp: 典型的 Oracle 数据库通信端口。
> - 30000-32767: Kubernetes NodePort 服务的标准端口范围，用于 LB 与 Ingress 之间的流量转发。

Data Plane

>  Data Plane（数据平面）四层的完整逻辑总结：
>
>  ##### Web Tier (接入层)
>
>  这是流量的第一站，主要由 Ingress Controller 和 OTD 组成。它负责处理所有的公网 HTTPS 请求，进行 TLS/SSL 卸载和双向证书认证 (mTLS)。它的作用是把外部复杂的网络流量转化为内部可识别的请求，并精确分发给后端的应用服务。
>
>  ##### App Tier (应用逻辑层)
>
>  这是业务处理的核心，运行在 OKE 容器集群中。它包含了 SSO、OAuth、SAML 等微服务。这一层不负责长期的数据存储，而是专注于执行身份验证逻辑、生成令牌和处理复杂的权限校验。它起到了承上启下的作用，向上对接流量，向下请求数据。
>
>  ##### Cache Tier (缓存层)
>
>  为了实现极高的响应速度，IDCS 设计了专门的缓存层。它主要存储高频使用的临时数据，例如用户的活动会话 (Session)、临时访问令牌等。通过在内存中快速读取，它能让身份验证过程达到毫秒级响应，并有效防止大量重复请求直接冲击底层的数据库。
>
>  ##### Data Tier (持久化数据层)
>
>  这是系统的最后端，基于 Oracle Exadata 构建。它存储了所有核心的“事实数据”，包括用户资料、租户配置、安全策略和审计日志。图中展示了 Frontend DB 和 Backend DB 的划分，并利用 Active Data Guard 进行数据同步，确保在任何故障情况下，身份数据都不会丢失。
>
>  ------
>
>  ##### 整体协作流程
>
>  1. 流量由 Web Tier 接入并完成安全拆包。
>  2. App Tier 接收请求并进行逻辑判断。
>  3. App Tier 优先从 Cache Tier 读取数据以实现快速响应。
>  4. 若缓存未命中，App Tier 再从 Data Tier 获取持久化信息。
>  5. 最终处理结果沿原路返回，并将新状态更新至缓存。
>
>  这种层层递进的设计不仅保证了数据的绝对安全，也兼顾了在大规模并发下的系统性能。

Control Plane

> 在 IDCS 架构图中，左侧的 Control Plane（控制平面）是整个系统的“后台管理系统”和“运维中枢”。
>
> 如果说 Data Plane 是为了服务最终用户，那么 Control Plane 就是为了服务运维人员（Service Operator）和系统自身。
>
> ##### 1. 管理与运维接入
>
> Control Plane 顶部展示了 Service Operator 通过 Bastion VCN（堡垒机）接入的路径。运维人员无法直接连接到生产环境，必须通过受控的 SSH 隧道或受限的网络路径进入，这种设计保证了管理通道的绝对隔离。
>
> ##### 2. Control Plane 的内部结构
>
> 控制平面同样采用了分层架构，但它处理的是管理任务：
>
> - Web Tier (OKE)：负责接收管理端的 API 调用或控制台请求。
> - App Tier (OKE)：这里运行的是 Metrics（指标）、Tracing（追踪）和 UI 管理组件。它不处理用户的登录请求，而是处理系统的健康检查、性能监控和配置下发。
> - EMCC Subnet：包含了 Enterprise Manager Cloud Control，用于对底层基础设施（如数据库和主机）进行深度管理。
>
> ##### 3. OCI Core Services（核心公共服务）
>
> 左下角的紫色方框列出了 IDCS 依赖的 OCI 底层能力，控制平面通过 Service Gateway 与这些服务对接：
>
> - Object Store：用于存储备份数据或日志文件。
> - Identity：管理运维人员自身的权限。
> - Logging / SIEM (Splunk)：收集全量日志进行安全分析。
> - Scanning (Nessus/ClamAV)：对系统进行合规性扫描和病毒防护，确保运行环境的安全洁净。
>
> ------
>
> ##### Control Plane 与 Data Plane 的本质区别
>
> | **特性** | **Control Plane (控制平面)**         | **Data Plane (数据平面)**          |
> | -------- | ------------------------------------ | ---------------------------------- |
> | 受众     | 运维人员、管理员、系统进程           | 最终用户、应用程序                 |
> | 核心任务 | 配置、监控、审计、生命周期管理       | 登录、认证、授权、令牌发放         |
> | 流量特点 | 低频、高权限、管理指令               | 高频、低延迟、业务数据             |
> | 影响     | 若故障，系统无法配置，但用户仍可登录 | 若故障，用户将无法正常使用身份服务 |
>
> ##### 总结
>
> Control Plane 的存在是为了确保 Data Plane 能够始终处于健康、安全且可控的状态。它像是一个闭环系统，通过监控指标发现问题，通过管理指令修复问题，并利用底层核心服务（如日志和扫描）确保整个 IDCS 架构符合企业的安全合规要求。



20251210  Grafana监控系统

> 会议主要围绕如何使用 Grafana 监控系统以及如何在DevOps Portal日志进行故障排查展开 。
>
> 以下是会议涵盖的核心内容：
>
> ### 1. Grafana 监控仪表板
>
> 团队使用 Grafana 作为故障排查和监控服务部署情况的主要工具 。
>
> - 基础设置：用户需要选择对应的 Realm（如 OC40）、区域（Region）和时间范围（如过去 24 小时）来查看数据 。
>
> - 核心指标：监控 API 的成功率、请求总量、API 延迟以及 500 和 400 错误码 。
>
> - 服务版本：提供专门的标签页（Service Version Tab）来查看不同微服务（如 Admin 或 Service Manager）当前部署的具体版本号 。
>
> - 线程池监控：特别强调了 Grizzly 线程池指标 。每个主机有 50 个活跃线程和 512 个等待队列线程 。如果队列满了，系统会开始拒绝请求并返回 500 错误，这通常意味着数据库或缓存响应变慢导致了堵塞 。
>
> - 硬件资源：监控 CPU 使用率、CPU 节流（Throttling）、内存占用、JVM 堆内存使用情况以及是否存在线程泄漏（Thread Leak）。
>
> - 后端性能：通过 JDBC 操作延迟、获取数据库连接（Get Connection）的延迟以及缓存（Cache）访问统计来判断后端瓶颈 。
>
> 
>
> ### 2. Grafana 监控仪表板上各个微服务的确认
>
> 如Admin microservice, SSO microservice, OAuth microservice, SAML microservice等，各自有细分面板
>
> 
>
> ### 3. DevOps Portal 日志搜索
>
> 会议演示了如何利用Grafana的索引信息在DevOps Portal 进行日志检索 ：
>
> - 日志分类：分为 Access Log（访问日志）和 App Log（应用日志）。访问日志记录 HTTP 请求的基本元数据（如 URL 和状态码），而应用日志记录具体的代码执行细节和错误原因 。
>
> - ECID (Execution Context Identifier)：这是关联日志的关键 。它是一个唯一的追踪 ID，会随着请求在不同微服务之间传递 。通过在访问日志中找到 500 错误的 ECID，再去应用日志中搜索该 ID，可以查看到具体的异常报错信息 。
>
> - 租户查询：讨论了如何通过日志中的 Stripe ID（或称 Tenant GUID）获取 OCI 的 Tenancy OCID 。建议通过 admin/v1/tenants API 或 OATS 等内部工具进行关联查询 。
>
> 
>
> 会议最后提到，如果运维人员在处理客户报告的问题（如作业失败）时，应首先查看相关服务的仪表板（如 Job Dashboard），然后根据服务间的调用关系（Service to Service Operation）回溯到对应的 Admin 变体进行深入排查 。



### SSO,SAML,OAuth

> ##### 1. 概念定位
>
> SSO（单点登录）是一个功能目标，指的是用户只需一次登录就能访问多个应用。而 SAML 和 OAuth 是为了实现这个目标所采用的通信协议。**简单来说，SSO 是想要达到的结果，SAML 和 OAuth 是达成结果的手段。**
>
> ##### 2. SAML：身份认证的正式公文
>
> SAML 基于 XML 格式，主要用于身份认证。它的核心逻辑是：身份提供商（如 IDCS）向服务提供商发送一个包含用户信息的断言。它在企业级应用中非常普遍，因为它能承载非常详细的用户属性，且安全性经过了长期的验证。它就像是一封带公章的介绍信，告诉对方：我证明这个人的身份是真实可靠的。
>
> ##### 3. OAuth：权限授权的临时钥匙
>
> OAuth 基于 JSON 格式，最初是为了授权而设计的。它不直接传递用户信息，而是通过发放令牌（Token）来允许第三方应用代表用户去访问特定的资源。它更像是一把酒店的临时房卡，不一定要知道你是谁，但证明你拥有进入这个房间的权限。在现代移动端和 API 交互中，它是绝对的主流。
>
> ##### 4. 核心差异总结
>
> - 数据载体：SAML 使用 XML，体积较大且解析复杂；OAuth 使用 JSON，轻量且对移动端友好。
> - 侧重点：**SAML 侧重于证明你是谁（认证）；OAuth 侧重于证明你能做什么（授权）**。
> - 应用场景：SAML 多见于传统企业内部系统对接；OAuth 多见于现代互联网应用、移动 App 以及微服务之间的相互调用。
>
> ##### 5. 三者在架构中的协作
>
> 在 IDCS 的应用层中，这些协议往往并存。例如，一个用户可能通过 SAML 协议从公司的本地账号系统登录到 IDCS（实现 SSO），然后 IDCS 再通过 OAuth 协议发放令牌给后端的微服务应用，让这些应用能代表用户去读取数据。
>
> 这种组合确保了既能兼容老牌的企业架构，又能支持现代的云原生开发需求。



20260129 Identity Shard Service(IDSS)  and Replication

> IDSS 是 OCI Identity 系统的“分片**数据存储**核心服务”，所有用户、组、身份配置最终都保存在这里，IDDP 通过它读取数据，Replication 通过它同步数据，IAM 通过读取它的数据来做授权计算。
>
> IDSS 是一个分片的分布式 Identity 数据存储服务，它通过复制机制保证高可用和最终一致性（eventual consistency）。

> OCI Identity 的跨 Region 复制分为：
>
> 1. Domain 订阅时的全量快照复制
> 2. 后续资源变更的增量日志复制
>    由 IDCS Replication、IAM Replication 和 IDSS 共同完成。

=>一开始通过全量复制（Snapshot）同步全部数据，之后通过日志（Replication Log）记录增量变化，在目标 Region 重放相同操作来保持同步。

> IDCS 负责生成变更日志，
> **OCI Replication Service 负责跨 Region 运输这些日志，**
> Data Plane / Control Plane 再分别消费日志保持同步。

                    ┌────────────────────────┐
                    │      IDCS Control Plane │
                    │ (产生 replication logs) │
                    └─────────────┬──────────┘
                                  │
                         Replication Shards
                                  │
                                  ▼
                    ┌────────────────────────┐
                    │ OCI Replication Service │
                    │  Buffer / Outbox / Inbox│
                    └─────────────┬──────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
          IDCS Backfill                 IDSS (Data Plane)
     (更新控制面数据)            (缓存 Users / Groups)



20260130 OCI Identity Data Plane

> 这个文件是一段关于 OCI Identity Data Plane（IDP/IEDP）运维与排障 的培训/交接会议文字稿，主要讲了 IDP 在 OCI 里的作用、架构依赖、常见告警与工单（尤其是 404/401）如何定位，以及用哪些内部工具（日志/门户/Runbook）去排查问题。
>
> 核心内容概要：
>
> 1. IDP 做什么、为什么重要
>
> - IDP 是 OCI 的 Tier-0 服务，负责两大能力：认证（Authentication） 和 鉴权/授权（Authorization）。IDP 出问题会直接影响控制台登录、API 调用、自动化等关键能力。
>
> 2. 架构与关键依赖
>
> - IDP 处理请求的端点通常以 `auth.<region>...`（或 `authservice.svc...`）开头；不是这种形式时，可能就不是 IDP 的问题/找错团队。
> - 每个 IDP 实例本地有 BDB（Berkeley DB） 存 IAM 数据（用户、租户、compartment、policy 等），并用于快速响应授权判断。
> - 依赖关系：对 PKI、SSV2（Secrets） 是“硬依赖”；对 Casper（远端备份）是“软依赖”，会定期上传备份以便数据恢复。
> - 数据流：通过 Identity Control Plane（IDCP） 做 CRUD，把数据写到中间存储（KV），IDP 从 KV 读取再落到本地 BDB。
>
> 3. 最常见的两类客户问题：404 与 401，如何分流
>
> - 404（多数是授权问题）：通常不是 IDP 直接返回给客户，而是“客户 → 某个 OCI 服务（如对象存储/计算/控制面）→ 服务去调用 IDP 做授权判断 → 服务再对客户返回 404”。因此要先找出“中间服务团队”是谁，原则上应先由服务团队按 runbook 自查，不行再升级到 IDP。
>   - 排查 404/授权问题前需要收集关键信息：Region、发生时间戳、请求ID（如 authorization request id / OPC request id）、以及客户写的具体 policy，否则很难推进。
> - 401（多数是认证问题）：重头校验往往发生在客户所调用的 OCI 服务团队那边（token 是否过期等），IDP通常只间接提供如公钥等信息；因此收到 401 工单通常应先转给对应服务团队，让他们提供拒绝原因/日志，再结合需要看 IDP 侧信息。
>
> 4. 运维告警与Runbook
>
> - 常见告警：Unhealthy backend（LB 判断某台后端不健康）。例如小region常见3台主机，掉1台相当于损失约33%容量，需要评估是否要快速补容量/替换主机，并区分是硬件不可达还是服务进程/资源问题。
> - 还有 sideline（事件处理失败导致某租户事件被“搁置/暂停摄取”）：可能只发生在单机（常与部署/单点问题相关），也可能所有主机都发生（可能是从 IDCP 来了坏事件，需要拉 IDCP 团队一起处理）。
> - 强调：大部分告警都配套 runbook，按 runbook 操作；发现缺 runbook 可以反馈补齐。
>
> 5. 工具：日志与元数据查询
>
> - 用 Lumberjack（日志搜索） 查 IDP 日志：需要选 region、租户（示例里提到 BMC identity）、namespace（identity data plane），并用 OPC request ID 过滤定位单次请求；通常需要 region + request id + 时间戳 才能精准找到日志。
> - Metadata portal：用于查询某些 IAM 实体（租户、domain、用户、compartment 等）在某 region 是否存在、查看详情；通常需要相应权限/组才能访问。



## Service Gateway 20260216

> 1. 先讲 OCI 虚拟网络的基本对象与关系
>
>    - 客户在 OCI 上创建 VCN（Virtual Cloud Network），需要先选定一段 CIDR 作为该虚拟网络的地址空间。
>
>    - 在 VCN 内划分子网（Subnet），子网也有各自 CIDR，用来隔离不同层的业务（例如公网入口层、应用层、数据库层）。
>
>    - 子网可以做成“区域级子网”或“可用域本地子网”，后者强调在某个可用域隔离时仍能保持域内可用性。
>
> 2. 子网必须配路由表：不配就出不去
>
>    - 文档反复强调：子网关联路由表（Route Table），实例要访问外部目的地必须依赖路由规则。
>
>    - 典型路由规则由两部分构成：目的 CIDR（destination）+ 路由目标（target，通常是某类网关）。
>
>    - 路由表通常挂在子网；在“中转路由（transit routing）”时，路由表也可挂到网关上，用于控制跨网关转发路径。
>
> 3. 安全列表（Security List）与 stateful/stateless
>
>    - 安全列表在子网级控制入站/出站。
>
>    - Stateful：允许某方向会话后，返回流量会自动放行（依赖连接状态）。
>
>    - Stateless：不维护状态，需要显式配置返回方向规则，否则可能出现请求发出但回包进不来的情况。
>
>    - 文档用例包括：限制实例只能访问特定外部站点/端口；以及负载均衡器“允许入站、只允许响应出站、不允许主动出站”等策略。
>
> 4. 公网子网 vs 私网子网的设计目标
>
>    - 公网子网里的实例可以关联公网 IP，拥有互联网“身份”，可直接与互联网互通。
>
>    - 私网子网实例只用私网 IP，不希望暴露在互联网，也不应接收来自互联网的主动入站连接；但仍可能需要出站访问（打补丁、拉包等）。
>
> 5. Internet Gateway（IGW）做什么
>
>    - 给公网子网提供到互联网的路径：常见做法是 0.0.0.0/0 指向 IGW。
>
>    - 文档也解释了一个容易混淆点：实例在 OS 里看到的可能还是 RFC1918 私网地址，但 OCI 会为其额外分配公网 IP，并在底层完成对外通信所需的地址处理。
>
> 6. NAT Gateway（私网出网）怎么工作、解决什么问题
>
>    - 目的：让私网子网实例在不分配公网 IP 的情况下访问互联网（例子：访问 yum 源下载 RPM/补丁）。
>
>    - 行为：出站流量会被 NAT 成 NAT 网关的公网 IP；回包属于“状态化响应”会被接收并转回发起连接的私网实例；互联网主动新建连接进来会被丢弃。
>
>    - 文档里还讨论了：并发连接数（与端口/连接跟踪相关）、是否能“预留端口给某台私网实例”做临时入站——结论是不支持这种把 NAT 当作入站打洞的用法。
>
> 7. DRG（Dynamic Routing Gateway）：打通本地数据中心与 VCN
>
>    - 用途：把客户本地机房网络接入 OCI 的 VCN。
>
>    - 连接方式：IPSec VPN（加密隧道）或 FastConnect（专线/专有链路）。
>
>    - 路由：可以静态配置，也提到可通过 BGP 做路由通告；并讨论了多站点（多个 CPE）连接到同一个 DRG 的可能性与前提。
>
>    - 关键点：DRG 是用于“本地网段 ↔ VCN 网段”互通，不负责把你直接带到 OCI 公共服务端点（那是 service gateway/私有端点要解决的）。
>
> 8. **Service Gateway（服务网关）**：私网访问 OCI 服务但不走公网互联网
>    - 背景痛点：OCI 的 Object Storage 等服务有公网端点；以前数据库备份到对象存储，可能需要从公网子网直出，或私网经 NAT 出去，等于数据走了公网互联网。
>
>    - 需求来源：大型客户出于安全与合规，不希望这类数据传输经过互联网。
>
>    - 方案：创建 Service Gateway，把“到 OCI 服务的流量”通过 Oracle 内部网络转发，不经过公网互联网，同时允许私网实例访问这些 OCI 服务的“公网端点”。
>
>    - 文档还解释了其内部机制：为了处理不同客户可能使用相同私网地址段的情况，会在内部做地址处理（源地址转换到不可互联网路由的地址空间），确保回包能正确返回到对应租户/VCN。
>
> 9. Service Gateway + Transit Routing：让本地机房也能私下访问 OCI 服务
>
>    - 扩展场景：本地机房的数据库需要把备份发到 OCI Object Storage，但希望全程不暴露在互联网。
>
>    - 做法：本地机房通过 DRG 接入 VCN，再通过“网关间转发/中转路由”把到 OCI 服务的流量引到 Service Gateway，实现“本地 → DRG →（转发）→ Service Gateway → OCI 服务”的私有路径。
>
>    - =>这个场景里，本地机房通过 DRG 接入 VCN 后，访问 OCI 服务（如 Object Storage）在逻辑上仍是访问该服务的公共端点（公共 IP/公共域名所对应的端点），但流量路径不走公网互联网，而是通过 Service Gateway 在 Oracle 内部网络中转发，实现“**私有路径访问公共端点**”的效果。
>
> 10. **Private Endpoint（私有端点）**：连“访问公网 IP”都不想要
>     - 更严格的客户诉求：即使流量不走互联网，也不希望从自己网络去访问任何“公网 IP 形式”的服务端点。
>
>     - 私有端点把某些 OCI 服务在客户 VCN 内呈现为一个私有 IP（落在 VCN CIDR 里），访问体验像访问 VCN 内另一台私有主机；因此本地机房（经 DRG）、对等 VCN 等也能按普通私网路由方式访问。
>
>     - =>Private Endpoint：服务在你的 VCN 里表现为一个VCN CIDR 内的私有 IP，**就像 VCN 里新增了一台“私有地址的服务主机”**。
>
>     - 文档明确提到：当时私有端点能力优先在 Autonomous Database 上落地，其他服务需要逐步接入。



## KIEV(NoSQL key-value store) 20260218

Kiev Architecture:

> Kiev is a distributed MVCC (Multi-Version Concurrency Control) database service backed by Oracle Database and Autonomous Database (ADB). It is designed specifically to support OCI Control Plane workloads, where strong consistency, high concurrency, and operational safety are mandatory.
>
> Kiev provides a logically centralized data model with a highly scalable, fault-tolerant data plane, abstracting Oracle DB/ADB-s complexity behind a service-oriented interface.

=>KIEV 是一个受控的、类似 KV 风格的API访问模型，但底层依然是强一致的 Oracle RDBMS

> 在使用层面，“看起来”像 KV。
>
> ```
> put(key, value)
> get(key)
> update(key)
> delete(key)
> ```

> Kiev 是一个面向控制面的强一致服务架构，采用“无状态计算 + 集中式 Oracle DB + Cell 隔离”的模型。
>
> ```
> Client
> ↓
> Load Balancer 
> ↓
> Kiev API Instances（多副本）  => 计算层横向扩展
> ↓
> Oracle DB  =>存储层纵向扩展， Instances
> ```

=>如果拿 KIEV 去和典型 NoSQL 架构对比，最大的、最本质的区别确实是“强一致性优先”.

Kiev 本身不重新发明数据库，而是：在 Oracle 数据库之上构建“分布式服务层”.  

=>KIEV 在以纵向扩展为主的 Oracle DB 之上，构建了一个可横向扩展的受控 API 服务层，从而将计算扩展与存储一致性解耦，实现强一致控制面的可扩展架构。



Kiev Flock:

> Flock 是 Kiev 在一个 Region 内的部署单元，通常按 Cell 隔离。
>
> ```
> Region: us-phoenix-1
> └── Flock: prod-controlplane-flock
>  │
>  ├── Cell-A (AD1)
>  │     ├── Kiev API Instance 1
>  │     ├── Kiev API Instance 2
>  │     ├── Sidecars (metrics/logs)
>  │     └── Health Probes
>  │
>  ├── Cell-B (AD2)
>  │     ├── Kiev API Instance 3
>  │     ├── Kiev API Instance 4
>  │     ├── Sidecars
>  │     └── Health Probes
>  │
>  └── Cell-C (AD3)
>        ├── Kiev API Instance 5
>        ├── Kiev API Instance 6
>        ├── Sidecars
> ```
>
> Flock 是部署边界，Cell 是故障边界，Instance 是扩展单位。
>
> 每个 Cell 包含：Kiev API Instances组，独立资源池，独立扩容能力
>
> 好处是 Scaling, Rolling Deployment, Guardrails（安全护栏）
>
> Rolling Deployment：AD1 → 验证 → AD2 → 验证 → AD3

=>多个 Cell 共享同一个后端数据库系统（同一套 DB / ADB），该数据库本身是跨 AD 复制的。如果一个Cell 对应一个数据库，那如何保证强一致性呢？

=> LB 分流到 instance，但调度策略体现 Cell/AD 级隔离。LB 的真实转发目标是具体的 instance IP。

=>DB 是OPS的理论瓶颈。但 Kiev 的设计目标不是无限写扩展，而是强一致、可控扩展。API 横向扩展解决的是计算层瓶颈，存储层通过高性能 Oracle + 纵向扩容 + 分片来解决容量问题。

Kiev ODO Application:

> ODO 是 Kiev 的受控发布平台，用于管理版本升级与分 Cell 部署。
>
> 基础设施通常由 Terraform 创建，如Compute Pool, Load Balancer, Subnet, DB, IAM. 然后 ODO 才能部署应用。
>
> Deployment 流程：1️⃣ 构建镜像 2️⃣ 更新 ODO spec 3️⃣ 按 Cell rollout 4️⃣ 监控指标 5️⃣ 推进或回滚
>
> 部署时 强制按 Cell 推进， 限制同时升级副本数

=>ODO ≈ AKS + GitHub Actions + Argo Rollouts + 强审批流 + 强制AD发布策略





