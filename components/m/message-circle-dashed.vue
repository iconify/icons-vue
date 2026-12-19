<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3u2u_bds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u3u2u_bds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-dashed" /></template>
