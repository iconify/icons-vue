<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xnq1o_bpc.css';
import '../../css/d/ddgtwsbhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k xnq1o_bpc"/><path class="ddgtwsbhb wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:pretzel" /></template>
