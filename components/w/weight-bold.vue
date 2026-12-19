<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2ix5dhwj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2ix5dhwj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:weight-bold" /></template>
