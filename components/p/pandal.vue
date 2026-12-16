<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e85mg4bvp.css';
import '../../css/c/c5n4sdbal.css';
import '../../css/m/mf93u0w6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e85mg4bvp wm-k"/><path class="c5n4sdbal"/><path class="mf93u0w6a wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pandal" /></template>
