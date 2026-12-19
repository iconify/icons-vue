<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m1b7u5b5k.css';
import '../../css/o/oqucjmbfw.css';
import '../../css/t/tvhwf_bzt.css';
import '../../css/p/p5o9rabqa.css';
import '../../css/s/s97omvf9o.css';
import '../../css/r/r9trrzbgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m1b7u5b5k"/><path class="oqucjmbfw"/><path class="tvhwf_bzt"/><path class="p5o9rabqa"/><path class="s97omvf9o"/><path class="r9trrzbgm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-cirlce-add-outline" /></template>
