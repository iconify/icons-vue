<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j5h9w4b2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j5h9w4b2e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:forbid" /></template>
