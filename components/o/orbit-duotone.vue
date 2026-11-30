<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/c/cpzc-_nnh.css';
import '../../css/g/gm1g0bbdw.css';
import '../../css/l/l7tz4wtzp.css';
import '../../css/l/le55sybqk.css';
import '../../css/o/odu51tbkx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="cpzc-_nnh"/><path class="gm1g0bbdw"/><path class="l7tz4wtzp"/><path class="le55sybqk"/><path class="odu51tbkx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:orbit-duotone" /></template>
