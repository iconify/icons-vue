<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sr5r7g5bq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sr5r7g5bq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-ppt" /></template>
