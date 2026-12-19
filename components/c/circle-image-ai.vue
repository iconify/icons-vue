<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/taj2pgdbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="taj2pgdbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-ai" /></template>
