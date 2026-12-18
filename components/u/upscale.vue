<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/npwo1wxid.css';
import '../../css/w/w87h3qw8j.css';
import '../../css/d/d0q4qccds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="npwo1wxid"/><path class="w87h3qw8j"/><path class="d0q4qccds"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:upscale" /></template>
