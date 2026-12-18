<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxv5-xbia.css';
import '../../css/x/xkv9kccma.css';
import '../../css/q/q8n2elepq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="hxv5-xbia"/><path class="xkv9kccma"/><path class="q8n2elepq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kloudkit-workspace" /></template>
