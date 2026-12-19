<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/km5-b6byx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="km5-b6byx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-up-left" /></template>
