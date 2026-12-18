<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/djn6lybgu.css';
import '../../css/r/rp1b-7bpf.css';
import '../../css/t/t-67tfh7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="djn6lybgu"/><rect class="rp1b-7bpf"/><path class="t-67tfh7k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:electric-meter" /></template>
