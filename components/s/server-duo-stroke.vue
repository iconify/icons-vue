<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kl0swwbld.css';
import '../../css/t/tvjls2c7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kl0swwbld"/><path class="tvjls2c7g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:server-duo-stroke" /></template>
