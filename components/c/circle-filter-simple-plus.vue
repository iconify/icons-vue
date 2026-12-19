<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7s7ddc6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7s7ddc6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-filter-simple-plus" /></template>
