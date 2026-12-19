<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i1l6yzbby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i1l6yzbby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-2" /></template>
