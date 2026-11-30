<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rm_x1ibzv.css';
import '../../css/y/yn5e7pb-a.css';
import '../../css/b/brndpsbgh.css';
import '../../css/e/etd814bol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rm_x1ibzv"/><path class="yn5e7pb-a"/><path class="brndpsbgh"/><path class="etd814bol"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hand-heart" /></template>
