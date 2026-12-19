<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5qqlo8mx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5qqlo8mx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-left" /></template>
