<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cp8i6abby.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ysn0h5qlw.css';
import '../../css/w/wihelwely.css';
import '../../css/l/l_7jtiuty.css';
import '../../css/o/ohbz16bjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cp8i6abby secondary"/><g class="dt0cm9dhy primary"><path class="ysn0h5qlw"/><path class="wihelwely"/><path class="l_7jtiuty"/><path class="ohbz16bjq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:calendar-record-duo" /></template>
