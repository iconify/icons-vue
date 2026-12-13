<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l4pv0524g.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/euw_0nbng.css';
import '../../css/r/rdnm2xq2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l4pv0524g secondary"/><g class="dt0cm9dhy primary"><path class="euw_0nbng"/><path class="rdnm2xq2u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:grok-build-duo" /></template>
