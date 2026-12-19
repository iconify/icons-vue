<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtfxeab3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtfxeab3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:greatwall" /></template>
