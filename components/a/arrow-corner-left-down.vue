<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipihq8bif.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ipihq8bif"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-left-down" /></template>
