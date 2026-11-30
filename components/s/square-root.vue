<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qvvay70oa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qvvay70oa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:square-root" /></template>
