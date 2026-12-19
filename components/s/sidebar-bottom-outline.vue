<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i3qigib_v.css';
import '../../css/h/hcaklbc0l.css';
import '../../css/m/mtsoh4b_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i3qigib_v"/><path class="hcaklbc0l"/><path class="mtsoh4b_i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sidebar-bottom-outline" /></template>
