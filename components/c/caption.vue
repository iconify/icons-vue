<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/db1spzbid.css';
import '../../css/p/pm4y4gyfi.css';
import '../../css/b/bo5dmyqyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="db1spzbid"/><path class="pm4y4gyfi"/><circle class="bo5dmyqyb"/><line x1="5" x2="19" y1="17.5" y2="17.5"/><line x1="8" x2="16" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:caption" /></template>
