<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/desd4_bre.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pfashkbfz.css';
import '../../css/m/m9c3g74ye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="desd4_bre secondary"/><g class="dt0cm9dhy primary"><path class="pfashkbfz"/><path class="m9c3g74ye"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sketch-app-duo" /></template>
