<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/csw6d8ecx.css';
import '../../css/d/dtrvxwmis.css';
import '../../css/t/t2h36_btm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="csw6d8ecx"/><path class="dtrvxwmis"/><path class="t2h36_btm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-octagon-bulk" /></template>
