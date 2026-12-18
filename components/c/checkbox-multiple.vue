<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adqxhqbvn.css';
import '../../css/l/ly7scms6x.css';
import '../../css/c/c2h68eb_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="adqxhqbvn"/><path class="ly7scms6x"/><path class="c2h68eb_p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:checkbox-multiple" /></template>
