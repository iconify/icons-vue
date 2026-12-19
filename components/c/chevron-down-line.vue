<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/monnteryg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="monnteryg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-down-line" /></template>
