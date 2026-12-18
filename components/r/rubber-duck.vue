<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/ru-2f5b_l.css';
import '../../css/i/if-7g3bid.css';
import '../../css/o/o9gyqbdyk.css';
import '../../css/r/rkucoccwp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ru-2f5b_l"/><path class="if-7g3bid"/><circle class="o9gyqbdyk"/><path class="rkucoccwp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rubber-duck" /></template>
