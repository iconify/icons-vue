<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hcecwib7p.css';
import '../../css/b/biacojbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hcecwib7p"/><path class="biacojbzy"/><line x1="13.5" x2="13.5" y1="10" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:service-dog" /></template>
