<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f__8w9cby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f__8w9cby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-open-plus" /></template>
