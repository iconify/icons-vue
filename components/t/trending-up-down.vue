<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfmg5byfu.css';
import '../../css/w/wq7v63kou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfmg5byfu wm-k"/><path class="wm-a wq7v63kou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:trending-up-down" /></template>
