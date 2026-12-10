<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hnxi6ymca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="hnxi6ymca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-heart-fill" /></template>
