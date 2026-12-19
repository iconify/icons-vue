<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fej0p0m9o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fej0p0m9o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:autonio-niox-bold" /></template>
