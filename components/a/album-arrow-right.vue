<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g55h6-bmi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g55h6-bmi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:album-arrow-right" /></template>
