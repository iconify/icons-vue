<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rv4sxjb8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rv4sxjb8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-mute-bold" /></template>
