<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kx4bdm8do.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kx4bdm8do"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:reduce-motion-solid" /></template>
