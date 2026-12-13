<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwg62l2vg.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iytcvwbwg.css';
import '../../css/i/in2891tur.css';
import '../../css/t/tirf0kt8u.css';
import '../../css/b/b-130br5q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwg62l2vg secondary"/><g class="dt0cm9dhy primary"><path class="iytcvwbwg"/><path class="in2891tur"/><path class="tirf0kt8u"/><path class="b-130br5q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:intercom-duo" /></template>
