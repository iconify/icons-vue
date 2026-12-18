<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_pzm8u1g.css';
import '../../css/h/h3v3urbru.css';
import '../../css/o/op3qa83om.css';
import '../../css/e/e3i9vqbgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_pzm8u1g"/><path class="h3v3urbru"/><circle class="op3qa83om"/><circle class="e3i9vqbgq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:octopus" /></template>
