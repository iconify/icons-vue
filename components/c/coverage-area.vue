<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o-hi97bwd.css';
import '../../css/g/g815fxa4m.css';
import '../../css/l/lsa2fbbpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o-hi97bwd"/><circle class="g815fxa4m"/><path class="lsa2fbbpv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coverage-area" /></template>
