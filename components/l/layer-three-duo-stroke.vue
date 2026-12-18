<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h11vsuspo.css';
import '../../css/r/rdbyxwbov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h11vsuspo"/><path class="rdbyxwbov"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-three-duo-stroke" /></template>
