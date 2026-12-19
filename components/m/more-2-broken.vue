<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/shj8-67ph.css';
import '../../css/f/fnfi0yiwp.css';
import '../../css/s/sw4v-vbpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="shj8-67ph"/><path class="fnfi0yiwp"/><path class="sw4v-vbpa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:more-2-broken" /></template>
