<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n5fpypb1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="n5fpypb1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:spouted-oil-lamp" /></template>
