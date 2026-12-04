<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i3arp2bct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="i3arp2bct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:lean4-wordmark" /></template>
