<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i2x13e2kj.css';
import '../../css/w/wk2-h0bju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i2x13e2kj"/><path class="wk2-h0bju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-circle-duo-stroke" /></template>
