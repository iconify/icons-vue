<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p8ejlc39z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p8ejlc39z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:iost-iost-bold" /></template>
