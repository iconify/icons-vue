<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cmmg307ey.css';
import '../../css/n/n8eb0i69z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="cmmg307ey"/><path class="n8eb0i69z"/><line x1="2.5" x2="18.5" y1="11.5" y2="11.5"/><line x1="5.5" x2="8.5" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:credit-cards" /></template>
