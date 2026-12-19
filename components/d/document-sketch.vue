<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vrqe1fbxi.css';
import '../../css/n/noyz8j3kg.css';
import '../../css/e/e1xx2bl1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vrqe1fbxi"/><path class="noyz8j3kg"/><path class="e1xx2bl1k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-sketch" /></template>
