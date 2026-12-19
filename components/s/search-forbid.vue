<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bo-5vb-tq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bo-5vb-tq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-forbid" /></template>
