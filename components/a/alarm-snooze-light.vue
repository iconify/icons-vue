<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3m66fbmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="x3m66fbmx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-snooze-light" /></template>
