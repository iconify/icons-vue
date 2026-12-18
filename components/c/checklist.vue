<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rybryb0to.css';
import '../../css/f/fgr6dkbls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rybryb0to"/><rect class="fgr6dkbls"/><line x1="11.5" x2="20.5" y1="5.5" y2="5.5"/><line x1="11.5" x2="20.5" y1="12" y2="12"/><line x1="11.5" x2="20.5" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:checklist" /></template>
