# Vertical PROMA Package Compatibility Checker

## Goal

这份标准解决：

- 有了 `VerticalPackageManifest`，但导入前到底要检查什么

如果没有 compatibility checker，package import 只是“盲导入”。

## Minimum Check Domains

导入前最少检查：

1. `kernel compatibility`
2. `session profile compatibility`
3. `capability type compatibility`
4. `runtime support compatibility`
5. `dependency compatibility`
6. `origin policy compatibility`

## Kernel Compatibility

检查：

- `verticalId`
- `package version`
- `kernel schema version`
- 必需 entities / task families / artifact types 是否存在

## Session Profile Compatibility

检查：

- 目标平台是否支持所需 runtime kind
- 是否支持所需 permission / thinking / effort 配置
- 是否支持 required context source kinds

## Capability Type Compatibility

检查：

- required capability types 是否存在
- validators 是否可用
- lifecycle 是否兼容
- compatibility policy 是否可解释

## Runtime Support Compatibility

检查：

- package 声称为 `real` 的 capability，在目标平台是否真有执行器
- 目标平台是否支持 required approval / recovery / trace
- 目标平台是否仅为 `partial`，但 package 却要求 `real`

## Dependency Compatibility

检查：

- capability dependencies
- external connector dependencies
- artifact template dependencies
- package import prerequisites

## Origin Policy Compatibility

检查：

- `proma-shared`
- `vertical-native`
- `third-party`
- `platform-local`

目标平台可以显式拒绝某些 origin。

## Output Contract

```js
const CompatibilityReport = {
  packageId: '<package-id>',
  targetPlatform: '<platform-id>',
  status: 'pass',
  checks: [
    {
      checkId: '<check-id>',
      domain: '<kernel-runtime-capability-dependency-origin>',
      status: 'pass',
      message: '<summary>',
      blocking: false
    }
  ],
  blockers: [],
  warnings: []
}
```

## Blocking Failures

遇到下面情况必须阻止导入：

- kernel schema 不兼容
- required capability type 缺失
- runtime truth 不满足
- 被目标平台 origin policy 拒绝

## Acceptance

package import 只有满足下面条件才算合格：

1. import 前会生成 `CompatibilityReport`
2. blocking failures 会阻止导入
3. warnings 不会伪装成 pass
4. 报告可追溯到具体对象
