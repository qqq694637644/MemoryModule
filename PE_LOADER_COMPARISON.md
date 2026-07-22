# PE Loader 项目功能完整度对比

下面按“功能实现完整度 + 明确支持 x86/x64”排序。只按合法逆向、加载器学习、兼容性研究角度看，不评价绕过检测能力。

## 推荐优先级

| 排名 | GitHub 项目                                                      |           x86/x64 | 完整度判断                                                                                                                                                                                                   | 适合用途                                |
| -- | -------------------------------------------------------------- | ----------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| 1  | **DarthTon/Blackbone**                                         |   ✅ x86/x64/WOW64 | **最完整**。支持手动映射 native PE、重定位、普通/延迟/绑定导入、导出、forwarded exports、API Set、SxS、Activation Context、TLS callbacks、Static TLS、SEH/C++ 异常、安全 Cookie、C++/CLI、卸载、循环依赖等。([GitHub][1])                                | 研究“接近 Windows Loader 行为”的完整实现       |
| 2  | **DarthTon/Xenos**                                             |         ✅ x86/x64 | 基于 Blackbone 的注入器/工具封装。README 明确支持 x86/x64 进程和模块，manual map 支持 relocation/import/delay import/bound import、Static TLS/TLS callbacks、安全 Cookie、SxS、异常支持等。([GitHub][2])                                   | 想看 Blackbone 怎么被工程化调用               |
| 3  | **d366/DarkMMap**                                              |         ✅ x86/x64 | 功能清单非常完整：重定位、IAT、Delay Import、Bound Import、导出、forwarded export、API schema、SxS、Activation Context、TLS、Static TLS、SEH/C++ 异常、安全 Cookie、C++/CLI、卸载等。([GitHub][3])                                          | 想看单独 manual mapper 实现               |
| 4  | **guidedhacking/GuidedHacking-Injector / GH Injector Library** |   ✅ x86/x64/WOW64 | 功能很全，支持 LoadLibrary、LdrLoadDll Stub、Manual Mapping，多种 launch method；README 写明兼容 32/64 位程序，并提供 x86/x64 DLL 导出接口。([GitHub][4]) DeepWiki 文档还提到 manual mapping 流程包含异常处理和 TLS 处理。([DeepWiki][5])             | 学习大型 DLL injector/manual mapping 工程 |
| 5  | **hasherezade/libpeconv**                                      |   ✅ PE32/PE32+ 方向 | 更像 PE loading/manipulation 工具库，不是完整注入器。支持 section remap、relocation、imports、resources，并有 delay import 和 TLS callbacks 相关 helper。([Hasherezade][6])                                                       | 写自己的 loader 时当基础库/参考                |
| 6  | **fancycode/MemoryModule**                                     |         ✅ 取决于编译位数 | 老牌、稳定、简洁。目标是“从内存加载 DLL”，README 明确是 DLL memory loader；代码中区分 `_WIN64` / `IMAGE_FILE_MACHINE_AMD64` 与 I386，支持导入、重定位、TLS callbacks 等基础 loader 流程。([GitHub][7])                                              | 最适合当轻量级 DLL 内存加载参考                  |
| 7  | **Fatmike-GH/PELoader**                                        |         ✅ x86/x64 | 新一些，重点是 **EXE manual mapper + full TLS**。README 明确支持 x86/x64，并专门处理复杂 TLS 初始化；但也写明限制：无 .NET 支持、错误处理不完整。([GitHub][8])                                                                                     | 重点研究 EXE / Rust / Delphi TLS 加载     |
| 8  | **Thoxy67/rust-pe / rspe**                                     |         ✅ x86/x64 | Rust `no_std` reflective PE loader，支持 native PE 和 .NET assembly；功能列表包含 32/64 位、导入、重定位、delay import、x64/ARM64 exception table、section protection、TLS callbacks、安全 Cookie、CFG、SxS、API Set 等。([GitHub][9]) | Rust 实现参考，功能面很广                     |
| 9  | **adamhlt/Manual-DLL-Loader**                                  |         ✅ x86/x64 | 简洁型实现。README 明确支持 x86/x64 PE image，流程包括复制 PE、重定位、解析 IAT、执行 TLS callbacks、执行 DLL entry point。([GitHub][10])                                                                                              | 小而清晰，适合读代码入门                        |
| 10 | **stephenfewer/ReflectiveDLLInjection**                        |     ✅ x86/x64/ARM | 经典项目，但偏“最小 reflective DLL loader”。支持解析自身 PE、导入、重定位、调用 DllMain；README 明确支持 x86/x64/ARM。([GitHub][11])                                                                                                    | 经典概念学习，不算现代完整 loader                |
| 11 | **buzzer-re/BulletTrain**                                      | ⚠️ x64 测得多，x86 应可 | 支持 section mapping、relocation、IAT，但 README 明确 **不支持 TLS callbacks**；作者也说主要测试 x64，x86_32 “should work”。([GitHub][12])                                                                                    | 不推荐作为完整实现，只适合基础参考                   |

