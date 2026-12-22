<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0_9zi46h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="v0_9zi46h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:meduzavpn-light" /></template>
