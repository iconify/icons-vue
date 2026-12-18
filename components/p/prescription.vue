<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/skt8xiv2c.css';
import '../../css/n/ntbi4_blj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="skt8xiv2c"/><path class="ntbi4_blj"/><line x1="10" x2="13.25" y1="10.5" y2="14.25"/><line x1="13.25" x2="10.25" y1="10.75" y2="14"/><line x1="7.75" x2="11.25" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:prescription" /></template>
