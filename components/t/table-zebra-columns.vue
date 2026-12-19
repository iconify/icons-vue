<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s912b7q8z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s912b7q8z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-zebra-columns" /></template>
