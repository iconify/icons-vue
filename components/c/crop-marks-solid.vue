<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0ru47bjs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0ru47bjs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:crop-marks-solid" /></template>
