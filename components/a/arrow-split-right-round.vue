<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uegg2-bkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uegg2-bkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-split-right-round" /></template>
