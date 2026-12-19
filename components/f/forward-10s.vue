<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wjuv5nbkc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wjuv5nbkc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:forward-10s" /></template>
