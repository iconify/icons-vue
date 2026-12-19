<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wv36j2pfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wv36j2pfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-down-l" /></template>
