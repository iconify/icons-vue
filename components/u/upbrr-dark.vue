<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fo75vrbei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fo75vrbei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:upbrr-dark" /></template>
