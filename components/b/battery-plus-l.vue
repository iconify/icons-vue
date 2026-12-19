<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdqf88b_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdqf88b_p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-plus-l" /></template>
