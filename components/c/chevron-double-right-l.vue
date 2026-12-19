<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bk-w8zbxq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bk-w8zbxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-right-l" /></template>
