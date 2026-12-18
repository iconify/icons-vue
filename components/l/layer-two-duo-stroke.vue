<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ojcoecnuj.css';
import '../../css/u/u6dur30mq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ojcoecnuj"/><path class="u6dur30mq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-two-duo-stroke" /></template>
