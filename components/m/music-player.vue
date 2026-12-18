<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rit15jh4l.css';
import '../../css/t/t_9oy06sn.css';
import '../../css/v/v3g6xoxym.css';
import '../../css/q/qu_xg1bkk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rit15jh4l"/><rect class="t_9oy06sn"/><circle class="v3g6xoxym"/><circle class="qu_xg1bkk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:music-player" /></template>
