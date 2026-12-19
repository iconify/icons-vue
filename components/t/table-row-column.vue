<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/axgn0fbjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="axgn0fbjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-row-column" /></template>
