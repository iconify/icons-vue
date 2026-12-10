<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x5fwutb3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="x5fwutb3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-check-light" /></template>
