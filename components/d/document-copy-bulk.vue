<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/iecun0b8k.css';
import '../../css/t/tunie4otz.css';
import '../../css/h/hp9jxgk4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="iecun0b8k"/><path class="tunie4otz"/><path class="hp9jxgk4f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-copy-bulk" /></template>
