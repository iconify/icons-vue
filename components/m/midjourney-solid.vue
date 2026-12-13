<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f3ey-ubnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f3ey-ubnl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:midjourney-solid" /></template>
