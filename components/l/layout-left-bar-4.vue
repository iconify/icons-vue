<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/see4kf3pn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="see4kf3pn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-left-bar-4" /></template>
