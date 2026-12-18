<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lu56ac1uc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lu56ac1uc"/><line x1="7.5" x2="9" y1="16" y2="16"/><line x1="11.25" x2="12.75" y1="16" y2="16"/><line x1="15" x2="16.5" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:factory" /></template>
