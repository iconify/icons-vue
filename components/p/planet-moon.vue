<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-my44-jd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-my44-jd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:planet-moon" /></template>
