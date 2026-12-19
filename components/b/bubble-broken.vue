<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/g/g2xfbwbsr.css';
import '../../css/z/zlhmg27kx.css';
import '../../css/c/c3tqaacjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="g2xfbwbsr"/><path class="zlhmg27kx"/><path class="c3tqaacjq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bubble-broken" /></template>
