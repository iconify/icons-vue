<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3xwm3-pw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="u3xwm3-pw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-user-light" /></template>
