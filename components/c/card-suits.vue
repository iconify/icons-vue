<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxfo5v4iw.css';
import '../../css/n/nqfk5pjdz.css';
import '../../css/x/xfuncqbbl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxfo5v4iw"/><path class="nqfk5pjdz"/><path class="xfuncqbbl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:card-suits" /></template>
