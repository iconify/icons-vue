<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y0_lew_8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y0_lew_8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-broken" /></template>
