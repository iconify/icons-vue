<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmqy3f1xk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mmqy3f1xk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-star-bold" /></template>
