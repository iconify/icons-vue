<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n1-z3xl5w.css';
import '../../css/g/gqivrr8lt.css';
import '../../css/w/wwe_d6-ii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n1-z3xl5w"/><circle class="gqivrr8lt"/><path class="wwe_d6-ii"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rocket" /></template>
