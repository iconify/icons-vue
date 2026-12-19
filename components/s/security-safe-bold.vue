<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rqoxrccqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rqoxrccqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-safe-bold" /></template>
