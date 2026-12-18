<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/ro-otk7ml.css';
import '../../css/f/fqmonccmg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ro-otk7ml"/><rect class="fqmonccmg"/><line x1="6" x2="6" y1="7" y2="17"/><line x1="18" x2="18" y1="7" y2="17"/><line x1="9" x2="15" y1="10.5" y2="10.5"/><line x1="9" x2="13.5" y1="13.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scroll" /></template>
