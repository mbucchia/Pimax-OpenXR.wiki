PimaxXR can be used to develop OpenXR applications without going through SteamVR.

The following features/extensions are supported:

| Feature | Extension | Notes/Limitations |
| --- | --- | --- |
| Projection layers | - | [1] |
| Quad layers | - | [1] [2] |
| Depth submission | `XR_KHR_composition_layer_depth` | [3] |
| Stage reference space | - | [4] |
| Direct3D 11 | `XR_KHR_D3D11_enable` | - |
| Direct3D 12 | `XR_KHR_D3D12_enable` | [5] |
| Vulkan | `XR_KHR_vulkan_enable`, `XR_KHR_vulkan_enable2` | [5] [6] |
| Hidden area mesh | `XR_KHR_visibility_mask` | [7] |
| Parallel projection | - | - |
| Advanced tracing | - | [8] |
| Debugging with RenderDoc | - | - |
| Timestamp conversion | `XR_KHR_win32_convert_performance_counter_time` | - |
| Motion controllers | - | [9] |

The following features are not supported:

| Feature | Extension | Status |
| --- | --- | --- |
| Hand tracking module | `XR_EXT_hand_tracking` | Provided through [Ultraleap API layer](https://github.com/ultraleap/OpenXRHandTracking) |
| Eye tracking module | `XR_EXT_eye_gaze_interaction` | Not planned |
| OpenGL | `XR_KHR_opengl_enable` | Not planned |

[1] `XrCompositionLayerFlags` are ignored, and assumed to be `XR_COMPOSITION_LAYER_BLEND_TEXTURE_SOURCE_ALPHA_BIT`.

[2] `XrCompositionLayerQuad::eyeVisibility` is ignored and assumed to be `XR_EYE_VISIBILITY_BOTH`.

[3] Using the depth/stencil format D32_S8 requires an additional pass inside the runtime and may come with a performance penalty.

[4] Floor height for the Stage space is queried from PiTool.

[5] Swapchain images are currently not transitioned to the correct layout upon acquire/release. The application must perform the transitions.

[6] When using `XR_KHR_vulkan_enable`, care must be taken by the application to enable timeline semaphores (append a `VkPhysicalDeviceTimelineSemaphoreFeatures` struct to the call to `vkCreateDevice()`).

[7] Only `XR_VISIBILITY_MASK_TYPE_HIDDEN_TRIANGLE_MESH_KHR` is supported. Other meshes will be empty.

[8] See [[Capturing debug traces]].

[9] Tested with HTC Vive controllers only. Currently has several limitations such as: - no ability to locate controllers relative to the headset and vice-versa (the local or stage space must be used as a base space), - no built-in fallback bindings (if the application does not provide HTC Vive or Valve Index bindings), - no support for multiple bound sources, - no aim pose offset.