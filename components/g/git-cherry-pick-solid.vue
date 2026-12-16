<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/o3tkexboj.css';
import '../../css/q/q-4_wdsnq.css';
import '../../css/e/e3b195biw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o3tkexboj wm-k"/><path class="q-4_wdsnq wm-a"/><path class="e3b195biw wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:git-cherry-pick-solid" /></template>
