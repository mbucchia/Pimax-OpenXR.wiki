PimaxXR can be used to develop OpenXR applications without going through SteamVR.

**PimaxXR is not a compliant runtime.** It does not pass the Khronos OpenXR [Conformance Test Suite](https://github.com/KhronosGroup/OpenXR-CTS). When running most applications, this limitation does not matter. However, when developing an OpenXR application exclusively with PimaxXR, there are risks that the application may not operate correctly on other platforms. Therefore it is recommended to always validate applications using a conformant OpenXR runtime.

The following features/extensions are supported:

| Feature | Extension(s) | Notes/Limitations |
| --- | --- | --- |
| Projection layers | - | [1] |
| Quad layers | - | [1] [2] |
| Depth submission | `XR_KHR_composition_layer_depth` | [3] |
| Direct3D 11 | `XR_KHR_D3D11_enable` | - |
| Direct3D 12 | `XR_KHR_D3D12_enable` | - |
| Vulkan | `XR_KHR_vulkan_enable`, `XR_KHR_vulkan_enable2` | [4] |
| OpenGL | `XR_KHR_opengl_enable` | - |
| Hidden area mesh | `XR_KHR_visibility_mask` | [5] |
| Parallel projection | - | - |
| Stage reference space | - | - |
| Motion controllers | - | [6] |
| Finger sensing (Valve Index) | `XR_EXT_hand_tracking` | - |
| Playspace guardian | - | [7] |
| Timestamp conversion | `XR_KHR_win32_convert_performance_counter_time` | - |
| Smart Smoothing+ | - | [8] |
| 32-bit support | - | - |
| Advanced tracing | - | [9] |
| Debugging with RenderDoc | - | - |

The following features are not supported:

| Feature | Extension | Status |
| --- | --- | --- |
| Vive trackers | `XR_HTCX_vive_tracker_interaction` | In development |
| Mirror window | - | In development |
| Hand tracking module | `XR_EXT_hand_tracking` | Provided through [Ultraleap API layer](https://github.com/ultraleap/OpenXRHandTracking) |
| Eye tracking module | `XR_EXT_eye_gaze_interaction` | Not planned |

[1] `XrCompositionLayerFlags` are ignored, and assumed to be `XR_COMPOSITION_LAYER_BLEND_TEXTURE_SOURCE_ALPHA_BIT`.

[2] `XrCompositionLayerQuad::eyeVisibility` is ignored and assumed to be `XR_EYE_VISIBILITY_BOTH`.

[3] Using the depth/stencil format D32_S8 requires an additional pass inside the runtime and may come with a performance penalty.

[4] When using `XR_KHR_vulkan_enable`, care must be taken by the application to enable timeline semaphores (append a `VkPhysicalDeviceTimelineSemaphoreFeatures` struct to the call to `vkCreateDevice()`).

[5] Only `XR_VISIBILITY_MASK_TYPE_HIDDEN_TRIANGLE_MESH_KHR` is supported. Other meshes will be empty.

[6] Tested with HTC Vive and Valve Index controllers.

[7] Playspace definition is limited to a circular shape.

[8] Smart Smoothing+ uses the Smart Smoothing capabilities of `pi_server` and enhances it with its own frame timing algorithm.

[9] See [[Capturing debug traces]].
