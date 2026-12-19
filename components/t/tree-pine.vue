<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxd_1ab3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxd_1ab3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tree-pine" /></template>
