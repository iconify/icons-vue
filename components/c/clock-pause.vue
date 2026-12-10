<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p6f0jp9pm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p6f0jp9pm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pause" /></template>
