<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/n/n73pbuwgr.css';
import '../../css/z/z1_2f3d9v.css';
import '../../css/m/mcc6f7brl.css';
import '../../css/r/rn_r0qbmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="n73pbuwgr"/><path class="z1_2f3d9v"/><path class="mcc6f7brl"/><path class="rn_r0qbmy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-pull-request-duotone" /></template>
