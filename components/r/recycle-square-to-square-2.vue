<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lxy-8yz_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lxy-8yz_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-to-square-2" /></template>
