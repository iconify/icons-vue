<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-zjo8k1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-zjo8k1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-arrow-right" /></template>
