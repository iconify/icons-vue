<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l7_awsbok.css';
import '../../css/c/comjhipbu.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/q/q1hge8_pg.css';
import '../../css/c/cy6q_pbnj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="l7_awsbok"/><path class="comjhipbu"/><circle class="k5cuun4bu"/><path class="q1hge8_pg"/><circle class="cy6q_pbnj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:breadcrumb" /></template>
