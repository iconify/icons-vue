<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wg3l2ng2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wg3l2ng2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-recycle-dot" /></template>
