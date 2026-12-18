<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/stjww5j2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="15.5" x2="3.5" y1="12" y2="12"/><path class="stjww5j2w"/><line x1="20" x2="20" y1="5" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-left-from-line" /></template>
