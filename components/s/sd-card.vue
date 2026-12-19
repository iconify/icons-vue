<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wj-ne3bzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wj-ne3bzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sd-card" /></template>
