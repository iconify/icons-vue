<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bcor9nb5n.css';
import '../../css/k/ks9qpcccz.css';
import '../../css/u/uq9wtxb6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bcor9nb5n"/><path class="ks9qpcccz"/><path class="uq9wtxb6w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:path-2-bulk" /></template>
