<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zezjk5bqx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zezjk5bqx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-question" /></template>
