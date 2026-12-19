<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_ecacbcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s_ecacbcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-ai" /></template>
