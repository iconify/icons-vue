<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n73pbuwgr.css';
import '../../css/z/z1_2f3d9v.css';
import '../../css/u/uqf1bvbrx.css';
import '../../css/g/gfvy7wtre.css';
import '../../css/r/rn_r0qbmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n73pbuwgr"/><path class="z1_2f3d9v"/><path class="uqf1bvbrx"/><path class="gfvy7wtre"/><path class="rn_r0qbmy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-pull-request-draft" /></template>
