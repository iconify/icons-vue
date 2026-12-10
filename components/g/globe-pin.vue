<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vw5bdmbbv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="vw5bdmbbv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-pin" /></template>
