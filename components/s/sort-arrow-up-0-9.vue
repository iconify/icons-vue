<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ucke66bnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ucke66bnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-up-0-9" /></template>
