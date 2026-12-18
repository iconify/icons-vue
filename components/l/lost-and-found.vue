<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kdxku_wtz.css';
import '../../css/s/shxjwv2xi.css';
import '../../css/u/uoee961up.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kdxku_wtz"/><path class="shxjwv2xi"/><circle class="uoee961up"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lost-and-found" /></template>
