<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vripjtb0w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="vripjtb0w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:drum" /></template>
