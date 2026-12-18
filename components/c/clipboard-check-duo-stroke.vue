<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdrem4yrp.css';
import '../../css/k/ktnic3b7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdrem4yrp"/><path class="ktnic3b7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clipboard-check-duo-stroke" /></template>
