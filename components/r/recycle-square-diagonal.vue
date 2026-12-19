<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qkmaghzrs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qkmaghzrs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-diagonal" /></template>
