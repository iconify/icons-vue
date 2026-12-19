<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zc9q6cbcq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zc9q6cbcq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:squares-overlap-diagonal" /></template>
