<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cttp3nfru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cttp3nfru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-hide" /></template>
