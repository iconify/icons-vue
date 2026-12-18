<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l-s9wqb-n.css';
import '../../css/k/kji2bhbmy.css';
import '../../css/o/o-7p30b-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="l-s9wqb-n"/><circle class="kji2bhbmy"/><circle class="o-7p30b-y"/><line x1="8" x2="20" y1="6" y2="6"/><line x1="12.5" x2="20" y1="12" y2="12"/><line x1="12.5" x2="20" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:list-nested" /></template>
