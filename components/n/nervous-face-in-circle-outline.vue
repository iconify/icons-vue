<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qto8wwrwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="qto8wwrwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:nervous-face-in-circle-outline" /></template>
