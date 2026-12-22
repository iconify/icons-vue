<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/g/gs_89hbvf.css';
import '../../css/w/w4jng1hze.css';
import '../../css/l/lf2d9ybrh.css';
import '../../css/b/beq2e-ask.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="gs_89hbvf"/><path class="w4jng1hze"/><path class="lf2d9ybrh"/><path class="beq2e-ask"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:archive-restore" /></template>
