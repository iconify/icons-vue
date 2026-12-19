<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tb6o5p6-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tb6o5p6-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-arrow-up-right" /></template>
