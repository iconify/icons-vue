<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adqxhqbvn.css';
import '../../css/o/oue1k6bjx.css';
import '../../css/m/mu61up4vf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="adqxhqbvn"/><path class="oue1k6bjx"/><circle class="mu61up4vf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:images" /></template>
