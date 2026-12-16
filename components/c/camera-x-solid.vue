<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uw49-ubdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uw49-ubdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:camera-x-solid" /></template>
