<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pa3gkmb4u.css';
import '../../css/y/yjrzc9bfg.css';
import '../../css/m/mb253i2nx.css';
import '../../css/z/zap3x27dr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pa3gkmb4u wm-k"/><path class="wm-k yjrzc9bfg"/><path class="mb253i2nx wm-k"/><path class="wm-k zap3x27dr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:shrimp" /></template>
