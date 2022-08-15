https://mp.weixin.qq.com/s?__biz=MzkyMzI3MTA0Mw==&mid=2247526143&idx=1&sn=98990860c74c66e5925903451806630d&chksm=c1e58c13f692050524936a96923f36c45108e7da38b699e000967ba51e493c616469f11ef5b4&mpshare=1&scene=1&srcid=0722v3zWUlRVZ9wgXoQR8DIg&sharer_sharetime=1658450751379&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd

主要特性：
SOTA性能：在大模型上以相对较小的数据和模型（～1/10相比之前SwinV2）取得了最好的检测结果。在ResNet-50的标准setting下取得了51.3 AP。
End2end(端到端可学习) ：DINO属于DETR类型的检测器，是端到端可学习的，避免了传统检测器许多需要手工设计的模块（如NMS）。
Fast converging(收敛快) ：在标准的ResNet-50 setting下，使用 5 个尺度特征（5-scale）的 DINO 在 12 个 epoch 中达到 49.4 AP，在 24 个 epoch 中达到 51.3 AP。使用4个尺度特征（4-scale）的DINO达到了了类似的性能并可以以 23 FPS 运行。
