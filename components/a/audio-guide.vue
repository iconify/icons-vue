<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tdj55zs3y.css';
import '../../css/i/ip46zreof.css';
import '../../css/j/jd7u-9bmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="tdj55zs3y"/><line x1="7" x2="10.5" y1="6.5" y2="6.5"/><circle class="ip46zreof"/><path class="jd7u-9bmp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:audio-guide" /></template>
