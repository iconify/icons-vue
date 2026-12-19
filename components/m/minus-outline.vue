<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lnz8hfawb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lnz8hfawb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:minus-outline" /></template>
