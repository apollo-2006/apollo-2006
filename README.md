<div align="center">

<img src="./assets/banner-v5.svg" alt="Abir Deol" width="100%">

<br>

[![website](https://img.shields.io/badge/abirdeol.tech-0b1220?style=for-the-badge&logo=astro&logoColor=e8c25e&labelColor=0b1220)](https://abirdeol.tech)
[![resume](https://img.shields.io/badge/resume-0b1220?style=for-the-badge&logo=readdotcv&logoColor=e8c25e&labelColor=0b1220)](https://abirdeol.tech/abir-deol-resume.pdf)
[![linkedin](https://img.shields.io/badge/linkedin-0b1220?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHJlY3QgeD0iMSIgeT0iMSIgd2lkdGg9IjIyIiBoZWlnaHQ9IjIyIiByeD0iMy41IiBmaWxsPSIjZThjMjVlIi8+PHJlY3QgeD0iNC45IiB5PSI5LjQiIHdpZHRoPSIzLjIiIGhlaWdodD0iOS42IiBmaWxsPSIjMGIxMjIwIi8+PGNpcmNsZSBjeD0iNi41IiBjeT0iNi4yIiByPSIxLjg1IiBmaWxsPSIjMGIxMjIwIi8+PHBhdGggZD0iTTEwLjQgOS40aDMuMDV2MS4zNWMuNDUtLjg1IDEuNTUtMS42NSAzLjItMS42NSAzLjEgMCAzLjY1IDIuMDUgMy42NSA0LjdWMTloLTMuMnYtNC42YzAtMS4xLS4wMi0yLjUtMS41Mi0yLjUtMS41MiAwLTEuNzYgMS4xOS0xLjc2IDIuNDJWMTloLTMuNDJ6IiBmaWxsPSIjMGIxMjIwIi8+PC9zdmc+Cg==&labelColor=0b1220)](https://linkedin.com/in/abirdeol)
[![demos](https://img.shields.io/badge/11%20live%20demos-0b1220?style=for-the-badge&logo=webassembly&logoColor=e8c25e&labelColor=0b1220)](https://abirdeol.tech/projects?filter=live)

</div>

Third year computing science at the University of Alberta. I write low level systems
from scratch to find out what is underneath the abstraction: an allocator instead of
`malloc`, Raft instead of a database that already handles consensus, a rasterizer
instead of a graphics API.

None of it is better than the real thing. That was never the point. The point is that
afterwards the real thing stops being magic, so when it behaves strangely you have
somewhere to start.

<div align="center"><img src="./assets/divider-v2.svg" width="100%" alt=""></div>

## upstream

**52 pull requests merged** into the Vulkan validation layers, SPIRV-Tools, SPIRV-Cross, glslang, Mesa, wgpu, DirectXShaderCompiler, whisper.cpp, llama.cpp, lemonade and tokenizers, and
driver bugs reported to Mesa that RADV developers have picked up. Most started as a bug I found, reported
and then fixed myself, with sanitizers, Miri or the validation layers. The badges show each one's live state,
and [abirdeol.tech/work](https://abirdeol.tech/work) has the reasoning behind each.

<table>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13150"><b>Vulkan-ValidationLayers&nbsp;#13150</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13150"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13150?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">an application indexing its shared memory out of bounds made GPU-AV read back a word that was never a packed instruction offset, then decode it anyway and walk off an empty operand list. <a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/issues/13134">found it</a> under a real llama.cpp workload, fixed it over five review rounds</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13104"><b>Vulkan-ValidationLayers&nbsp;#13104</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13104"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13104?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">GPU-AV segfaulted <code>vkCreateComputePipelines</code> on any <code>coopMatLoad</code> or <code>coopMatStore</code> whose stride was computed at runtime, because the instrumentation pass read the stride as if it were always constant. <a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/issues/13098">found it</a>, fixed the pass</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13208"><b>Vulkan-ValidationLayers&nbsp;#13208</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13208"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13208?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">graphics pipeline libraries using independent sets were never checked for matching set layouts (06616/06617). found by running the whole suite on lavapipe, where the one test that broke the rule tripped a driver assert</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/ggml-org/llama.cpp/pull/28996"><b>llama.cpp&nbsp;#28996</b></a><br><a href="https://github.com/ggml-org/llama.cpp/pull/28996"><img src="https://img.shields.io/github/pulls/detail/state/ggml-org/llama.cpp/28996?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the Vulkan <code>im2col</code> shaders wrote through a <code>buffer_reference</code> with no declared alignment, so every store was emitted as <code>Aligned 16</code> against a 2 or 4 byte stride. <a href="https://github.com/ggml-org/llama.cpp/issues/28960">found it</a> with the validation layers, 40 VUID hits to zero</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/ggml-org/whisper.cpp/pull/4031"><b>whisper.cpp&nbsp;#4031</b></a><br><a href="https://github.com/ggml-org/whisper.cpp/pull/4031"><img src="https://img.shields.io/github/pulls/detail/state/ggml-org/whisper.cpp/4031?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the tests aborted on any <code>GGML_BACKEND_DL=ON</code> build: no backend registers until something calls <code>ggml_backend_load_all()</code>, and the tests were the only callers that did not. <a href="https://github.com/ggml-org/whisper.cpp/issues/4030">found it</a>, fixed it in four call sites</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/lemonade-sdk/lemonade/pull/3601"><b>lemonade&nbsp;#3601</b></a><br><a href="https://github.com/lemonade-sdk/lemonade/pull/3601"><img src="https://img.shields.io/github/pulls/detail/state/lemonade-sdk/lemonade/3601?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">AMD GPUs on Linux were named by their raw KFD <code>gfx_target_version</code>, so an RX 9070 XT reported itself as <code>120001</code>. that same field keys the ROCm arch lookup, so the readable name had to be added beside it rather than replace it. <a href="https://github.com/lemonade-sdk/lemonade/issues/3592">found it</a></td>
</tr>
</table>

**Mesa.** Running the validation layers on RADV and lavapipe also turned up driver bugs. I report them on
Mesa's GitLab with the exact test, the crash site and the VUID showing the application is valid; two
already have fixes and became Vulkan CTS tickets.

- **[mesa!46677](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/46677)** &nbsp; merged: three out-of-bounds accesses in lavapipe that Spencer Fricke's new validation layer tests caught, from an empty queue family query to a timestamp written past the end of a multiview query pool
- **[mesa!44818](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/44818)** &nbsp; merged: lavapipe ray tracing loaded the SSBO base pointer from an inactive lane. all 24 shaderRecord CTS tests go from fail to pass
- **[mesa!45313](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/45313)** &nbsp; a computed <code>gl_CullPrimitiveEXT</code> crashed lavapipe at draw. closes <a href="https://gitlab.freedesktop.org/mesa/mesa/-/issues/14376">#14376</a>
- **[mesa!45314](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/45314)** &nbsp; merged: a valid mesh shader that never writes its primitive indices crashed lavapipe
- **[mesa#16396](https://gitlab.freedesktop.org/mesa/mesa/-/issues/16396)** &nbsp; the shared Vulkan runtime lowered plain descriptor heap loads as acceleration structure loads, breaking lavapipe and RADV alike. bisected to one commit, with a fix ready
- **[mesa#16378](https://gitlab.freedesktop.org/mesa/mesa/-/issues/16378)** &nbsp; RADV asserted on device destroy when two queues shared a family but differed in flags
- **[mesa#16379](https://gitlab.freedesktop.org/mesa/mesa/-/issues/16379)** &nbsp; RADV segfaulted creating a result-status-only query pool without a video profile

<details>
<summary><b>54 more pull requests</b></summary>
<br>

<table>
<tr>
<td valign="top"><a href="https://github.com/WootingKb/wooting-rgb-sdk/pull/77"><b>wooting-rgb-sdk&nbsp;#77</b></a><br><a href="https://github.com/WootingKb/wooting-rgb-sdk/pull/77"><img src="https://img.shields.io/github/pulls/detail/state/WootingKb/wooting-rgb-sdk/77?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the RGB SDK reported no keyboard on a Wooting 80HE+ because its USB product ID was missing. found it lighting my own board from Linux</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/9185"><b>DirectXShaderCompiler&nbsp;#9185</b></a><br><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/9185"><img src="https://img.shields.io/github/pulls/detail/state/microsoft/DirectXShaderCompiler/9185?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top"><code>lit()</code> on SPIR-V computed the specular term as <code>n_dot_h * m</code> instead of <code>pow(n_dot_h, m)</code>, and <code>half</code> arguments failed validation</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/7051"><b>SPIRV-Tools&nbsp;#7051</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/7051"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Tools/7051?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">spirv-opt trapped folding <code>INT64_MIN / -1</code> because it did the division on the host, and folded <code>100 mod -10</code> to <code>-10</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/gfx-rs/wgpu/pull/11108"><b>wgpu&nbsp;#11108</b></a><br><a href="https://github.com/gfx-rs/wgpu/pull/11108"><img src="https://img.shields.io/github/pulls/detail/state/gfx-rs/wgpu/11108?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">naga already handled <code>let</code> bindings of textures and samplers but never advertised <code>texture_and_sampler_let</code>, so shaders requiring it were rejected. flagged from a Firefox bug</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/glslang/pull/4563"><b>glslang&nbsp;#4563</b></a><br><a href="https://github.com/KhronosGroup/glslang/pull/4563"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/glslang/4563?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top"><code>spirv_instruction</code> parameters without a format rejected formatted images like <code>r32ui</code>, though the argument goes straight into the instruction</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13789"><b>Vulkan-ValidationLayers&nbsp;#13789</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13789"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13789?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a <code>Location</code> on a block with any struct member switched off the whole stage interface check. those members now get real slot checks, and review turned up <code>mat3</code> and <code>dvec3</code> spans that hid mismatches</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/MoltenVK/pull/2930"><b>MoltenVK&nbsp;#2930</b></a><br><a href="https://github.com/KhronosGroup/MoltenVK/pull/2930"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/MoltenVK/2930?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top"><code>vkCmdClearAttachments()</code> sent integer clear colors as <code>float4</code>, so values above 2^24 lost their low bits. 66 of 66 format and value pairs now match <code>vkCmdClearColorImage()</code> on an M4</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2761"><b>SPIRV-Cross&nbsp;#2761</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2761"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Cross/2761?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">whole-array <code>gl_ClipDistance</code> stores in Metal mesh shaders came out as plain assignments, because mesh outputs live in threadgroup memory</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2745"><b>SPIRV-Cross&nbsp;#2745</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2745"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Cross/2745?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">GLSL output below 4.30 used storage blocks without requiring <code>GL_ARB_shader_storage_buffer_object</code>, so it did not compile</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13753"><b>Vulkan-ValidationLayers&nbsp;#13753</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13753"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13753?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">GPU-AV reported false data races after Subgroup scope barriers, like Slang's <code>GroupMemoryBarrierWithWaveSync</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/7035"><b>SPIRV-Tools&nbsp;#7035</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/7035"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Tools/7035?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the validator looked through pointers for 8 and 16 bit types, so a pointer to <code>half4</code> wanted <code>StoragePushConstant16</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13709"><b>Vulkan-ValidationLayers&nbsp;#13709</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13709"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13709?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">layout errors for descriptor array elements the shader never touches, now skipped with the same static access check layout tracking already used</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13646"><b>Vulkan-ValidationLayers&nbsp;#13646</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13646"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13646?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">closed a three year old layout report with a positive test, plus a check that removing the barrier still trips the error</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13430"><b>Vulkan-ValidationLayers&nbsp;#13430</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13430"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13430?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">memory imported from an fd on Linux was reported under the Win32 import VUID. the error now names the import struct that was actually used</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/glslang/pull/4467"><b>glslang&nbsp;#4467</b></a><br><a href="https://github.com/KhronosGroup/glslang/pull/4467"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/glslang/4467?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">reading a mesh shader output compiled fine and only failed later in spirv-val, far from the source. glslang now points at the line. fixes <a href="https://github.com/KhronosGroup/glslang/issues/4170">#4170</a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6971"><b>SPIRV-Tools&nbsp;#6971</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6971"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Tools/6971?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top"><code>--fix-storage-class</code>, and so <code>--legalize-hlsl</code>, turned valid long-vector access chains invalid: one missing <code>OpTypeVectorIdEXT</code> case</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/gfx-rs/wgpu/pull/10497"><b>wgpu&nbsp;#10497</b></a><br><a href="https://github.com/gfx-rs/wgpu/pull/10497"><img src="https://img.shields.io/github/pulls/detail/state/gfx-rs/wgpu/10497?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">naga declared <code>LocalInvocationIndex</code> twice in mesh entry points, which SPIR-V forbids. CI missed it because spirv-val ran without a Vulkan target</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/gfx-rs/wgpu/pull/10496"><b>wgpu&nbsp;#10496</b></a><br><a href="https://github.com/gfx-rs/wgpu/pull/10496"><img src="https://img.shields.io/github/pulls/detail/state/gfx-rs/wgpu/10496?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">mesh draws in render bundles were never checked against the multiview mask, and the check itself was off by one</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6916"><b>SPIRV-Tools&nbsp;#6916</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6916"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Tools/6916?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">spirv-opt deleted members of structs used as type operands, so every glslang abort shader came out invalid at <code>-Os</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13276"><b>Vulkan-ValidationLayers&nbsp;#13276</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13276"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13276?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">GPU-AV scaled cooperative matrix strides by the component size instead of the pointed-to type. found by two failing tests on RADV</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13260"><b>Vulkan-ValidationLayers&nbsp;#13260</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13260"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13260?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the new device-address mesh draw commands had no GPU-AV checks, and one reported the wrong error on packed commands</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13246"><b>Vulkan-ValidationLayers&nbsp;#13246</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13246"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13246?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">GPU-AV safe mode replaced a bad <code>SetMeshOutputsEXT</code> with fixed counts that could be out of range themselves. now it clamps to the shader's maximum</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13245"><b>Vulkan-ValidationLayers&nbsp;#13245</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13245"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13245?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">when memory is dedicated to one buffer or image, its export handle types are now checked the moment it is allocated, not at bind</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13241"><b>Vulkan-ValidationLayers&nbsp;#13241</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13241"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13241?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">best practices warned about depth/stencil resolve barriers written exactly as the spec asks. approved in two minutes</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/glslang/pull/4450"><b>glslang&nbsp;#4450</b></a><br><a href="https://github.com/KhronosGroup/glslang/pull/4450"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/glslang/4450?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top"><code>taskPayloadSharedEXT</code> on a struct definition compiled fine and sent no payload. now it is a compile error</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13572"><b>Vulkan-ValidationLayers&nbsp;#13572</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13572"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13572?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">indirect copies into 3D images never checked their depth or block depth, a TODO in the layer. fixes <a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/issues/11332">#11332</a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13607"><b>Vulkan-ValidationLayers&nbsp;#13607</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13607"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13607?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">one test wrote past the end of a reserved but empty vector, so GCC 16 debug builds aborted the whole suite. found while testing #13572</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6990"><b>SPIRV-Tools&nbsp;#6990</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6990"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Tools/6990?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">with 8-bit storage but no <code>Int8</code>, spirv-opt folded conversions into 8-bit constants the module is not allowed to declare</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/gfx-rs/wgpu/pull/10692"><b>wgpu&nbsp;#10692</b></a><br><a href="https://github.com/gfx-rs/wgpu/pull/10692"><img src="https://img.shields.io/github/pulls/detail/state/gfx-rs/wgpu/10692?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the mesh shader example panicked on AMD's Windows driver with native workgroup zero init. mesh and task stages use the polyfill there. fixes <a href="https://github.com/gfx-rs/wgpu/issues/9719">#9719</a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2720"><b>SPIRV-Cross&nbsp;#2720</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2720"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Cross/2720?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">HLSL compat mode removed <code>PointSize</code> from mesh outputs but still emitted its writes, so the output did not compile</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6982"><b>SPIRV-Tools&nbsp;#6982</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Tools/pull/6982"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Tools/6982?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the #6971 access chain bug again, for <code>OpTypeCooperativeMatrixNV</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2708"><b>SPIRV-Cross&nbsp;#2708</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2708"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Cross/2708?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a struct pointing to itself through a <code>buffer_reference</code> sent SPIRV-Cross into two infinite recursions</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2729"><b>SPIRV-Cross&nbsp;#2729</b></a><br><a href="https://github.com/KhronosGroup/SPIRV-Cross/pull/2729"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/SPIRV-Cross/2729?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a long vector sized by a spec constant came back as <code>coopvecNV</code>, because the two types share an opcode</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/8982"><b>DirectXShaderCompiler&nbsp;#8982</b></a><br><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/8982"><img src="https://img.shields.io/github/pulls/detail/state/microsoft/DirectXShaderCompiler/8982?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a mesh output struct containing another struct crashed the SPIR-V backend. fixes <a href="https://github.com/microsoft/DirectXShaderCompiler/issues/7340">#7340</a> and <a href="https://github.com/microsoft/DirectXShaderCompiler/issues/8475">#8475</a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/9073"><b>DirectXShaderCompiler&nbsp;#9073</b></a><br><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/9073"><img src="https://img.shields.io/github/pulls/detail/state/microsoft/DirectXShaderCompiler/9073?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a non-bool <code>SV_CullPrimitive</code> produced invalid SPIR-V and a "please file a bug report" fatal error. now it is a normal compile error, like DXIL</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/9088"><b>DirectXShaderCompiler&nbsp;#9088</b></a><br><a href="https://github.com/microsoft/DirectXShaderCompiler/pull/9088"><img src="https://img.shields.io/github/pulls/detail/state/microsoft/DirectXShaderCompiler/9088?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a pixel shader reading <code>SV_CullPrimitive</code> was mapped to a mesh-only built-in. it is now 0, like DXIL. fixes <a href="https://github.com/microsoft/DirectXShaderCompiler/issues/9084">#9084</a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13209"><b>Vulkan-ValidationLayers&nbsp;#13209</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13209"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13209?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">eleven descriptor heap tests compared a sampled UNORM value with <code>==</code>, so lavapipe failed them for being one ulp off, which the spec allows</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13207"><b>Vulkan-ValidationLayers&nbsp;#13207</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13207"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13207?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a single-plane view of a YCbCr image that kept the whole multi-planar format was never reported (01586), and lavapipe asserted on it</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13217"><b>Vulkan-ValidationLayers&nbsp;#13217</b></a><br><a href="https://github.com/KhronosGroup/Vulkan-ValidationLayers/pull/13217"><img src="https://img.shields.io/github/pulls/detail/state/KhronosGroup/Vulkan-ValidationLayers/13217?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">five tests that only passed on one kind of driver, including an access chain that pointed at an empty heap slot: RADV silently dropped the store, lavapipe segfaulted</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/lemonade-sdk/lemonade/pull/3611"><b>lemonade&nbsp;#3611</b></a><br><a href="https://github.com/lemonade-sdk/lemonade/pull/3611"><img src="https://img.shields.io/github/pulls/detail/state/lemonade-sdk/lemonade/3611?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">embedding requests over 512 tokens failed with a 500 under an 8192 token context: an embedding model is non causal, so the micro batch is the real ceiling and it was left at the default. <a href="https://github.com/lemonade-sdk/lemonade/issues/3591">found it</a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/lemonade-sdk/lemonade/pull/3673"><b>lemonade&nbsp;#3673</b></a><br><a href="https://github.com/lemonade-sdk/lemonade/pull/3673"><img src="https://img.shields.io/github/pulls/detail/state/lemonade-sdk/lemonade/3673?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">model search on a repo with nothing pullable returned a 500 and filled the server log with errors. now a 400 and a warning</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/lemonade-sdk/lemonade/pull/3674"><b>lemonade&nbsp;#3674</b></a><br><a href="https://github.com/lemonade-sdk/lemonade/pull/3674"><img src="https://img.shields.io/github/pulls/detail/state/lemonade-sdk/lemonade/3674?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the GUI3 desktop app panicked at launch on Windows: a symlinked icon became a 32-byte text file on Windows checkouts</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/ggml-org/whisper.cpp/pull/4064"><b>whisper.cpp&nbsp;#4064</b></a><br><a href="https://github.com/ggml-org/whisper.cpp/pull/4064"><img src="https://img.shields.io/github/pulls/detail/state/ggml-org/whisper.cpp/4064?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">heap out of bounds read when a VAD model declares any encoder layer count but four, reachable from <code>whisper-cli --vad</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/huggingface/candle/pull/3965"><b>candle&nbsp;#3965</b></a><br><a href="https://github.com/huggingface/candle/pull/3965"><img src="https://img.shields.io/github/pulls/detail/state/huggingface/candle/3965?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">heap overflow in <code>Tensor::from_raw_buffer</code>, reachable from safe code: a seven byte f32 buffer wrote past its allocation and returned <code>Ok</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/huggingface/candle/pull/3963"><b>candle&nbsp;#3963</b></a><br><a href="https://github.com/huggingface/candle/pull/3963"><img src="https://img.shields.io/github/pulls/detail/state/huggingface/candle/3963?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">undefined behaviour loading quantized GGML tensors, a byte slice cast to blocks with no length or alignment check</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/huggingface/tokenizers/pull/2398"><b>tokenizers&nbsp;#2398</b></a><br><a href="https://github.com/huggingface/tokenizers/pull/2398"><img src="https://img.shields.io/github/pulls/detail/state/huggingface/tokenizers/2398?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a malformed BPE merge list produced invalid UTF-8 through <code>from_utf8_unchecked</code>; the fix removes the unsafe block</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/espeak-ng/espeak-ng/pull/2537"><b>espeak-ng&nbsp;#2537</b></a><br><a href="https://github.com/espeak-ng/espeak-ng/pull/2537"><img src="https://img.shields.io/github/pulls/detail/state/espeak-ng/espeak-ng/2537?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a zero length phoneme data file crashed the process through a NULL buffer no caller checked</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/pdf-rs/pdf/pull/296"><b>pdf-rs&nbsp;#296</b></a><br><a href="https://github.com/pdf-rs/pdf/pull/296"><img src="https://img.shields.io/github/pulls/detail/state/pdf-rs/pdf/296?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a PDF declaring a function domain backwards panicked the parser</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/pdf-rs/pdf/pull/295"><b>pdf-rs&nbsp;#295</b></a><br><a href="https://github.com/pdf-rs/pdf/pull/295"><img src="https://img.shields.io/github/pulls/detail/state/pdf-rs/pdf/295?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">encrypted files from some producers could not be opened with any password, because <code>/P</code> was written as an unsigned 32 bit integer</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/ggml-org/llama.cpp/pull/28462"><b>llama.cpp&nbsp;#28462</b></a><br><a href="https://github.com/ggml-org/llama.cpp/pull/28462"><img src="https://img.shields.io/github/pulls/detail/state/ggml-org/llama.cpp/28462?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">a release tarball unpacked inside any other git repository stamped that repository's commit into <code>--version</code></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/ggml-org/whisper.cpp/pull/4047"><b>whisper.cpp&nbsp;#4047</b></a><br><a href="https://github.com/ggml-org/whisper.cpp/pull/4047"><img src="https://img.shields.io/github/pulls/detail/state/ggml-org/whisper.cpp/4047?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the CI leg that would have caught #4031 before it shipped</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/ggml-org/whisper.cpp/pull/4019"><b>whisper.cpp&nbsp;#4019</b></a><br><a href="https://github.com/ggml-org/whisper.cpp/pull/4019"><img src="https://img.shields.io/github/pulls/detail/state/ggml-org/whisper.cpp/4019?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">documented the stream example's two output formats, and the working directory relative model path that surfaces as an init failure</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/lemonade-sdk/lemonade/pull/3652"><b>lemonade&nbsp;#3652</b></a><br><a href="https://github.com/lemonade-sdk/lemonade/pull/3652"><img src="https://img.shields.io/github/pulls/detail/state/lemonade-sdk/lemonade/3652?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">the GUI3 web app shipped with no tab icon and two 404s on every page load</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/lemonade-sdk/llamacpp-rocm/pull/145"><b>llamacpp-rocm&nbsp;#145</b></a><br><a href="https://github.com/lemonade-sdk/llamacpp-rocm/pull/145"><img src="https://img.shields.io/github/pulls/detail/state/lemonade-sdk/llamacpp-rocm/145?style=flat-square&label=" alt="pull request state"></a></td>
<td valign="top">every nightly ROCm build of llama-server reported build 1, because a shallow clone makes <code>git rev-list --count</code> return 1</td>
</tr>
</table>

</details>

<div align="center"><img src="./assets/divider-v2.svg" width="100%" alt=""></div>

## colossus

Virtualized geometry from scratch in C++20 and Vulkan: the idea behind Unreal Engine 5's
Nanite, built with nothing but Vulkan and GLFW. 900 scanned statues, 15.9 billion
triangles at full detail, drawn at 1920x1080 in 1.51 ms on an RX 9070 XT with soft
shadows, bounce light, ambient occlusion and antialiasing. A million instances take 1.78 ms.

```
colossus_build (C++20)                      colossus (Vulkan 1.3)
  scan ─▶ clusters of 128 triangles           stream pages from disk, on demand
       ─▶ group, lock, simplify, repeat       cull cells ─▶ instances ─▶ clusters
       ─▶ prove each level's error            mesh shaders + a compute rasterizer
       ─▶ bit-packed pages  ──── .cgeo ────▶  virtual shadow maps · gtao · taa
                                              (and the same pipeline in WebGPU)
```

The design premise is that "within a pixel" should be a proof, not an estimate. Each
level's error is an upper bound on its distance from the original scan, its projection
to the screen is bounded too, and errors only grow toward the root, so one comparison
per cluster picks exactly one level on every path with no tree to walk. Every level
indexes the original vertices, so a crack is exact, and every cut checked has none.

It takes real content too: the Smithsonian's George Washington scan streaming its own
texture, skinned and animated foxes, and a photoscanned pine forest of 753 million
triangles drawn in 5.6 ms. The repo has a
[head-to-head with meshoptimizer's reference builder](https://github.com/apollo-2006/colossus/tree/main/docs/compare),
**[a minute of it on video](https://apollo-2006.github.io/colossus/colossus.mp4)**, and the
[1.0 release](https://github.com/apollo-2006/colossus/releases/tag/v1.0).

![tests](https://img.shields.io/badge/builder%20%2B%20streamer%20tests-passing-1f6f43?style=flat-square&labelColor=0b1220)
![cracks](https://img.shields.io/badge/cracked%20edges-0-1f6f43?style=flat-square&labelColor=0b1220)
![triangles](https://img.shields.io/badge/15.9B%20triangles-1.51%20ms-1f6f43?style=flat-square&labelColor=0b1220)
![webgpu](https://img.shields.io/badge/WebGPU%20port-live-1f6f43?style=flat-square&labelColor=0b1220)

**[github.com/apollo-2006/colossus](https://github.com/apollo-2006/colossus)** · **[fly through it in your browser](https://apollo-2006.github.io/colossus/)** (WebGPU; needs a desktop GPU)

<div align="center"><img src="./assets/divider-v2.svg" width="100%" alt=""></div>

## live demos

Every demo runs the project's own code in your browser: C and C++ compiled to WebAssembly, Python under
Pyodide, TypeScript and JavaScript as written, WGSL on your GPU. GitHub Actions builds each one from its repository and
publishes it to Pages.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/colossus/"><img src="./assets/demos/colossus.jpg" alt="colossus live demo"></a>
<br><b><a href="https://github.com/apollo-2006/colossus">colossus</a></b><br>
the renderer above in WebGPU: streamed clusters, two rasterizers, virtual shadow maps, a crowd up to a million
</td>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/nexus_cluster/"><img src="./assets/demos/nexus_cluster.jpg" alt="nexus_cluster live demo"></a>
<br><b><a href="https://github.com/apollo-2006/nexus_cluster">nexus_cluster</a></b><br>
Raft from the paper, with a simulation that checks the safety properties at every step
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/nano_match/"><img src="./assets/demos/nano_match.jpg" alt="nano_match live demo"></a>
<br><b><a href="https://github.com/apollo-2006/nano_match">nano_match</a></b><br>
limit order book, no allocation after startup: 12M requests/s at a 50ns median on one core
</td>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/photon_tracer/"><img src="./assets/demos/photon_tracer.jpg" alt="photon_tracer live demo"></a>
<br><b><a href="https://github.com/apollo-2006/photon_tracer">photon_tracer</a></b><br>
path tracer with no libraries: 1080p at 50 spp in half a second on 32 threads
</td>
</tr>
</table>

<details>
<summary><b>7 more demos</b></summary>
<br>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/oracle-of-delphi/"><img src="./assets/demos/oracle-of-delphi.jpg" alt="oracle-of-delphi live demo"></a>
<br><b><a href="https://github.com/apollo-2006/oracle-of-delphi">oracle-of-delphi</a></b><br>
the real HUD of a fully local voice assistant, with a scripted core standing in for the local GPU
</td>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/nexus_editor/"><img src="./assets/demos/nexus_editor.jpg" alt="nexus_editor live demo"></a>
<br><b><a href="https://github.com/apollo-2006/nexus_editor">nexus_editor</a></b><br>
collaborative editing on a fractional index CRDT with string positions and tombstones
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/custom_mem_alloc/"><img src="./assets/demos/custom_mem_alloc.jpg" alt="custom_mem_alloc live demo"></a>
<br><b><a href="https://github.com/apollo-2006/custom_mem_alloc">custom_mem_alloc</a></b><br>
allocator over one <code>mmap</code> region: first fit, splitting, neighbour coalescing, benchmarked against glibc
</td>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/neon_vm/"><img src="./assets/demos/neon_vm.jpg" alt="neon_vm live demo"></a>
<br><b><a href="https://github.com/apollo-2006/neon_vm">neon_vm</a></b><br>
stack based bytecode VM with bounds checked single step dispatch and a step through debugger
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/cpu_rasterizer/"><img src="./assets/demos/cpu_rasterizer.jpg" alt="cpu_rasterizer live demo"></a>
<br><b><a href="https://github.com/apollo-2006/cpu_rasterizer">cpu_rasterizer</a></b><br>
a full 3D pipeline in plain JavaScript with no graphics API, 0.43 ms a frame
</td>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/rasterizer_engine/"><img src="./assets/demos/rasterizer_engine.jpg" alt="rasterizer_engine live demo"></a>
<br><b><a href="https://github.com/apollo-2006/rasterizer_engine">rasterizer_engine</a></b><br>
the same idea in C++ and SDL2: culling, flat shading and a depth buffer on the CPU
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://apollo-2006.github.io/nexus_db/"><img src="./assets/demos/nexus_db.jpg" alt="nexus_db live demo"></a>
<br><b><a href="https://github.com/apollo-2006/nexus_db">nexus_db</a></b><br>
LSM key value store: skip list memtable, write ahead log, SSTables and tombstones
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

</details>

<div align="center"><img src="./assets/divider-v2.svg" width="100%" alt=""></div>

### smaller things

- **[thermal_monitor](https://github.com/apollo-2006/thermal_monitor)** &nbsp; terminal daemon logging CPU load, package temperature and memory to SQLite twice a second
- **[terminal_dashboard](https://github.com/apollo-2006/terminal_dashboard)** &nbsp; terminal system monitor with live AMD GPU sensors on Windows and Linux
- **[cal-cli](https://github.com/apollo-2006/cal-cli)** &nbsp; macro tracking from the command line, because logging a meal should be one command
- **[valo_scout](https://github.com/apollo-2006/valo_scout)** &nbsp; Valorant match analyzer, ranking games on combat and utility with a hand written heapsort
- **[radiant_slice](https://github.com/apollo-2006/radiant_slice)** &nbsp; tactical FPS systems in Unreal Engine 5 C++: counter strafing, spray patterns, lag compensation

### currently

Working through machine learning from classical computer vision upward, rather than
collecting tutorials. Two time national MMA champion, 2020 to 2024. Looking for software
engineering internships.
