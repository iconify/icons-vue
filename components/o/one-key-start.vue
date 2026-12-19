<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qo-2bgbkj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qo-2bgbkj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:one-key-start" /></template>
