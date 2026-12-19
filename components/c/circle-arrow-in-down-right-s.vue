<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tph6vji2j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tph6vji2j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-in-down-right-s" /></template>
