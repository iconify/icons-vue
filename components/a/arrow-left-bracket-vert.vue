<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6n98dbxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6n98dbxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-left-bracket-vert" /></template>
