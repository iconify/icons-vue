<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lm9exzbpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lm9exzbpx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sailboat" /></template>
