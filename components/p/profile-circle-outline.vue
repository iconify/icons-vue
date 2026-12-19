<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hma1v313d.css';
import '../../css/c/clyrtr65n.css';
import '../../css/m/muh2glplc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hma1v313d"/><path class="clyrtr65n"/><path class="muh2glplc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-circle-outline" /></template>
