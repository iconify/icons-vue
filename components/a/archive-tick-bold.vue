<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9fd70b0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n9fd70b0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-tick-bold" /></template>
