<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzvevy05b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzvevy05b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-dashed-dot" /></template>
