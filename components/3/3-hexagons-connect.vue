<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bcr0s7e8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bcr0s7e8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-hexagons-connect" /></template>
