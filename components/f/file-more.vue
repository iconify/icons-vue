<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wam9bnsyc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wam9bnsyc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-more" /></template>
