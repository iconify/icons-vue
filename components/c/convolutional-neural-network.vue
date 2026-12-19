<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1rvn7bdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1rvn7bdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:convolutional-neural-network" /></template>
