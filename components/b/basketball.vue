<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u9u-775-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u9u-775-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:basketball" /></template>
