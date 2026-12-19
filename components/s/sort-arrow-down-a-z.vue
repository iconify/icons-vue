<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hwl5a-bsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hwl5a-bsr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-down-a-z" /></template>
