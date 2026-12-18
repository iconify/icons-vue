<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ep_iw_4kk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ep_iw_4kk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kloudkit-workspace-dark" /></template>
