<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u5sg45bbs.css';
import '../../css/u/uidt7gbju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u5sg45bbs"/><path class="uidt7gbju"/><line x1="12" x2="12" y1="17.5" y2="21"/><line x1="4" x2="20" y1="4" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mic-off" /></template>
