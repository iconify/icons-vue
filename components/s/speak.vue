<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oufry0boq.css';
import '../../css/y/yf45jzbnw.css';
import '../../css/w/w_crf20ex.css';
import '../../css/m/mq2ipbcij.css';
import '../../css/s/sghkjef1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oufry0boq"/><path class="yf45jzbnw"/><path class="w_crf20ex"/><path class="mq2ipbcij"/><path class="sghkjef1s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:speak" /></template>
