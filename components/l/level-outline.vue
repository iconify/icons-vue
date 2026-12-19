<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/kmo3rwyuy.css';
import '../../css/h/hoc2umb3d.css';
import '../../css/e/e5rfa2dof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kmo3rwyuy"/><path class="hoc2umb3d"/><path class="e5rfa2dof"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:level-outline" /></template>
