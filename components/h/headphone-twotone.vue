<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nccq71bns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nccq71bns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:headphone-twotone" /></template>
