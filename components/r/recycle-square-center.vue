<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wogvk7cyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wogvk7cyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-center" /></template>
