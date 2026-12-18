<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e9-7-8-2z.css';
import '../../css/w/w_kl-6irg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="e9-7-8-2z"/><path class="w_kl-6irg"/><line x1="10.25" x2="10.25" y1="17.25" y2="21"/><line x1="13.75" x2="13.75" y1="17.25" y2="21"/><line x1="8.86" x2="5.75" y1="11.5" y2="13.75"/><line x1="15.14" x2="18.25" y1="11.5" y2="13.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:woman" /></template>