## 我的结论

**如果你要找“功能实现比较完善、支持 x86/x64”的 PE loader：**

第一梯队：

1. **DarthTon/Blackbone**
2. **DarthTon/Xenos**
3. **d366/DarkMMap**
4. **GuidedHacking-Injector / GH Injector Library**

第二梯队：

1. **hasherezade/libpeconv**
2. **fancycode/MemoryModule**
3. **Fatmike-GH/PELoader**
4. **Thoxy67/rust-pe**

学习/入门参考：

1. **adamhlt/Manual-DLL-Loader**
2. **stephenfewer/ReflectiveDLLInjection**
3. **buzzer-re/BulletTrain**

**最值得读的是 Blackbone。** 它覆盖了普通小 loader 常漏掉的关键点：Delay Import、Static TLS、异常处理、API Set、SxS、loader 结构兼容、C++/CLI、安全 Cookie、卸载和循环依赖。只做 `Reloc + IAT + EntryPoint` 的项目，在遇到 MSVC C++、Rust、Delphi、TLS、C++ 异常、Delay Load、manifest/SxS 时很容易崩。

[1]: https://github.com/DarthTon/Blackbone "GitHub - DarthTon/Blackbone: Windows memory hacking library · GitHub"
[2]: https://github.com/DarthTon/Xenos "GitHub - DarthTon/Xenos: Windows dll injector · GitHub"
[3]: https://github.com/d366/DarkMMap "GitHub - d366/DarkMMap: Manual PE image mapper · GitHub"
[4]: https://github.com/lexuanquyen/GuidedHacking-Injector "GitHub - lexuanquyen/GuidedHacking-Injector: Fully Featured DLL Injector made by Broihon · GitHub"
[5]: https://deepwiki.com/guidedhacking/GuidedHacking-Injector/5.1-manual-mapping-pipeline?utm_source=chatgpt.com "Manual Mapping Pipeline | guidedhacking/GuidedHacking-Injector | DeepWiki"
[6]: https://hasherezade.github.io/libpeconv/ "libPeConv: libPeConv"
[7]: https://github.com/fancycode/MemoryModule "GitHub - fancycode/MemoryModule: Library to load a DLL from memory. · GitHub"
[8]: https://github.com/Fatmike-GH/PELoader "GitHub - Fatmike-GH/PELoader: A Windows PE loader / manual mapper for executables (x86 and x64) with full TLS (Thread Local Storage) support. · GitHub"
[9]: https://github.com/Thoxy67/rspe "GitHub - Thoxy67/rust-pe: Reflective PE loader written in Rust. Loads and executes native and .NET PE files directly from memory. · GitHub"
[10]: https://github.com/adamhlt/Manual-DLL-Loader "GitHub - adamhlt/Manual-DLL-Loader: Custom LoadLibrary / GetProcAddress (x86 / x64) - Load DLL and retrieve functions manually · GitHub"
[11]: https://github.com/stephenfewer/ReflectiveDLLInjection "GitHub - stephenfewer/ReflectiveDLLInjection: Reflective DLL injection is a library injection technique in which the concept of reflective programming is employed to perform the loading of a library from memory into a host process. · GitHub"
[12]: https://github.com/buzzer-re/BulletTrain?utm_source=chatgpt.com "GitHub - buzzer-re/BulletTrain: A manual PE mapping implementation, aka reflective loader · GitHub"
