<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wv5t87b6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="wv5t87b6g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:spouted-oil-lamp-with-flame" /></template>
