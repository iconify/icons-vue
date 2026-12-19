<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i3y2kcb8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i3y2kcb8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-pencil-corner" /></template>
