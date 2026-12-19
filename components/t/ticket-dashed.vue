<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2gznjbbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2gznjbbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ticket-dashed" /></template>
