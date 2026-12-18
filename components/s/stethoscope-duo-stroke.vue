<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q0g36o44w.css';
import '../../css/s/sdtq7qbwh.css';
import '../../css/t/tccuefbvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q0g36o44w"/><path class="sdtq7qbwh"/><path class="tccuefbvc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:stethoscope-duo-stroke" /></template>
