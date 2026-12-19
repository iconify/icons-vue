<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j4rrlcb1y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j4rrlcb1y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:texture-2-effect" /></template>
