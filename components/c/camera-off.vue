<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/v/vb6u1lbym.css';
import '../../css/w/wcx5igbpn.css';
import '../../css/s/s2m4occtn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="vb6u1lbym"/><path class="wcx5igbpn"/><path class="s2m4occtn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:camera-off" /></template>
