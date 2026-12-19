<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/j/j6t2hobtv.css';
import '../../css/g/g09g8ibrd.css';
import '../../css/v/vf29wgbwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="j6t2hobtv"/><path class="g09g8ibrd"/><path class="vf29wgbwm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-high" /></template>
