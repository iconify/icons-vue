<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jjlix8_3b.css';
import '../../css/d/daa1q5iho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jjlix8_3b"/><rect class="daa1q5iho"/><line x1="8" x2="16" y1="14" y2="14"/><line x1="12" x2="12" y1="10" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sim-card" /></template>
