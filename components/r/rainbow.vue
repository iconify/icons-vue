<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m3iym5-2n.css';
import '../../css/j/ja-d7-b4a.css';
import '../../css/y/yykei3bja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m3iym5-2n"/><path class="ja-d7-b4a"/><path class="yykei3bja"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rainbow" /></template>
