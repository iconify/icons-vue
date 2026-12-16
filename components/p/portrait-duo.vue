<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/crry5-n9o.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dhghmsbxm.css';
import '../../css/r/rswdzqliu.css';
import '../../css/n/nxk3wn4qi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="crry5-n9o secondary"/><g class="dt0cm9dhy primary"><path class="dhghmsbxm"/><path class="rswdzqliu"/><path class="nxk3wn4qi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:portrait-duo" /></template>
