<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxhd8p3pu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxhd8p3pu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fork-spoon" /></template>
