<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/le_y9uf0g.css';
import '../../css/x/xxwsh5bhc.css';
import '../../css/z/ztwkw5bdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="le_y9uf0g"/><path class="xxwsh5bhc"/><path class="ztwkw5bdy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:color-swatch-bulk" /></template>
