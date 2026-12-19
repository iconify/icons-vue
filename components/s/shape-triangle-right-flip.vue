<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj8a1sbvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj8a1sbvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-triangle-right-flip" /></template>
