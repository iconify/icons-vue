<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwk7h6bwr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwk7h6bwr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-line-vert-short" /></template>
