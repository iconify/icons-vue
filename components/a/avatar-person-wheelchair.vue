<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qeie28zba.css';
import '../../css/j/jx8kkko1k.css';
import '../../css/n/nvjfdvces.css';
import '../../css/c/cc2ye4bvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qeie28zba wm-k"/><path class="jx8kkko1k wm-k"/><path class="nvjfdvces wm-k"/><path class="cc2ye4bvd wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:avatar-person-wheelchair" /></template>
