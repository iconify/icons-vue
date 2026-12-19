<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3jk8_9aa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x3jk8_9aa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:headphone-outline" /></template>
