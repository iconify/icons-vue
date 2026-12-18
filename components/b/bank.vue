<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/to6na-m5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="to6na-m5z"/><line x1="5.75" x2="5.75" y1="12.5" y2="17"/><line x1="9.75" x2="9.75" y1="12.5" y2="17"/><line x1="14.25" x2="14.25" y1="12.5" y2="17"/><line x1="18.25" x2="18.25" y1="12.5" y2="17"/><line x1="3.5" x2="20.5" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bank" /></template>
