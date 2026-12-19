<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/odt_-nbtd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="odt_-nbtd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-unordered" /></template>
