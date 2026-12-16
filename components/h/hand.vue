<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ldxigibfb.css';
import '../../css/i/ikh2u2ixj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldxigibfb wm-k"/><path class="ikh2u2ixj wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:hand" /></template>
