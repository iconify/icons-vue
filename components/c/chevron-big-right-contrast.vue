<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/du8l99e2s.css';
import '../../css/k/ktf1s6csc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du8l99e2s"/><path class="ktf1s6csc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-right-contrast" /></template>
