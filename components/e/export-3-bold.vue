<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kp267-0ba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kp267-0ba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:export-3-bold" /></template>
