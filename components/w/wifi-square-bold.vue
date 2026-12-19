<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nqjmcccdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nqjmcccdc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wifi-square-bold" /></template>
