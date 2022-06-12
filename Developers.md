PimaxXR can be used to develop OpenXR applications without going through SteamVR.

The following features/extensions are supported:

| Feature | Extension | Notes/Limitations |
| --- | --- | --- |
| Projection layers | - | [1] |
| Quad layers | - | [1] [2] |
| Depth | `XR_KHR_composition_layer_depth` | [3] |
| Stage space | - | [4] |
| Direct3D 11 | `XR_KHR_D3D11_enable` | - |
| Direct3D 12 | `XR_KHR_D3D12_enable` | - |
| Vulkan | `XR_KHR_vulkan_enable`, `XR_KHR_vulkan_enable2` | [5] |
| Hidden area mesh | `XR_KHR_visibility_mask` | [6] |
| Advanced tracing | - | [7] |
| Debugging with RenderDoc | - | - |
| Timestamp conversion | `XR_KHR_win32_convert_performance_counter_time` | - |

The following features are not supported:

| Feature | Extension | Status |
| --- | --- | --- |
| `XrAction`/`XrActionSpace` (motion controllers support) | - | Not planned |
| Parallel projections | - | Investigating |
| Hand tracking module | `XR_EXT_hand_tracking` | Provided through [Ultraleap API layer](https://github.com/ultraleap/OpenXRHandTracking) |
| Eye tracking module | `XR_EXT_eye_gaze_interaction` | Not planned |
| OpenGL | `XR_KHR_opengl_enable` | Not planned |

[1] `XrCompositionLayerFlags` are ignored, and assumed to be `XR_COMPOSITION_LAYER_BLEND_TEXTURE_SOURCE_ALPHA_BIT`.

[2] `XrCompositionLayerQuad::eyeVisibility` is ignored and assumed to be `XR_EYE_VISIBILITY_BOTH`.

[3] Using the depth/stencil format D32_S8 requires an additional pass inside the runtime and may come with a performance penalty.

[4] Floor height for the Stage space is queried from PiTool.

[5] When using `XR_KHR_vulkan_enable`, care must be taken by the application to enable timeline semaphores (append a `VkPhysicalDeviceTimelineSemaphoreFeatures` struct to the call to `vkCreateDevice()`).

[6] Only `XR_VISIBILITY_MASK_TYPE_HIDDEN_TRIANGLE_MESH_KHR` is supported. Other meshes will be empty.

[7] See [[Capturing debug traces]].