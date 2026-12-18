<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/usf8rvbcr.css';
import '../../css/t/tmgntrbby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usf8rvbcr"/><path class="tmgntrbby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tv-contrast" /></template>
