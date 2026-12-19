<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fpljjl4dz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fpljjl4dz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-up-left" /></template>
