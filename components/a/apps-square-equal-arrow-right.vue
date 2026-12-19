<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8tm8ob8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b8tm8ob8e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-equal-arrow-right" /></template>
