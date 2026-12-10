<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rd25vo9rl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="rd25vo9rl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-europe-light" /></template>
