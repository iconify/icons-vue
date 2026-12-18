<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e06qwy-er.css';
import '../../css/p/pnt-a_blj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e06qwy-er"/><path class="pnt-a_blj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wallet-duo-stroke" /></template>
