<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jf3rkgbrp.css';
import '../../css/y/yfs68or3w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jf3rkgbrp"/><path class="yfs68or3w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:framer-duo-solid" /></template>
