<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u34k7p6ll.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vcy4yzbxr.css';
import '../../css/v/v5wwi-bdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary u34k7p6ll"/><g class="dt0cm9dhy primary"><path class="vcy4yzbxr"/><path class="v5wwi-bdo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:postgresql-duo" /></template>
