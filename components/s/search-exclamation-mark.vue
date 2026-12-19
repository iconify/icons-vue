<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lq_yj9whk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lq_yj9whk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-exclamation-mark" /></template>
