<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lp3zrnb_s.css';
import '../../css/j/jztlth9ed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lp3zrnb_s"/><rect class="jztlth9ed"/><line x1="9" x2="15" y1="10" y2="10"/><line x1="9" x2="12.5" y1="13.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:modal" /></template>
