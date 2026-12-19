<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zid_c0b3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zid_c0b3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-radius-top-right" /></template>
