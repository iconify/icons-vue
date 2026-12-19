<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/neyp6pkzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="neyp6pkzd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-bottom-twotone" /></template>
