<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i8ct9gb0o.css';
import '../../css/i/i9ede2bif.css';
import '../../css/j/jwbzipj2t.css';
import '../../css/z/ziv4ur4pi.css';
import '../../css/s/sv5wzwbww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i8ct9gb0o"/><path class="i9ede2bif"/><path class="jwbzipj2t"/><path class="ziv4ur4pi"/><path class="sv5wzwbww"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-cross-outline" /></template>
