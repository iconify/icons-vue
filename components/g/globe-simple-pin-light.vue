<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ia106eizl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ia106eizl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-pin-light" /></template>
