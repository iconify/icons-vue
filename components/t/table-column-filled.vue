<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wflgppbmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wflgppbmh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:table-column-filled" /></template>
