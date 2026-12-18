<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wjdxlc6cl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wjdxlc6cl"/><line x1="6.5" x2="6.5" y1="10.25" y2="13.75"/><line x1="4.98" x2="8.02" y1="11.13" y2="12.88"/><line x1="8.02" x2="4.98" y1="11.13" y2="12.88"/><line x1="12" x2="12" y1="10.25" y2="13.75"/><line x1="10.48" x2="13.52" y1="11.13" y2="12.88"/><line x1="13.52" x2="10.48" y1="11.13" y2="12.88"/><line x1="17.5" x2="17.5" y1="10.25" y2="13.75"/><line x1="15.98" x2="19.02" y1="11.13" y2="12.88"/><line x1="19.02" x2="15.98" y1="11.13" y2="12.88"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:data-masking" /></template>
