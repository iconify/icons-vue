<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qwusw9dqt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qwusw9dqt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:esphome-logo" /></template>
