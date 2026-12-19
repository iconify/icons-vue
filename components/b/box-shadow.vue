<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtto_t2na.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtto_t2na"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-shadow" /></template>
