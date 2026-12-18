<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jc1kjybto.css';
import '../../css/v/vqu0-9v9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jc1kjybto"/><path class="vqu0-9v9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:award-medal-duo-stroke" /></template>
