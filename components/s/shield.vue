<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lu731inux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lu731inux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:shield" /></template>
