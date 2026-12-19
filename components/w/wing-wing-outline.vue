<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g3fw41zos.css';
import '../../css/p/p1cuxvbvu.css';
import '../../css/l/lzsez1bvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g3fw41zos"/><path class="p1cuxvbvu"/><path class="lzsez1bvp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wing-wing-outline" /></template>
