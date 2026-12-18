<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tthpocfrn.css';
import '../../css/e/ex9hcbb1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tthpocfrn"/><path class="ex9hcbb1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:linkedin-duo-stroke" /></template>
