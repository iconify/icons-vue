<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/c/cl9ykbcbu.css';
import '../../css/l/l8m18vbkv.css';
import '../../css/t/tiiy8kboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="cl9ykbcbu wm-k"/><path class="l8m18vbkv wm-a"/><path class="tiiy8kboq wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:superscript" /></template>
